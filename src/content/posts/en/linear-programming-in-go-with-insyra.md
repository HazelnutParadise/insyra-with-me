---
title: "Golang Linear Programming: Solve LP and Integer Problems"
description: "Golang linear programming with Insyra: maximize profit, minimize cost, use integer and binary variables, build models from CSV, and connect to pandas."
pubDate: 2027-01-02
category: guides
tags: ["linear-programming", "optimization", "datatable", "csv", "pandas", "golang"]
faq: [{"q": "How do you solve a linear programming problem in Golang?", "a": "Build the model with Insyra's `lpgen` package and pass it to `lp.Solve` with `lp.Options{}`. The default solver is go-milp, a solver written in Go, so you don't need to install a separate solver program."}, {"q": "How do you solve integer linear programming in Go?", "a": "Use Insyra's `lpgen` package to mark whole-number variables with `AddIntegerVar`, and yes-or-no decisions with `AddBinaryVar`, which allows only 0 or 1. Then `lp.Solve` returns a plan that respects those choices."}, {"q": "How do you minimize costs with linear programming in Golang?", "a": "Pass `\"Minimize\"` to `lpgen`'s `SetObjective` and write the minimum requirements with `>=`. `lp.Solve` then finds the smallest value of the objective, and `sol.ToDataTable()` turns the chosen quantities into an Insyra `DataTable`, its table type."}, {"q": "How do you build a linear programming model from CSV in Go?", "a": "Read the CSV into a `DataTable` with `insyra.ReadCSV`, loop over its rows to build the objective and constraints, and solve that model with `lp.Solve`. Adding a product then means adding a row to the CSV file."}, {"q": "What does Go return when linear programming is infeasible or unbounded?", "a": "`lp.Solve` returns a solution with status `lp.StatusInfeasible` when the constraints contradict each other, and `lp.StatusUnbounded` when the objective can keep improving without limit. In both cases the error is `nil`, so check `sol.Status` before reading `sol.Values`; a model that can't be parsed returns an error."}, {"q": "Can you call SciPy from Go to check a linear programming result?", "a": "Yes. Insyra connects directly to Python through its `py` package, which passes a `DataTable` to Python as a pandas DataFrame and brings the result back to Go. The managed Python environment includes SciPy, a Python library for scientific computing, and pandas, Python's table library."}]
draft: false
---

You run a Go service that plans production, and someone wants to know how much of each product to make with the flour and oven time left today. You could write a loop for every product. Or you could write the profit and the limits down as equations and let a solver do the searching.

[Insyra](https://github.com/HazelnutParadise/insyra) is a data analysis library for Golang, and its `lpgen` and `lp` packages handle linear programming: `lpgen` describes the problem, and `lp` solves it. I'd start with a small sample problem, so let's plan a day for a bakery that makes pineapple cakes and nougat candies. All of its numbers are made-up sample data.

| Product | Profit per batch | Flour per batch (kg) | Oven time per batch (hours) |
|---|---:|---:|---:|
| Pineapple cakes | 40 | 2 | 3 |
| Nougat candies | 50 | 3 | 2 |

The bakery has 11 kg of flour and 10 hours of oven time, and customers will take at most 10 batches of each product.

One line installs every Insyra package, including `lpgen` for writing the model, `lp` for solving it, `excel` for exporting a workbook, `py` for running Python and pandas, and `pd` for the gpandas bridge:

```bash
go get github.com/HazelnutParadise/insyra/allpkgs@v0.3.6
```

## How do you solve a linear programming problem in Golang?

Build the model with Insyra's `lpgen` package and pass it to `lp.Solve` with `lp.Options{}`. The default solver is go-milp, a solver written in Go, so you don't need to install a separate solver program.

Define the objective with `SetObjective`, add each limit with `AddConstraint`, and set the range of each variable with `AddBound`. Leave a space between a coefficient and its variable, as in `40 pineapple`:

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/lp"
	"github.com/HazelnutParadise/insyra/lpgen"
)

func main() {
	model := lpgen.NewLPModel()
	model.SetObjective("Maximize", "40 pineapple + 50 nougat")
	model.AddConstraint("2 pineapple + 3 nougat <= 11") // flour, kg
	model.AddConstraint("3 pineapple + 2 nougat <= 10") // oven, hours
	model.AddBound("0 <= pineapple <= 10")
	model.AddBound("0 <= nougat <= 10")

	sol, err := lp.Solve(model, lp.Options{})
	if err != nil {
		log.Fatal(err)
	}
	if sol.Status != lp.StatusOptimal {
		log.Fatalf("solver status: %s", sol.Status)
	}
	fmt.Println("status:", sol.Status)
	fmt.Printf("pineapple: %.2f\nnougat: %.2f\nprofit: %.2f\n",
		sol.Values["pineapple"], sol.Values["nougat"], sol.Objective)
}
```

```text
status: optimal
pineapple: 1.60
nougat: 2.60
profit: 194.00
```

The best continuous plan is 1.6 batches of pineapple cakes and 2.6 batches of nougat, for a profit of 194. That's a fine answer if the bakery sells candy by weight. If each batch goes out as a sealed set, I wouldn't hand the customer 0.6 of one.

## How do you solve integer linear programming in Go?

Use Insyra's `lpgen` package to mark whole-number variables with `AddIntegerVar`, and yes-or-no decisions with `AddBinaryVar`, which allows only 0 or 1. Then `lp.Solve` returns a plan that respects those choices.

With two products, you can still try every whole-number combination yourself:

```go
package main

import (
	"fmt"
)

func main() {
	bestProfit := -1
	bestPineapple, bestNougat := 0, 0
	for pineapple := 0; pineapple <= 10; pineapple++ {
		for nougat := 0; nougat <= 10; nougat++ {
			flour := 2*pineapple + 3*nougat
			oven := 3*pineapple + 2*nougat
			if flour > 11 || oven > 10 {
				continue
			}
			profit := 40*pineapple + 50*nougat
			if profit > bestProfit {
				bestProfit = profit
				bestPineapple, bestNougat = pineapple, nougat
			}
		}
	}
	fmt.Printf("pineapple: %d\nnougat: %d\nprofit: %d\n",
		bestPineapple, bestNougat, bestProfit)
}
```

```text
pineapple: 1
nougat: 3
profit: 190
```

Every new product adds another nested loop here. The solver version adds two method calls to the earlier model. The second model also lets the bakery pay 30 for an extra supply delivery, which brings 2 kg more flour and 2 more oven hours:

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/lp"
	"github.com/HazelnutParadise/insyra/lpgen"
)

func solve(model *lpgen.LPModel, label string) {
	sol, err := lp.Solve(model, lp.Options{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%s: %s, pineapple=%.0f, nougat=%.0f, profit=%.0f\n",
		label, sol.Status, sol.Values["pineapple"], sol.Values["nougat"], sol.Objective)
}

func bakery() *lpgen.LPModel {
	model := lpgen.NewLPModel()
	model.SetObjective("Maximize", "40 pineapple + 50 nougat")
	model.AddConstraint("2 pineapple + 3 nougat <= 11") // flour, kg
	model.AddConstraint("3 pineapple + 2 nougat <= 10") // oven, hours
	model.AddBound("0 <= pineapple <= 10")
	model.AddBound("0 <= nougat <= 10")
	model.AddIntegerVar("pineapple")
	model.AddIntegerVar("nougat")
	return model
}

func main() {
	solve(bakery(), "integer")

	// The extra supply delivery costs 30 and adds 2 kg of flour and 2 oven hours.
	model := lpgen.NewLPModel()
	model.SetObjective("Maximize", "40 pineapple + 50 nougat - 30 extra")
	model.AddConstraint("2 pineapple + 3 nougat - 2 extra <= 11")
	model.AddConstraint("3 pineapple + 2 nougat - 2 extra <= 10")
	model.AddBound("0 <= pineapple <= 10")
	model.AddBound("0 <= nougat <= 10")
	model.AddIntegerVar("pineapple")
	model.AddIntegerVar("nougat")
	model.AddBinaryVar("extra")

	sol, err := lp.Solve(model, lp.Options{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("with extra supplies: %s, pineapple=%.0f, nougat=%.0f, extra=%.0f, profit=%.0f\n",
		sol.Status, sol.Values["pineapple"], sol.Values["nougat"], sol.Values["extra"], sol.Objective)
}
```

```text
integer: optimal, pineapple=1, nougat=3, profit=190
with extra supplies: optimal, pineapple=2, nougat=3, extra=1, profit=200
```

Rounding the continuous answer to 2 and 3 would need 13 kg of flour and 12 oven hours, more than the bakery has. Rounding both down to 1 and 2 gives a profit of only 140. The integer solution makes 1 batch of pineapple cakes and 3 of nougat for 190, just like the nested loops. Paying for the extra delivery raises the profit to 200, after subtracting its cost of 30.

## How do you minimize costs with linear programming in Golang?

Pass `"Minimize"` to `lpgen`'s `SetObjective` and write the minimum requirements with `>=`. `lp.Solve` then finds the smallest value of the objective, and `sol.ToDataTable()` turns the chosen quantities into an Insyra `DataTable`, its table type.

Now the bakery needs to buy at least 11 kg of flour and 8 kg of sugar. A small pack costs 120 and holds 2 kg of flour and 1 kg of sugar. A large pack costs 200 and holds 3 kg of each:

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/lp"
	"github.com/HazelnutParadise/insyra/lpgen"
)

func main() {
	// Buy flour and sugar packs for the week at the lowest cost.
	model := lpgen.NewLPModel()
	model.SetObjective("Minimize", "120 small + 200 large")
	model.AddConstraint("2 small + 3 large >= 11") // flour needed, kg
	model.AddConstraint("1 small + 3 large >= 8")  // sugar needed, kg
	model.AddBound("0 <= small <= 20")
	model.AddBound("0 <= large <= 20")
	model.AddIntegerVar("small")
	model.AddIntegerVar("large")

	sol, err := lp.Solve(model, lp.Options{})
	if err != nil {
		log.Fatal(err)
	}
	if sol.Status != lp.StatusOptimal {
		log.Fatalf("solver status: %s", sol.Status)
	}
	fmt.Println("status:", sol.Status)
	sol.ToDataTable().Show()
	fmt.Printf("cost: %.0f\n", sol.Objective)
}
```

```text
status: optimal
DataTable (2 rows x 2 columns)
================================================================================
 stat: B(mean=2.00, range=[1.00, 3.00])
--------------------------------------------------------------------------------
RowNames   A(Variable)  B(Value)
---------- ------------ ---------
0:         'small'             1
1:         'large'             3

cost: 720
```

One small pack and three large packs cost 720. That gives exactly 11 kg of flour and 10 kg of sugar, so there's a little sugar left over for the weekend.

## How do you build a linear programming model from CSV in Go?

Read the CSV into a `DataTable` with `insyra.ReadCSV`, loop over its rows to build the objective and constraints, and solve that model with `lp.Solve`. Adding a product then means adding a row to the CSV file.

Here's a sample `data/products.csv` that adds cookie batches, with a demand limit of 3:

```csv
product,profit,flour,oven,max_orders
pineapple,40,2,3,10
nougat,50,3,2,10
cookie,25,1,1,3
```

The helper `num` reads a cell by column name and converts it with `insyra.ToFloat64Safe`. Each product name becomes a variable, so use simple names without spaces:

```go
package main

import (
	"fmt"
	"log"
	"os"
	"strings"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/excel"
	"github.com/HazelnutParadise/insyra/lp"
	"github.com/HazelnutParadise/insyra/lpgen"
)

func num(dt *insyra.DataTable, row int, col string) float64 {
	v, ok := insyra.ToFloat64Safe(dt.GetElement(row, dt.GetColIndexByName(col)))
	if !ok {
		log.Fatalf("row %d, column %s is not a number", row, col)
	}
	return v
}

func main() {
	insyra.Config.SetLogLevel(insyra.LogLevelWarning)

	f, err := os.Open("data/products.csv")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()
	products, err := insyra.ReadCSV(f, insyra.CSVReadOptions{FirstRowToColNames: true})
	if err != nil {
		log.Fatal(err)
	}

	model := lpgen.NewLPModel()
	var profit, flour, oven []string
	for i := 0; i < products.NumRows(); i++ {
		name := fmt.Sprint(products.GetElement(i, products.GetColIndexByName("product")))
		profit = append(profit, fmt.Sprintf("%g %s", num(products, i, "profit"), name))
		flour = append(flour, fmt.Sprintf("%g %s", num(products, i, "flour"), name))
		oven = append(oven, fmt.Sprintf("%g %s", num(products, i, "oven"), name))
		model.AddBound(fmt.Sprintf("0 <= %s <= %g", name, num(products, i, "max_orders")))
		model.AddIntegerVar(name)
	}
	model.SetObjective("Maximize", strings.Join(profit, " + "))
	model.AddConstraint(strings.Join(flour, " + ") + " <= 11")
	model.AddConstraint(strings.Join(oven, " + ") + " <= 10")

	if err := model.WriteLP(os.Stdout); err != nil {
		log.Fatal(err)
	}

	sol, err := lp.Solve(model, lp.Options{})
	if err != nil {
		log.Fatal(err)
	}
	if sol.Status != lp.StatusOptimal {
		log.Fatalf("solver status: %s", sol.Status)
	}
	plan := sol.ToDataTable()
	plan.Show()
	fmt.Printf("profit: %.0f\n", sol.Objective)

	if err := plan.ToCSV("plan.csv", false, true, false); err != nil {
		log.Fatal(err)
	}
	if err := excel.Write(plan, "plan.xlsx", excel.WriteOptions{
		Sheet:         "plan",
		IfSheetExists: excel.SheetExistsReplace,
	}); err != nil {
		log.Fatal(err)
	}
}
```

```text
\Generated by Insyra.
\Visit https://insyra.hazelnut-paradise.com for more information.

MAX
  obj: 40 pineapple + 50 nougat + 25 cookie
Subject To
  c1: 2 pineapple + 3 nougat + 1 cookie <= 11
  c2: 3 pineapple + 2 nougat + 1 cookie <= 10
Bounds
  0 <= pineapple <= 10
  0 <= nougat <= 10
  0 <= cookie <= 3
General
  pineapple
  nougat
  cookie
End
DataTable (3 rows x 2 columns)
================================================================================
 stat: B(mean=2.00, range=[1.00, 3.00])
--------------------------------------------------------------------------------
RowNames   A(Variable)  B(Value)
---------- ------------ ---------
0:         'pineapple'         1
1:         'nougat'            2
2:         'cookie'            3

profit: 215
```

The third product changes the plan to 1 batch of pineapple cakes, 2 of nougat and 3 of cookies, earning 215. `insyra.Config.SetLogLevel(insyra.LogLevelWarning)` hides the informational log line that says which CSV encoding was detected. The same solution goes to `plan.csv` and to the `plan` sheet of `plan.xlsx`; `excel.SheetExistsReplace` lets you run the program again and replace that sheet. If your product list lives in a database, [loading a SQL query into a DataTable](/posts/sql-to-datatable-in-go/) gets it into the same kind of table.

## How do you read and write LP files in Golang?

Save an `lpgen` model as a CPLEX LP file, a plain-text format for linear programs, with `WriteLP`, and solve that file with `lp.SolveFile`. `lpgen.ParseLingo` also reads models written in LINGO, a separate modeling language for optimization, and turns them into a model that `lp.Solve` can run.

```go
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/HazelnutParadise/insyra/lp"
	"github.com/HazelnutParadise/insyra/lpgen"
)

func main() {
	model := lpgen.NewLPModel()
	model.SetObjective("Maximize", "40 pineapple + 50 nougat")
	model.AddConstraint("2 pineapple + 3 nougat <= 11")
	model.AddConstraint("3 pineapple + 2 nougat <= 10")
	model.AddBound("0 <= pineapple <= 10")
	model.AddBound("0 <= nougat <= 10")

	f, err := os.Create("bakery.lp")
	if err != nil {
		log.Fatal(err)
	}
	if err := model.WriteLP(f); err != nil {
		f.Close()
		log.Fatal(err)
	}
	if err := f.Close(); err != nil {
		log.Fatal(err)
	}
	saved, err := lp.SolveFile("bakery.lp", lp.Options{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("LP file: %s, profit=%.2f\n", saved.Status, saved.Objective)

	lingo, err := lpgen.ParseLingo(`MAX=40 * pineapple + 50 * nougat;
2 * pineapple + 3 * nougat <= 11;
3 * pineapple + 2 * nougat <= 10;
@GIN(pineapple);
@GIN(nougat);`)
	if err != nil {
		log.Fatal(err)
	}
	parsed, err := lp.Solve(lingo, lp.Options{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("LINGO: %s, profit=%.2f\n", parsed.Status, parsed.Objective)
}
```

```text
LP file: optimal, profit=194.00
LINGO: optimal, profit=190.00
```

In the LINGO text, write the objective as `MAX=` without spaces before the equals sign. `@GIN` declares a general integer variable, which is why the LINGO version returns the whole-batch profit of 190.

## What does Go return when linear programming is infeasible or unbounded?

`lp.Solve` returns a solution with status `lp.StatusInfeasible` when the constraints contradict each other, and `lp.StatusUnbounded` when the objective can keep improving without limit. In both cases the error is `nil`, so check `sol.Status` before reading `sol.Values`; a model that can't be parsed returns an error.

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/lp"
	"github.com/HazelnutParadise/insyra/lpgen"
)

func report(label string, model *lpgen.LPModel) {
	sol, err := lp.Solve(model, lp.Options{})
	if err != nil {
		fmt.Printf("%s: error: %v\n", label, err)
		return
	}
	fmt.Printf("%s: %s\n", label, sol.Status)
	switch sol.Status {
	case lp.StatusOptimal, lp.StatusFeasible:
		fmt.Printf("  profit: %.2f\n", sol.Objective)
	}
}

func main() {
	impossible := lpgen.NewLPModel()
	impossible.SetObjective("Maximize", "40 pineapple + 50 nougat")
	impossible.AddConstraint("2 pineapple + 3 nougat <= 11")
	impossible.AddConstraint("2 pineapple + 3 nougat >= 20")
	report("impossible order", impossible)

	unlimited := lpgen.NewLPModel()
	unlimited.SetObjective("Maximize", "40 pineapple + 50 nougat")
	unlimited.AddConstraint("pineapple - nougat <= 1")
	report("no capacity limit", unlimited)

	broken := lpgen.NewLPModel()
	broken.SetObjective("Maximize", "40 pineapple + 50 nougat")
	broken.AddConstraint("2 pineapple + <= 11")
	sol, err := lp.Solve(broken, lp.Options{})
	if err == nil {
		log.Fatal(sol.Status)
	}
	fmt.Println("broken constraint:", err)
}
```

```text
impossible order: infeasible
no capacity limit: unbounded
broken constraint: lp: the model cannot be solved as written: model:7: missing variable name
```

If the search hits a time limit set in `lp.Options` through its `TimeLimit` field, the status is `lp.StatusFeasible` when the solver already has a plan, or `lp.StatusStopped` when it hasn't found one. This time limit is best-effort and doesn't include the initial continuous solve.

## Can you call SciPy from Go to check a linear programming result?

Yes. Insyra connects directly to Python through its `py` package, which passes a `DataTable` to Python as a pandas DataFrame and brings the result back to Go. The managed Python environment includes SciPy, a Python library for scientific computing, and pandas, Python's table library.

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/lp"
	"github.com/HazelnutParadise/insyra/lpgen"
	"github.com/HazelnutParadise/insyra/pd"
	"github.com/HazelnutParadise/insyra/py"
)

func main() {
	model := lpgen.NewLPModel()
	model.SetObjective("Maximize", "40 pineapple + 50 nougat")
	model.AddConstraint("2 pineapple + 3 nougat <= 11")
	model.AddConstraint("3 pineapple + 2 nougat <= 10")
	model.AddIntegerVar("pineapple")
	model.AddIntegerVar("nougat")
	sol, err := lp.Solve(model, lp.Options{})
	if err != nil {
		log.Fatal(err)
	}
	if sol.Status != lp.StatusOptimal {
		log.Fatalf("solver status: %s", sol.Status)
	}
	plan := sol.ToDataTable()

	// $v1 arrives in Python as a pandas DataFrame with the Go solution
	var comparison *insyra.DataTable
	err = py.RunCodef(&comparison, `
import pandas as pd
from scipy.optimize import milp, LinearConstraint

result = milp(
    c=[-40, -50],
    integrality=[1, 1],
    constraints=LinearConstraint([[2, 3], [3, 2]], -float("inf"), [11, 10]),
)
if not result.success:
    raise RuntimeError(result.message)

df = $v1.copy()
df = df.rename(columns={"Value": "Go"})
df["SciPy"] = result.x
df["profit"] = df["Go"] * [40, 50]
insyra.Return(df)
`, plan)
	if err != nil {
		log.Fatal(err)
	}
	comparison.Show()

	// pd.FromDataTable: convert the plan to a gpandas DataFrame without Python
	gdf, err := pd.FromDataTable(plan)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(gdf.DataFrame.String())
}
```

```text
DataTable (2 rows x 4 columns)
================================================================================
 stat: B(mean=2.00, range=[1.00, 3.00]) C(mean=2.00, range=[1.00, 3.00])
--------------------------------------------------------------------------------
RowNames   A(Variable)  B(Go)  C(SciPy)  D(profit)
---------- ------------ ------ --------- ----------
0: 0       'pineapple'      1         1         40
1: 1       'nougat'         3         3        150

+-----------+-------+
| Variable  | Value |
+-----------+-------+
| pineapple | 1     |
| nougat    | 3     |
+-----------+-------+
[2 rows x 2 columns]
```

SciPy's `milp` minimizes, so the profits go in as negative numbers. Its plan matches the Go plan: 1 batch of pineapple cakes and 3 of nougat. The first call to `py` sets up that Python environment with `uv`, which takes a little while once. `pd.FromDataTable` then converts the Go plan into a gpandas DataFrame, a pandas-style DataFrame for Go, without starting Python. For more on mixing the two languages, see [Golang vs Python for data analysis](/posts/go-vs-python-for-data-analysis/).

## Need another linear programming feature in Golang? Open an issue

If your production plan needs a constraint or a solver option that Insyra doesn't have, or a model gives a result you didn't expect, open an issue on [Insyra's GitHub issues page](https://github.com/HazelnutParadise/insyra/issues). Include the `.lp` file from `WriteLP` and the output you got.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataList](https://hazelnutparadise.github.io/insyra/#/DataList), [DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [lp](https://hazelnutparadise.github.io/insyra/#/lp), [lpgen](https://hazelnutparadise.github.io/insyra/#/lpgen), [excel](https://hazelnutparadise.github.io/insyra/#/excel), [py](https://hazelnutparadise.github.io/insyra/#/py), [pd](https://hazelnutparadise.github.io/insyra/#/pd)) · [Official site](https://insyra.hazelnut-paradise.com)

Want to do more with the same tables? See [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/), [reading and writing Excel in Golang](/posts/read-write-excel-in-go-with-insyra/) and [machine learning in Go](/posts/machine-learning-in-go-with-insyra/).
