---
title: "線性規劃怎麼做？用 Go 解最大利潤、最低成本的 7 個範例"
description: "線性規劃用 Go 語言怎麼解？用 Insyra 求最大利潤、最低成本和整數解，從 CSV 建立模型，並串接 Python 和 pandas。"
pubDate: 2027-01-02
category: guides
tags: ["linear-programming", "optimization", "datatable", "csv", "pandas", "golang"]
faq: [{"q": "線性規劃用 Go 語言怎麼解？", "a": "在 Insyra 的 `lpgen.NewLPModel()` 建立的模型上，用 `SetObjective` 設定目標函數、`AddConstraint` 加限制條件、`AddBound` 設變數範圍，最後呼叫 `lp.Solve`。方程式直接寫成字串，係數和變數之間空一格。"}, {"q": "Golang 怎麼做整數規劃？", "a": "要讓 Insyra 的線性規劃答案只能是整數，就用 `lpgen` 模型的 `AddIntegerVar` 宣告該變數；只能選「做或不做」的決定，則用 `AddBinaryVar` 宣告成 0 或 1 的二元變數。"}, {"q": "Go 語言怎麼用線性規劃算出最低成本？", "a": "把 Insyra `lpgen` 模型中 `SetObjective` 的第一個參數改成 `\"Minimize\"`，「至少要有多少」的條件用 `>=` 來寫。解完後呼叫 `sol.ToDataTable()`，結果會變成 Insyra 的資料表 `DataTable`。"}, {"q": "Golang 怎麼從 CSV 建立線性規劃模型？", "a": "用 `insyra.ReadCSV` 把 CSV 讀進 `DataTable`，再把讀到的資料逐列組成方程式，交給 `lp.Solve`。之後要新增產品，只要在 CSV 多加一列。"}, {"q": "線性規劃出現無可行解，Golang 會回傳什麼？", "a": "條件互相矛盾時，Insyra 的 `lp.Solve` 回傳的狀態是 `lp.StatusInfeasible`；目標可以無限增大時，狀態是 `lp.StatusUnbounded`。這兩種情況的 `err` 都是 `nil`，要先看 `sol.Status` 再讀 `sol.Values`；方程式本身寫錯，才會回傳錯誤。"}, {"q": "Go 語言能同時用 Python 和 pandas 解線性規劃嗎？", "a": "可以。Insyra 透過 `py` 套件直接在 Go 裡執行 Python，傳進去的 `DataTable` 會變成 pandas（Python 的資料表套件）的 DataFrame，算完再送回 Go。Insyra 管理的 Python 環境已經包含 SciPy 和 pandas，SciPy 是 Python 的科學運算套件。"}]
draft: false
---

線性規劃用 Go 語言解，可以先用 [Insyra](https://github.com/HazelnutParadise/insyra) 的 `lpgen` 套件寫下目標函數和限制條件，再交給 `lp` 套件的 `lp.Solve` 找出最佳解。Insyra 是 Go 語言的資料分析套件，`lp` 預設使用以 Go 寫成的 go-milp 求解器，不用另外安裝求解程式。

在台灣，不管是上作業研究課算最大利潤，還是在公司打開 Excel 的規劃求解，題目通常都長得差不多：資源有限，要決定每樣東西做多少。如果排產每天都要重算，把同樣的算式寫成 Go 程式，就能接到自己的後台。這篇用一家示範甜點店寫了 7 個 Insyra 範例，另外附一段用迴圈窮舉的寫法做對照；店裡的成本、利潤和存貨都是示範數字。

一行就能裝好 Insyra 的所有子套件，這篇用到 `lpgen`（建立模型）、`lp`（求解）、`excel`（匯出 Excel）、`py`（執行 Python 和 pandas）、`pd`（轉成 gpandas DataFrame）：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs@v0.3.6
```

## Go 語言要怎麼把線性規劃題目寫成程式？

在 Insyra 的 `lpgen.NewLPModel()` 建立的模型上，用 `SetObjective` 設定目標函數、`AddConstraint` 加限制條件、`AddBound` 設變數範圍，最後呼叫 `lp.Solve`。方程式直接寫成字串，係數和變數之間空一格。

甜點店今天有 11 公斤麵粉，烤箱還能用 10 小時，兩種產品各最多做 10 批：

| 產品 | 每批利潤（元） | 每批麵粉（公斤） | 每批烤箱時間（小時） |
|---|---:|---:|---:|
| 鳳梨酥 `pineapple` | 40 | 2 | 3 |
| 牛軋糖 `nougat` | 50 | 3 | 2 |

牛軋糖每批賺比較多，卻也吃掉比較多麵粉，所以不能只看利潤就全做牛軋糖：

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

沒有限定整數時，最佳解是鳳梨酥 1.6 批、牛軋糖 2.6 批，利潤 194 元。如果產品是論斤賣的糖果，這個答案就能用。

## 線性規劃算出小數怎麼辦？Go 語言如何做整數規劃？

要讓 Insyra 的線性規劃答案只能是整數，就用 `lpgen` 模型的 `AddIntegerVar` 宣告該變數；只能選「做或不做」的決定，則用 `AddBinaryVar` 宣告成 0 或 1 的二元變數。

只有兩種產品時，也可以自己寫兩層迴圈，把每一種整數組合都試一遍：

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

產品一多，迴圈就得跟著一層層加。換成 Insyra，只要在模型裡標出整數變數。下面第二個模型還讓店家決定要不要花 30 元加叫一次貨，多拿 2 公斤麵粉，烤箱也能多用 2 小時：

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

如果把前面的 1.6 和 2.6 四捨五入成 2 和 3，會需要 13 公斤麵粉和 12 小時烤箱，兩樣都不夠；直接捨去成 1 和 2，利潤只剩 140 元。整數規劃找到的最佳解是鳳梨酥 1 批、牛軋糖 3 批，利潤 190 元，和迴圈的結果相同。加入叫貨選項後，`extra` 是 1，扣掉叫貨成本還能賺 200 元。

## Go 語言怎麼用線性規劃算出最低成本？

把 Insyra `lpgen` 模型中 `SetObjective` 的第一個參數改成 `"Minimize"`，「至少要有多少」的條件用 `>=` 來寫。解完後呼叫 `sol.ToDataTable()`，結果會變成 Insyra 的資料表 `DataTable`。

換成採購原料的題目：甜點店至少需要 11 公斤麵粉和 8 公斤糖。小包裝一包 120 元，有 2 公斤麵粉和 1 公斤糖；大包裝一包 200 元，麵粉和糖各 3 公斤：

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

最省的買法是 1 包小包裝加 3 包大包裝，共 720 元。麵粉剛好 11 公斤，糖有 10 公斤，多出來的 2 公斤可以留給週末的客人試吃。

## Golang 怎麼用 CSV 裡的多種產品建立線性規劃模型？

用 `insyra.ReadCSV` 把 CSV 讀進 `DataTable`，再把讀到的資料逐列組成方程式，交給 `lp.Solve`。之後要新增產品，只要在 CSV 多加一列。

示範檔 `data/products.csv` 多了一種餅乾，最多賣得出 3 批：

```csv
product,profit,flour,oven,max_orders
pineapple,40,2,3,10
nougat,50,3,2,10
cookie,25,1,1,3
```

`num` 會依欄位名稱取出儲存格，再用 `insyra.ToFloat64Safe` 轉成數字。`product` 欄會直接當成變數名稱，所以用沒有空格的英文名稱：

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

加入餅乾後，計畫變成鳳梨酥 1 批、牛軋糖 2 批、餅乾 3 批，利潤 215 元。程式開頭的 `SetLogLevel` 只留下警告和錯誤，平常讀 CSV 時出現的編碼偵測訊息就不會印出來。結果同時存成 `plan.csv` 和 `plan.xlsx` 的 `plan` 工作表；設定 `excel.SheetExistsReplace`，重跑程式時會取代同一個工作表。想看更多試算表的讀寫方式，可以參考 [Golang 讀寫 Excel](/zh-tw/posts/read-write-excel-in-go-with-insyra/)。

## 既有的 LP 檔或 LINGO 模型，Go 語言讀得進來嗎？

讀得進來。CPLEX LP 格式的檔案可以直接傳給 `lp.SolveFile`，而 LINGO（另一種寫最佳化模型的語言）的模型可以用 `lpgen.ParseLingo` 轉成 `lpgen` 模型再求解。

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

存下來的 LP 檔保留原本的連續變數，所以利潤是 194。LINGO 版本用 `@GIN` 把兩個變數設成整數，得到 190；寫 LINGO 的目標式時，開頭要寫成沒有空格的 `MAX=`。

## 線性規劃出現無可行解，Golang 會回傳什麼？

條件互相矛盾時，Insyra 的 `lp.Solve` 回傳的狀態是 `lp.StatusInfeasible`；目標可以無限增大時，狀態是 `lp.StatusUnbounded`。這兩種情況的 `err` 都是 `nil`，要先看 `sol.Status` 再讀 `sol.Values`；方程式本身寫錯，才會回傳錯誤。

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

第一個模型要求麵粉用量同時不超過 11 公斤、又不低於 20 公斤，第二個模型則完全沒有限制產能。如果用 `lp.Options` 的 `TimeLimit` 設定求解時間，時間到時已經有答案會得到 `lp.StatusFeasible`，還沒找到答案則是 `lp.StatusStopped`。這個時限不保證剛好準時停止，因為一開始的連續型求解不算在內。

## Go 語言能同時用 Python 和 pandas 解線性規劃嗎？

可以。Insyra 透過 `py` 套件直接在 Go 裡執行 Python，傳進去的 `DataTable` 會變成 pandas（Python 的資料表套件）的 DataFrame，算完再送回 Go。Insyra 管理的 Python 環境已經包含 SciPy 和 pandas，SciPy 是 Python 的科學運算套件。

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

SciPy 的 `milp` 預設是求最小值，所以程式把利潤改成負數傳入。SciPy 和 Go 得到同樣的結果：鳳梨酥 1 批、牛軋糖 3 批。第一次呼叫 `py` 時會用 `uv` 建立 Python 環境，需要等一下。最後用 `pd.FromDataTable` 把結果轉成 gpandas DataFrame（Go 裡類似 pandas 的資料表），這個轉換不會啟動 Python。兩種語言怎麼分工，可以再看 [Go 與 Python 做資料分析的比較](/zh-tw/posts/go-vs-python-for-data-analysis/)。

## 用 Golang 做線性規劃遇到問題，要去哪裡回報？

歡迎到 [Insyra 的 GitHub issues](https://github.com/HazelnutParadise/insyra/issues) 開 issue，不管是求解結果不如預期，還是希望增加新的限制條件或求解功能都可以。附上 `WriteLP` 存下的 `.lp` 檔和程式輸出，會更容易重現問題。

[Insyra GitHub](https://github.com/HazelnutParadise/insyra) · [文件](https://hazelnutparadise.github.io/insyra/)（[DataList](https://hazelnutparadise.github.io/insyra/#/DataList)、[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[lp](https://hazelnutparadise.github.io/insyra/#/lp)、[lpgen](https://hazelnutparadise.github.io/insyra/#/lpgen)、[excel](https://hazelnutparadise.github.io/insyra/#/excel)、[py](https://hazelnutparadise.github.io/insyra/#/py)、[pd](https://hazelnutparadise.github.io/insyra/#/pd)）· [官方網站](https://insyra.hazelnut-paradise.com)

接著可以看 [用 Insyra 做第一份 Go 資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)，或把資料庫裡的產品資料[從 SQL 讀進 DataTable](/zh-tw/posts/sql-to-datatable-in-go/)。
