---
title: "Golang A/B Testing: t-test and Chi-Square in Go with Insyra"
description: "Golang A/B testing with Insyra: a chi-square test for conversion rates, a Welch t-test for order value, Mann-Whitney U, Holm-adjusted p-values and SciPy."
pubDate: 2026-12-12
category: guides
tags: ["ab-testing", "t-test", "chi-square", "statistics", "stats", "golang", "data-analysis"]
faq: [{"q": "How do you run an A/B test in Golang?", "a": "Pick the test from the metric. A rate, such as sign-ups out of visitors, goes to a chi-square test with stats.ChiSquareIndependenceTest. An average, such as order value, goes to a t-test with stats.TwoSampleTTest. Both come from Insyra's stats package and return a p-value, so the whole A/B test stays in one Go program."}, {"q": "How do you run a chi-square test in Golang?", "a": "Pass two lists of the same length to stats.ChiSquareIndependenceTest: one with each visitor's variant and one with each visitor's outcome. It builds the contingency table itself and returns the chi-square statistic, the p-value, the degrees of freedom and a table of observed and expected counts."}, {"q": "Should you use Welch's or Student's t-test in Go?", "a": "Use Welch's t-test by default. In stats.TwoSampleTTest, false as the third argument gives Welch's t-test and true gives Student's t-test, which assumes both groups have the same variance. When the two groups are about the same size and spread, both give almost the same answer."}, {"q": "Can Go use SciPy or statsmodels for an A/B test?", "a": "Yes. Insyra's py package runs Python code from a Go program with py.RunCodef, and insyra.Return sends the result back into a Go struct. With 200 of 2,000 sign-ups in A and 248 of 2,000 in B, scipy.stats.chi2_contingency with correction=False returns chi2 = 5.7915 and p = 0.0161, the same as Insyra's stats.ChiSquareIndependenceTest."}]
draft: false
---

Type "golang t-test" into Google and autocomplete suggests "golang testing t run". Wrong t.

This post is about the other one: the t-test, the chi-square test and the rest of the toolkit you need for Golang A/B testing, so you can tell whether variant B really beat A or just got lucky. Everything runs in plain Go with [Insyra](https://github.com/HazelnutParadise/insyra), a data analysis library for Golang, and its `stats` package.

One line installs every Insyra package, including `insyra` for the `DataList`, `stats` for the tests and `py` for the Python bridge at the end:

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## How do you run an A/B test in Golang?

Pick the test from the metric. A rate, such as sign-ups out of visitors, goes to a chi-square test with `stats.ChiSquareIndependenceTest`. An average, such as order value, goes to a t-test with `stats.TwoSampleTTest`. Both come from Insyra's `stats` package and return a p-value, so the whole A/B test stays in one Go program.

The examples below use one sample experiment, made up for this post: a shop tests a new checkout page (B) against the old one (A).

| Metric | A | B | Test |
|---|---|---|---|
| Sign-ups | 200 of 2,000 visitors (10.0%) | 248 of 2,000 visitors (12.4%) | chi-square |
| Order value (NT$) | 20 orders, mean 448.5 | 20 orders, mean 519 | t-test |

## How do you do a chi-square test in Golang by hand?

You build the 2×2 table yourself, work out every expected count, sum the squared gaps and look up the p-value in a chi-square distribution. Here's the version with only Gonum, Go's numeric library:

```go
package main

import (
	"fmt"

	"gonum.org/v1/gonum/stat/distuv"
)

func main() {
	// Sample data: visitors and sign-ups per variant.
	visitors := [2]float64{2000, 2000}
	signups := [2]float64{200, 248}

	// Build the 2x2 table by hand: [variant][converted, not converted].
	observed := [2][2]float64{
		{signups[0], visitors[0] - signups[0]},
		{signups[1], visitors[1] - signups[1]},
	}
	total := visitors[0] + visitors[1]
	colTotals := [2]float64{signups[0] + signups[1], total - signups[0] - signups[1]}

	chi2 := 0.0
	for i := 0; i < 2; i++ {
		for j := 0; j < 2; j++ {
			expected := visitors[i] * colTotals[j] / total
			d := observed[i][j] - expected
			chi2 += d * d / expected
		}
	}
	p := 1 - distuv.ChiSquared{K: 1}.CDF(chi2)
	fmt.Printf("chi2 = %.4f, p = %.4f\n", chi2, p)
}
```

```text
chi2 = 5.7915, p = 0.0161
```

It works. It's also over 30 lines for one 2×2 table, and every new metric means another round of copying the loop.

## How do you run a chi-square test in Golang with Insyra?

Pass two lists of the same length to `stats.ChiSquareIndependenceTest`: one with each visitor's variant and one with each visitor's outcome. It builds the contingency table itself and returns the chi-square statistic, the p-value, the degrees of freedom and a table of observed and expected counts.

Real event logs already look like that: one row per visitor. To start from the counts in the table above, a small helper expands them into rows:

```go
package main

import (
	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/stats"
)

// visitors turns "n visitors, k converted" into one row per visitor.
func visitors(variant string, n, converted int) (groups, outcomes []any) {
	for i := 0; i < n; i++ {
		groups = append(groups, variant)
		if i < converted {
			outcomes = append(outcomes, "signed up")
		} else {
			outcomes = append(outcomes, "left")
		}
	}
	return groups, outcomes
}

func main() {
	// Sample data: 2,000 visitors per variant.
	gA, oA := visitors("A", 2000, 200)
	gB, oB := visitors("B", 2000, 248)

	variant := insyra.NewDataList(gA, gB)
	outcome := insyra.NewDataList(oA, oB)

	res, err := stats.ChiSquareIndependenceTest(variant, outcome)
	if err != nil {
		panic(err)
	}
	res.Show()
}
```

```text
Chi-square test
  Statistic: 5.7915057915057915
  PValue: 0.01610378974599236
  DF: 1
  EffectSizes: []
  ContingencyTable:
       left         signed up
    A  [1800 1776]  [200 224]
    B  [1752 1776]  [248 224]
```

Same 5.79 and same p = 0.0161 as the hand-rolled version. Each cell in `ContingencyTable` is `[observed expected]`: B got 248 sign-ups where 224 were expected if the page made no difference. With p below 0.05, the 10.0% → 12.4% jump is unlikely to be luck.

The test applies no continuity correction, so the SciPy match is `chi2_contingency(..., correction=False)`, as the last section shows. Insyra's README says its statistics are checked against R. Three variants (A/B/C) work the same way: add a third label and the table grows a row.

## How do you run a t-test in Go for average order value?

Call `stats.TwoSampleTTest(b, a, false)` with the two groups as `DataList`s. The `false` asks for Welch's t-test, and the result carries the t statistic, the p-value, the degrees of freedom, a 95% confidence interval for the difference and Cohen's d.

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/stats"
)

func main() {
	// Sample data: order value (NT$) for 20 orders in each variant.
	a := insyra.NewDataList(420, 380, 510, 465, 390, 455, 600, 340, 480, 415,
		395, 530, 450, 370, 505, 440, 410, 560, 385, 470)
	b := insyra.NewDataList(470, 520, 455, 610, 495, 430, 580, 540, 465, 500,
		620, 445, 515, 490, 560, 475, 530, 690, 505, 485)

	// false = Welch's t-test (no equal-variance assumption).
	res, err := stats.TwoSampleTTest(b, a, false)
	if err != nil {
		panic(err)
	}
	res.Show()

	lift := (b.Mean() - a.Mean()) / a.Mean() * 100
	fmt.Printf("lift: %.1f%%\n", lift)
}
```

```text
t-test
  Statistic: 3.345137633793494
  PValue: 0.0018617446051030218
  DF: 37.957842109409555
  CI: [27.83359585552646 113.16640414447355]
  EffectSizes: [{Type: cohen_d, Value: 1.0578254009533679}]
  Mean: 519
  Mean2: 448.5
  N: 20
  N2: 20
lift: 15.7%
```

B's orders average NT$519 against NT$448.5, a 15.7% lift, and p = 0.0019. The confidence interval says the real difference is somewhere between about NT$28 and NT$113, which is the number a product manager actually wants to see. Cohen's d of 1.06 says the gap is large compared with how much orders vary.

Putting `b` first makes the difference B − A, so a positive t means B is ahead.

## Welch or Student's t-test in Go: which one should you use?

Use Welch's t-test by default. In `stats.TwoSampleTTest`, `false` as the third argument gives Welch's t-test and `true` gives Student's t-test, which assumes both groups have the same variance. When the two groups are about the same size and spread, both give almost the same answer.

To see whether the spreads differ, `stats.LeveneTest` checks equal variance:

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/stats"
)

func main() {
	a := insyra.NewDataList(420, 380, 510, 465, 390, 455, 600, 340, 480, 415,
		395, 530, 450, 370, 505, 440, 410, 560, 385, 470)
	b := insyra.NewDataList(470, 520, 455, 610, 495, 430, 580, 540, 465, 500,
		620, 445, 515, 490, 560, 475, 530, 690, 505, 485)

	lev, err := stats.LeveneTest([]insyra.IDataList{a, b})
	if err != nil {
		panic(err)
	}
	fmt.Printf("Levene: F = %.4f, p = %.4f\n", lev.Statistic, lev.PValue)

	for _, equal := range []bool{false, true} {
		res, err := stats.TwoSampleTTest(b, a, equal)
		if err != nil {
			panic(err)
		}
		fmt.Printf("equalVariance=%v: t = %.4f, df = %.2f, p = %.5f\n",
			equal, res.Statistic, *res.DF, res.PValue)
	}
}
```

```text
Levene: F = 0.1952, p = 0.6611
equalVariance=false: t = 3.3451, df = 37.96, p = 0.00186
equalVariance=true: t = 3.3451, df = 38.00, p = 0.00186
```

Levene's p = 0.66 finds no sign of different spreads, and the two t-tests land on the same p = 0.00186. With equal group sizes the t value is identical too; only the degrees of freedom move. When the groups differ in size and spread, the two can disagree, and Welch is the one that doesn't assume they're equal.

## What if your A/B test data isn't normal? Mann-Whitney U test in Go

Switch to `stats.MannWhitneyU`, the rank-based test that compares two groups without assuming a bell curve. Order values are often skewed by a few big baskets, and this test only looks at which orders rank higher.

```go
package main

import (
	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/stats"
)

func main() {
	a := insyra.NewDataList(420, 380, 510, 465, 390, 455, 600, 340, 480, 415,
		395, 530, 450, 370, 505, 440, 410, 560, 385, 470)
	b := insyra.NewDataList(470, 520, 455, 610, 495, 430, 580, 540, 465, 500,
		620, 445, 515, 490, 560, 475, 530, 690, 505, 485)

	res, err := stats.MannWhitneyU(b, a, stats.TwoSided)
	if err != nil {
		panic(err)
	}
	res.Show()
}
```

```text
Mann-Whitney U test
  Statistic: 87
  PValue: 0.0023346150715861658
  CI: [25 110]
  EffectSizes: [{Type: rank_biserial, Value: -0.565} {Type: cles_a12, Value: 0.7825}]
  U1: 313
  U2: 87
  Z: 3.0439917956832554
  Method: asymptotic
```

p = 0.0023 tells the same story as the t-test. The `cles_a12` of 0.7825 has a friendly reading: pick one B order and one A order at random, and the B order is bigger about 78% of the time. `CI` is the Hodges-Lehmann confidence interval for the shift between the groups: NT$25 to NT$110.

## How do you test several A/B metrics at once in Golang?

Adjust the p-values with `stats.AdjustPValues`. Check three metrics at p < 0.05 and the chance of at least one false win climbs past 5%, so Holm's correction raises each p-value to pay for the extra looks.

Here the same experiment also tracks newsletter opt-ins (130 vs 158 of 2,000):

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/stats"
)

// visitors turns "n visitors, k converted" into one row per visitor.
func visitors(variant string, n, converted int) (groups, outcomes []any) {
	for i := 0; i < n; i++ {
		groups = append(groups, variant)
		if i < converted {
			outcomes = append(outcomes, "yes")
		} else {
			outcomes = append(outcomes, "no")
		}
	}
	return groups, outcomes
}

func rateTest(convA, convB int) float64 {
	gA, oA := visitors("A", 2000, convA)
	gB, oB := visitors("B", 2000, convB)
	res, err := stats.ChiSquareIndependenceTest(
		insyra.NewDataList(gA, gB), insyra.NewDataList(oA, oB))
	if err != nil {
		panic(err)
	}
	return res.PValue
}

func main() {
	a := insyra.NewDataList(420, 380, 510, 465, 390, 455, 600, 340, 480, 415,
		395, 530, 450, 370, 505, 440, 410, 560, 385, 470)
	b := insyra.NewDataList(470, 520, 455, 610, 495, 430, 580, 540, 465, 500,
		620, 445, 515, 490, 560, 475, 530, 690, 505, 485)
	tt, err := stats.TwoSampleTTest(b, a, false)
	if err != nil {
		panic(err)
	}

	metrics := []string{"sign-up rate", "order value", "newsletter opt-in"}
	raw := insyra.NewDataList(
		rateTest(200, 248), // sign-ups
		tt.PValue,          // order value
		rateTest(130, 158), // newsletter opt-ins
	)

	adj, err := stats.AdjustPValues(raw, stats.PAdjustHolm)
	if err != nil {
		panic(err)
	}
	for i, name := range metrics {
		fmt.Printf("%-18s raw p = %.4f  Holm p = %.4f\n", name, raw.Get(i), adj.Get(i))
	}
}
```

```text
sign-up rate       raw p = 0.0161  Holm p = 0.0322
order value        raw p = 0.0019  Holm p = 0.0056
newsletter opt-in  raw p = 0.0868  Holm p = 0.0868
```

Sign-ups and order value still clear 0.05 after the correction. Newsletter opt-ins were never significant, and Holm doesn't pretend otherwise. `stats.PAdjustBH` (Benjamini-Hochberg) is there too when you track a long list of metrics and care about the false discovery rate instead.

## Can Go run the A/B test with SciPy or statsmodels?

Yes. Insyra's `py` package runs Python code from a Go program with `py.RunCodef`, and `insyra.Return` sends the result back into a Go struct. `$v1`, `$v2` and so on are the Go values passed in after the code.

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra/py"
)

type result struct {
	Chi2 float64 `json:"chi2"`
	ChiP float64 `json:"chi_p"`
	Z    float64 `json:"z"`
	ZP   float64 `json:"z_p"`
}

func main() {
	var out result
	err := py.RunCodef(&out, `
from scipy.stats import chi2_contingency
from statsmodels.stats.proportion import proportions_ztest

table = [[$v1, $v2 - $v1], [$v3, $v4 - $v3]]
chi2, chi_p, _, _ = chi2_contingency(table, correction=False)
z, z_p = proportions_ztest([$v3, $v1], [$v4, $v2])
insyra.Return({"chi2": chi2, "chi_p": chi_p, "z": z, "z_p": z_p})
`, 200, 2000, 248, 2000)
	if err != nil {
		panic(err)
	}
	fmt.Printf("scipy chi2 = %.4f, p = %.4f\n", out.Chi2, out.ChiP)
	fmt.Printf("statsmodels z = %.4f, p = %.4f\n", out.Z, out.ZP)
}
```

```text
scipy chi2 = 5.7915, p = 0.0161
statsmodels z = 2.4066, p = 0.0161
```

With 200 of 2,000 sign-ups in A and 248 of 2,000 in B, `scipy.stats.chi2_contingency` with `correction=False` returns chi2 = 5.7915 and p = 0.0161, the same as Insyra's `stats.ChiSquareIndependenceTest`. statsmodels' two-proportion z-test lands on the same p, because for a 2×2 table z² is the chi-square statistic (2.4066² ≈ 5.79). The first call sets up a managed Python environment with `uv`, so it takes a moment.

So the stats stay in Go, and the day a report asks for a SciPy number, it's one call away. For a wider Go-and-Python comparison, see [Golang vs Python for data analysis](/posts/go-vs-python-for-data-analysis/).

## Missing an A/B testing feature in Golang? Open an issue

If a test you need for your experiments isn't there, or a result doesn't match what R or SciPy gives you, open an issue at [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) with the numbers you used. Bug reports, feature requests and "how do I test this in Go?" questions are all welcome.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataList](https://hazelnutparadise.github.io/insyra/#/DataList), [DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [stats](https://hazelnutparadise.github.io/insyra/#/stats), [py](https://hazelnutparadise.github.io/insyra/#/py)) · [Official site](https://insyra.hazelnut-paradise.com)

New here? Start with [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/) or [Can you do data analysis in Go?](/posts/can-you-do-data-analysis-in-go/).
