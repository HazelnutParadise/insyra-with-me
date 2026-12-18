---
title: "Golang A/B Test 教學：卡方檢定、t 檢定判斷顯著的 6 個範例"
description: "用 Go 語言做 A/B Test：轉換率跑卡方檢定、客單價跑 t 檢定，再看 Welch、Mann-Whitney U、多指標 p 值校正，最後接 Python scipy 對答案。"
pubDate: 2026-12-12
category: guides
tags: ["ab-testing", "t-test", "chi-square", "statistics", "stats", "golang", "data-analysis"]
faq: [{"q": "Go 語言做 A/B 測試要用哪種統計檢定？", "a": "看指標是比例還是平均。比例（轉換率、點擊率，每個人只有「有」或「沒有」）用卡方檢定，在 Insyra 是 stats.ChiSquareIndependenceTest；平均（客單價、停留時間，每個人是一個數字）用 t 檢定，在 Insyra 是 stats.TwoSampleTTest。兩個都在 Insyra 的 stats 套件裡，都會回傳 p 值。"}, {"q": "Go 語言卡方檢定的 p 值小於 0.05 代表什麼？", "a": "p 值小於 0.05，代表如果 A、B 兩版其實沒差，只靠運氣看到這麼大差距的機率不到 5%，所以可以說 B 版的轉換率有顯著差異。p 值不是「B 版比較好的機率」，它只回答差距是不是巧合。"}, {"q": "Go 語言該用 Welch t 檢定還是 Student t 檢定？", "a": "預設用 Welch t 檢定。stats.TwoSampleTTest 第三個參數傳 false 是 Welch，傳 true 是假設兩組變異數相同的 Student t 檢定。兩組人數和離散程度差不多時，兩種結果幾乎一樣；不確定時用 Welch 比較保險。"}, {"q": "Go 語言可以直接呼叫 Python 的 scipy 做 AB Test 嗎？", "a": "可以。Insyra 的 py 套件用 py.RunCodef 在 Go 程式裡執行 Python 程式碼，再用 insyra.Return 把結果傳回 Go 的 struct。A 版 2,000 人中 200 人註冊、B 版 2,000 人中 248 人時，scipy.stats.chi2_contingency（correction=False）算出 chi2 = 5.7915、p = 0.0161，跟 Insyra 的 stats.ChiSquareIndependenceTest 一樣。"}]
draft: false
---

A/B Test 跑完，B 版轉換率 12.4%、A 版 10.0%，老闆問：「所以 B 贏了嗎？」這篇用 Go 語言回答這個問題：轉換率用卡方檢定，客單價用 t 檢定，看 p 值決定是真的贏，還是剛好運氣好。

全部用 Go 寫，用的是 Go 語言資料分析函式庫 [Insyra](https://github.com/HazelnutParadise/insyra) 的 `stats` 套件。一行就把 Insyra 所有子套件裝好，這篇用到的 `insyra`（`DataList`）、`stats`（統計檢定）和 `py`（串 Python）都包含在內：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## AB Test 是什麼？Go 語言做 A/B 測試要用哪種統計檢定？

A/B Test 就是把使用者隨機分成兩組，一組看舊版（A）、一組看新版（B），再比較兩組的指標；要用哪種檢定，看指標是比例還是平均。

比例（轉換率、點擊率，每個人只有「有」或「沒有」）用卡方檢定，在 Insyra 是 `stats.ChiSquareIndependenceTest`；平均（客單價、停留時間，每個人是一個數字）用 t 檢定，在 Insyra 是 `stats.TwoSampleTTest`。兩個都在 Insyra 的 `stats` 套件裡，都會回傳 p 值。

下面 6 個範例都用同一組示範資料（為了這篇編的）：一家網路商店測新的結帳頁。

| 指標 | A 版（舊結帳頁） | B 版（新結帳頁） |
|---|---|---|
| 註冊人數 | 2,000 位訪客中 200 人（10.0%） | 2,000 位訪客中 248 人（12.4%） |
| 客單價（新台幣） | 20 筆訂單，平均 448.5 元 | 20 筆訂單，平均 519 元 |

## Golang 卡方檢定怎麼寫？用轉換率判斷 A/B 測試結果

把「每位訪客看的是哪一版」和「每位訪客有沒有註冊」做成兩個一樣長的 `DataList`，交給 `stats.ChiSquareIndependenceTest`，列聯表、期望次數、自由度和 p 值它會一次算好。

如果只用 Go 的數值運算函式庫 Gonum 自己刻，要先排 2×2 表、算四格期望次數、加總再查卡方分配，光一張表就三十多行。換成 Insyra，重點只剩把資料排好。手上只有「多少人、幾人轉換」的彙總數字時，用一個小函式展開成一人一列：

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

`ContingencyTable` 每一格是 `[觀察次數 期望次數]`。B 版註冊那格是 `[248 224]`：如果新結帳頁完全沒效果，2,000 人裡預期只有 224 人註冊，結果來了 248 人。

## Go 語言卡方檢定的 p 值怎麼看？小於 0.05 代表什麼？

p 值小於 0.05，代表如果 A、B 兩版其實沒差，只靠運氣看到這麼大差距的機率不到 5%，所以可以說 B 版的轉換率有顯著差異。上面這次 p = 0.0161，10.0% 到 12.4% 的差距不太像巧合。

p 值不是「B 版比較好的機率」，它只回答差距是不是巧合。B 好多少，要回去看轉換率本身：12.4% 對 10.0%。

Insyra 的卡方檢定沒有做連續性校正（Yates），所以要跟 scipy 對答案時，`chi2_contingency` 要加 `correction=False`，最後一個範例會示範。要測 A/B/C 三版也一樣，標籤多一個 `"C"`，列聯表就多一列，自由度變成 2。

## Golang t 檢定怎麼做？比較兩組客單價有沒有顯著差異

客單價是平均值，用 `stats.TwoSampleTTest(b, a, false)`：兩組各放進一個 `DataList`，第三個參數 `false` 代表 Welch t 檢定，結果會有 t 值、p 值、自由度、差距的 95% 信賴區間，還有效果量 Cohen's d。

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

這樣讀：

- **p 值 0.0019**：遠低於 0.05，客單價差異顯著。
- **CI [27.8, 113.2]**：B 版每筆訂單大概多 28 到 113 元。跟主管報告時，這個區間比 p 值好懂。
- **cohen_d 1.06**：差距相對於訂單金額本身的起伏算很大。
- **lift 15.7%**：519 對 448.5 元的提升幅度。

`b` 放第一個，差距就是 B − A，t 是正的代表 B 版比較高。

## Go 語言該用 Welch t 檢定還是 Student t 檢定？

預設用 Welch t 檢定。`stats.TwoSampleTTest` 第三個參數傳 `false` 是 Welch，傳 `true` 是假設兩組變異數相同的 Student t 檢定。兩組人數和離散程度差不多時，兩種結果幾乎一樣；不確定時用 Welch 比較保險。

想先確認兩組變異數是不是差很多，可以用 `stats.LeveneTest`，這是 t 檢定前常做的變異數同質性檢定：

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

Levene 的 p = 0.66，看不出兩組變異數有差。兩組都是 20 筆，所以兩種 t 檢定的 t 值一模一樣，只有自由度從 37.96 變成 38，p 值都是 0.00186。人數不一樣、變異數又差很多的時候，兩者才會拉開，這時就用不假設變異數相同的 Welch。

## 資料不是常態分布，Go 語言怎麼改用 Mann-Whitney U 檢定？

改呼叫 `stats.MannWhitneyU` 就好，它是看排名的無母數檢定，不需要假設資料是常態分布。客單價常常被幾筆大單拉歪，這時比的是「哪一組的訂單排名比較前面」，不受極端值左右。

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

p = 0.0023，結論跟 t 檢定一樣。`cles_a12` 是 0.7825，白話是：隨便抽一筆 B 版訂單和一筆 A 版訂單，B 比較大的機會大約 78%。`CI` 是兩組差距的 Hodges-Lehmann 信賴區間，25 到 110 元。

## Golang 同時看好幾個指標，p 值要怎麼校正？

用 `stats.AdjustPValues` 校正。一次看三個指標、每個都用 0.05 當門檻，至少有一個「假贏」的機率就會超過 5%，Holm 校正會把每個 p 值調高，抵掉多看幾眼的代價。

這次實驗另外追蹤了電子報訂閱（A 版 2,000 人中 130 人、B 版 158 人）：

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

註冊率和客單價校正完還是低於 0.05；電子報訂閱本來就不顯著，校正後也一樣。指標一長串、比較在意錯誤發現率（FDR）的話，把 `stats.PAdjustHolm` 換成 `stats.PAdjustBH`（Benjamini-Hochberg）。

## Go 語言可以直接呼叫 Python 的 scipy、statsmodels 做 AB Test 嗎？

可以。Insyra 的 `py` 套件用 `py.RunCodef` 在 Go 程式裡執行 Python 程式碼，再用 `insyra.Return` 把結果傳回 Go 的 struct。程式碼後面傳進去的 Go 值，在 Python 裡依序是 `$v1`、`$v2`……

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

A 版 2,000 人中 200 人註冊、B 版 2,000 人中 248 人時，`scipy.stats.chi2_contingency`（`correction=False`）算出 chi2 = 5.7915、p = 0.0161，跟 Insyra 的 `stats.ChiSquareIndependenceTest` 一樣。statsmodels 的兩比例 z 檢定 p 值也一樣，因為 2×2 表的 z 平方就是卡方值（2.4066² ≈ 5.79）。第一次執行時 `py` 會用 `uv` 建好 Python 環境，要等一下。

所以統計留在 Go 裡做，哪天報告指定要 scipy 的數字，也只是多一個呼叫。Go 和 Python 怎麼分工，可以看 [Golang Python 比較：資料分析用哪個？](/zh-tw/posts/go-vs-python-for-data-analysis/)。

## Golang 做 A/B 測試還缺什麼功能？到 GitHub 開 issue

需要的檢定 Insyra 還沒有，或是結果跟 R、scipy 對不上，歡迎到 [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) 開 issue，附上你用的數字。回報 bug、許願新功能，或問「這個在 Go 裡要怎麼檢定」都可以。

[Insyra GitHub](https://github.com/HazelnutParadise/insyra) · [文件](https://hazelnutparadise.github.io/insyra/)（[DataList](https://hazelnutparadise.github.io/insyra/#/DataList)、[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[stats](https://hazelnutparadise.github.io/insyra/#/stats)、[py](https://hazelnutparadise.github.io/insyra/#/py)）· [官方網站](https://insyra.hazelnut-paradise.com)

第一次用 Insyra？可以從[用 Insyra 在 Go 裡做第一次資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)或 [Go 可以做資料分析嗎？](/zh-tw/posts/can-you-do-data-analysis-in-go/)開始。
