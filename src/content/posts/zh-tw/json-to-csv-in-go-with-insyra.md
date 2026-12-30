---
title: "JSON 轉 CSV 怎麼做？用 Go 讀 JSON、攤平巢狀資料的 7 個範例"
description: "JSON 轉 CSV 用 Go 語言怎麼做？Insyra 不用先定義 struct，就能把 JSON 讀成 DataTable，攤平巢狀欄位，再輸出 CSV、Excel，也能呼叫 pandas。"
pubDate: 2026-12-30
category: guides
tags: ["json", "csv", "excel", "datatable", "pandas", "golang"]
faq: [{"q": "JSON 轉 CSV 用 Go 語言怎麼做？", "a": "JSON 轉 CSV，用 Go 語言最簡單的做法是把 JSON 讀進 Insyra（Go 語言的資料分析套件）的 `DataTable`，再用 `ToCSV` 寫出檔案，不用先定義 struct。欄位名稱會自動變成 CSV 的標題列；如果 JSON 裡有巢狀物件，攤平成一般欄位之後，每一格就只會有一個值。"}, {"q": "Golang 怎麼讀取 JSON 檔？", "a": "呼叫 `insyra.ReadJSONFile`，傳入檔案路徑，JSON 陣列裡的每個物件會變成 `DataTable` 的一列，每個鍵會變成一欄。檔案裡只有一個物件時，讀進來就是一列。"}, {"q": "Go 語言怎麼攤平巢狀 JSON？", "a": "逐列取出 `customer` 這一格的 map，把 `name` 和 `city` 分別收進兩個新欄位，再刪掉原本的巢狀欄位。攤平之後再呼叫 `ToCSV`，輸出的就是一般的表格。"}, {"q": "JSON Lines 用 Go 語言怎麼讀？", "a": "JSON Lines（也叫 JSONL、NDJSON）是一行一個 JSON 物件的檔案。`ReadJSON` 一次只讀一個 JSON 值，直接讀 JSON Lines 只會得到第一行，所以先把各行用逗號串起來，前後加上 `[` 和 `]`，組成一個 JSON 陣列再讀。"}, {"q": "pandas 的 json_normalize 可以從 Go 語言呼叫嗎？", "a": "可以。Insyra 的 `py` 套件能從 Go 執行 Python，`DataTable` 用 `$v1` 傳進 Python 時會變成 pandas DataFrame。接著用 pandas 的 `json_normalize` 攤平巢狀物件，再用 `insyra.Return` 把結果送回 Go，變回 `DataTable`。"}]
draft: false
---

JSON 轉 CSV，用 Go 語言最簡單的做法是把 JSON 讀進 [Insyra](https://github.com/HazelnutParadise/insyra)（Go 語言的資料分析套件）的 `DataTable`，再用 `ToCSV` 寫出檔案，不用先定義 struct。欄位名稱會自動變成 CSV 的標題列；如果 JSON 裡有巢狀物件，攤平成一般欄位之後，每一格就只會有一個值。

這篇準備了 7 個範例：先看標準函式庫的寫法，再用 Insyra 讀 JSON 檔、轉 CSV、攤平巢狀的 `customer`，接著處理 API 常見的外層包裝和 JSON Lines，最後輸出 Excel，並從 Go 呼叫 pandas 的 `json_normalize`。

一行就能裝好 Insyra 的所有子套件，這篇用到的 `excel`（寫 Excel）、`py`（呼叫 pandas）、`pd`（轉成 gpandas DataFrame）都包含在內：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs@v0.3.6
```

範例資料 `orders.json` 是一間茶行的 5 筆訂單。每筆訂單有訂單編號、巢狀的 `customer` 物件、`items` 商品清單、`amount` 金額和 `status` 狀態。訂單 1003 的金額是 `null`，只有訂單 1005 有 `note` 備註：

```json
[
  {
    "order_id": 1001,
    "customer": {"name": "Amy Chen", "city": "Taipei"},
    "items": [
      {"sku": "TEA-01", "qty": 2, "price": 180},
      {"sku": "CUP-07", "qty": 1, "price": 350}
    ],
    "amount": 710,
    "status": "paid"
  },
  {
    "order_id": 1002,
    "customer": {"name": "Ben Lin", "city": "Tainan"},
    "items": [
      {"sku": "TEA-02", "qty": 3, "price": 220}
    ],
    "amount": 660,
    "status": "paid"
  },
  {
    "order_id": 1003,
    "customer": {"name": "Cara Wu", "city": "Taipei"},
    "items": [
      {"sku": "POT-03", "qty": 1, "price": 1280}
    ],
    "amount": null,
    "status": "pending"
  },
  {
    "order_id": 1004,
    "customer": {"name": "Dan Hsu", "city": "Kaohsiung"},
    "items": [
      {"sku": "TEA-01", "qty": 1, "price": 180},
      {"sku": "TEA-02", "qty": 2, "price": 220}
    ],
    "amount": 620,
    "status": "shipped"
  },
  {
    "order_id": 1005,
    "customer": {"name": "Eva Kao", "city": "Tainan"},
    "items": [
      {"sku": "CUP-07", "qty": 4, "price": 350}
    ],
    "amount": 1400,
    "status": "paid",
    "note": "gift wrap"
  }
]
```

## JSON 轉 CSV 用 Go 語言寫，標準函式庫要寫幾行？

用 `encoding/json` 加 `encoding/csv`，這份訂單資料要寫 71 行：先替訂單、客戶、商品各定義一個 struct，再用迴圈把每一欄轉成文字寫進 CSV。

```go
package main

import (
	"encoding/csv"
	"encoding/json"
	"fmt"
	"log"
	"os"
	"strconv"
)

type Customer struct {
	Name string `json:"name"`
	City string `json:"city"`
}

type Item struct {
	SKU   string  `json:"sku"`
	Qty   int     `json:"qty"`
	Price float64 `json:"price"`
}

type Order struct {
	OrderID  int64    `json:"order_id"`
	Customer Customer `json:"customer"`
	Items    []Item   `json:"items"`
	Amount   *float64 `json:"amount"`
	Status   string   `json:"status"`
	Note     string   `json:"note"`
}

func main() {
	raw, err := os.ReadFile("data/orders.json")
	if err != nil {
		log.Fatal(err)
	}
	var orders []Order
	if err := json.Unmarshal(raw, &orders); err != nil {
		log.Fatal(err)
	}

	f, err := os.Create("before.csv")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()
	w := csv.NewWriter(f)
	w.Write([]string{"order_id", "customer_name", "customer_city", "items", "amount", "status", "note"})
	for _, o := range orders {
		amount := ""
		if o.Amount != nil {
			amount = strconv.FormatFloat(*o.Amount, 'f', -1, 64)
		}
		w.Write([]string{
			strconv.FormatInt(o.OrderID, 10),
			o.Customer.Name,
			o.Customer.City,
			strconv.Itoa(len(o.Items)),
			amount,
			o.Status,
			o.Note,
		})
	}
	w.Flush()
	if err := w.Error(); err != nil {
		log.Fatal(err)
	}

	out, _ := os.ReadFile("before.csv")
	fmt.Print(string(out))
}
```

```text
order_id,customer_name,customer_city,items,amount,status,note
1001,Amy Chen,Taipei,2,710,paid,
1002,Ben Lin,Tainan,1,660,paid,
1003,Cara Wu,Taipei,1,,pending,
1004,Dan Hsu,Kaohsiung,2,620,shipped,
1005,Eva Kao,Tainan,1,1400,paid,gift wrap
```

這種寫法的麻煩在於，JSON 多一個欄位，struct 和寫入的迴圈都要跟著改。如果不想定 struct，就得解碼成 `map[string]any`，再自己判斷每個值的型別。Insyra 把這一段收成兩個呼叫。

## Golang 怎麼讀取 JSON 檔？不用 struct 直接讀成資料表

呼叫 `insyra.ReadJSONFile`，傳入檔案路徑，JSON 陣列裡的每個物件會變成 `DataTable` 的一列，每個鍵會變成一欄。檔案裡只有一個物件時，讀進來就是一列。

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
)

func main() {
	// ReadJSONFile: a JSON array of objects becomes a DataTable, one row per object
	orders, err := insyra.ReadJSONFile("data/orders.json")
	if err != nil {
		log.Fatal(err)
	}

	rows, cols := orders.Size()
	fmt.Println(rows, "rows,", cols, "columns")
	orders.ShowTypes()
	orders.Show()
}
```

```text
5 rows, 6 columns
DataTable Type Info (5 rows x 6 columns)
================================================================================
RowNames   A(amount)  B(customer)            C(items)      D(order_id)  E(status)  F(note) 
---------- ---------- ---------------------- ------------- ------------ ---------- --------
DataType   number     other                  other         number       string     string  
---------- ---------- ---------------------- ------------- ------------ ---------- --------
0:         int64      map[string]any(len=2)  []any(len=2)  int64        string     nil     
1:         int64      map[string]any(len=2)  []any(len=1)  int64        string     nil     
2:         nil        map[string]any(len=2)  []any(len=1)  int64        string     nil     
3:         int64      map[string]any(len=2)  []any(len=2)  int64        string     nil     
4:         int64      map[string]any(len=2)  []any(len=1)  int64        string     string  

DataTable (5 rows x 6 columns)
================================================================================
 stat: A(mean=847.50, range=[620.00, 1400.00]) 
--------------------------------------------------------------------------------
RowNames   A(amount)  B(customer)  C(items)                                                            D(order_id)  E(status)  F(note)     
---------- ---------- ------------ ------------------------------------------------------------------- ------------ ---------- ------------
0:               710  {...2 keys}  [map[price:180 qty:2 sku:TEA-01], map[price:350 qty:1 sku:CUP-07]]         1001  'paid'     nil         
1:               660  {...2 keys}  [map[price:220 qty:3 sku:TEA-02]]                                          1002  'paid'     nil         
2:         nil        {...2 keys}  [map[price:1280 qty:1 sku:POT-03]]                                         1003  'pending'  nil         
3:               620  {...2 keys}  [map[price:180 qty:1 sku:TEA-01], map[price:220 qty:2 sku:TEA-02]]         1004  'shipped'  nil         
4:              1400  {...2 keys}  [map[price:350 qty:4 sku:CUP-07]]                                          1005  'paid'     'gift wrap' 
```

`ShowTypes` 列出每一格的型別。`710`、`1001` 這種整數會存成 `int64`，很大的整數也不會掉位數。某個物件沒有的鍵（例如 `note`）和值為 `null` 的格子，都會是 `nil`。巢狀物件會整包放在一格裡，型別是 `map[string]any`，陣列則是 `[]any`，所以 `Show` 只顯示 `{...2 keys}`。

JSON 不一定來自檔案。`ReadJSON` 也能讀 `[]byte`、字串、`io.Reader`（例如 HTTP 回應的 body）、`[]map[string]any` 或單一個 `map[string]any`。

## JSON 轉 CSV 後，巢狀欄位為什麼變成 map？Go 語言怎麼處理？

因為 `ToCSV` 會把每一格轉成文字，巢狀的 `customer` 物件就照 Go 印出 map 的樣子寫成 `map[city:Taipei name:Amy Chen]`。要讓每一格只有一個值，得先把巢狀物件拆成欄位。

```go
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/HazelnutParadise/insyra"
)

func main() {
	orders, err := insyra.ReadJSONFile("data/orders.json")
	if err != nil {
		log.Fatal(err)
	}

	// ToCSV: write the table as CSV, with column names in the first row
	if err := orders.ToCSV("orders.csv", false, true, false); err != nil {
		log.Fatal(err)
	}

	out, err := os.ReadFile("orders.csv")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Print(string(out))
}
```

```text
amount,customer,items,order_id,status,note
710,map[city:Taipei name:Amy Chen],[map[price:180 qty:2 sku:TEA-01] map[price:350 qty:1 sku:CUP-07]],1001,paid,
660,map[city:Tainan name:Ben Lin],[map[price:220 qty:3 sku:TEA-02]],1002,paid,
,map[city:Taipei name:Cara Wu],[map[price:1280 qty:1 sku:POT-03]],1003,pending,
620,map[city:Kaohsiung name:Dan Hsu],[map[price:180 qty:1 sku:TEA-01] map[price:220 qty:2 sku:TEA-02]],1004,shipped,
1400,map[city:Tainan name:Eva Kao],[map[price:350 qty:4 sku:CUP-07]],1005,paid,gift wrap
```

CSV 的欄位順序是字母順序，因為 `ReadJSONFile` 會依鍵的字母順序加入新欄位。空白的格子是缺少的值：訂單 1003 的 `amount` 是 `null`，而 `note` 只有訂單 1005 有。

## Go 語言怎麼攤平巢狀 JSON？把 customer 拆成兩欄

逐列取出 `customer` 這一格的 map，把 `name` 和 `city` 分別收進兩個新欄位，再刪掉原本的巢狀欄位。攤平之後再呼叫 `ToCSV`，輸出的就是一般的表格。

```go
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/HazelnutParadise/insyra"
)

func main() {
	orders, err := insyra.ReadJSONFile("data/orders.json")
	if err != nil {
		log.Fatal(err)
	}

	// Pull the two fields out of each nested customer object
	idx := orders.GetColIndexByName("customer")
	names := insyra.NewDataList()
	cities := insyra.NewDataList()
	for i := 0; i < orders.NumRows(); i++ {
		customer := orders.GetElement(i, idx).(map[string]any)
		names.Append(customer["name"])
		cities.Append(customer["city"])
	}
	orders.AppendCols(names.SetName("customer_name"), cities.SetName("customer_city"))
	orders.DropColsByName("customer", "items")

	if err := orders.ToCSV("orders-flat.csv", false, true, false); err != nil {
		log.Fatal(err)
	}
	out, err := os.ReadFile("orders-flat.csv")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Print(string(out))
	orders.Show()
}
```

```text
amount,order_id,status,note,customer_name,customer_city
710,1001,paid,,Amy Chen,Taipei
660,1002,paid,,Ben Lin,Tainan
,1003,pending,,Cara Wu,Taipei
620,1004,shipped,,Dan Hsu,Kaohsiung
1400,1005,paid,gift wrap,Eva Kao,Tainan
DataTable (5 rows x 6 columns)
================================================================================
 stat: A(mean=847.50, range=[620.00, 1400.00]) B(mean=1003.00, range=[1001.00, 1005.00]) 
--------------------------------------------------------------------------------
RowNames   A(amount)  B(order_id)  C(status)  D(note)      E(customer_name)  F(customer_city) 
---------- ---------- ------------ ---------- ------------ ----------------- -----------------
0:               710         1001  'paid'     nil          'Amy Chen'        'Taipei'         
1:               660         1002  'paid'     nil          'Ben Lin'         'Tainan'         
2:         nil               1003  'pending'  nil          'Cara Wu'         'Taipei'         
3:               620         1004  'shipped'  nil          'Dan Hsu'         'Kaohsiung'      
4:              1400         1005  'paid'     'gift wrap'  'Eva Kao'         'Tainan'         
```

每一格 `customer` 都是 `map[string]any`，所以迴圈用 `customer["name"]`、`customer["city"]` 取值，存進兩個 `DataList`。`AppendCols` 把它們加成 `customer_name` 和 `customer_city` 兩欄，`DropColsByName` 再移除 `customer` 和 `items`。這份 CSV 可以直接用 Excel 打開。

## Golang 怎麼讀 API 回傳的 JSON？外層包了一層物件怎麼辦？

把 `resp.Body` 直接交給 `insyra.ReadJSON`，它會讀完整個 `io.Reader`。API 如果把資料包在物件裡，例如 `{"page": 1, "orders": [...]}`，整個外層物件會變成一列，再把裝著陣列的那一格交給 `ReadJSON`，就能拿到訂單資料表。

```go
package main

import (
	"bufio"
	"bytes"
	"fmt"
	"log"
	"net/http"
	"net/http/httptest"
	"os"

	"github.com/HazelnutParadise/insyra"
)

func main() {
	// A local stand-in for an API that wraps its rows in an object
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		raw, _ := os.ReadFile("data/orders.json")
		w.Header().Set("Content-Type", "application/json")
		fmt.Fprintf(w, `{"page": 1, "orders": %s}`, raw)
	}))
	defer srv.Close()

	resp, err := http.Get(srv.URL + "/orders")
	if err != nil {
		log.Fatal(err)
	}
	defer resp.Body.Close()

	// ReadJSON reads the body; the wrapper object becomes a single row
	wrapped, err := insyra.ReadJSON(resp.Body)
	if err != nil {
		log.Fatal(err)
	}
	rows, cols := wrapped.Size()
	fmt.Println("wrapped:", rows, "row,", cols, "columns:", wrapped.ColNames())

	// The rows live inside the "orders" cell, so read that cell as JSON again
	list := wrapped.GetElement(0, wrapped.GetColIndexByName("orders"))
	orders, err := insyra.ReadJSON(list)
	if err != nil {
		log.Fatal(err)
	}
	rows, cols = orders.Size()
	fmt.Println("orders:", rows, "rows,", cols, "columns")

	// JSON Lines: join the lines into one JSON array, then read it
	f, err := os.Open("data/orders-lines.jsonl")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()
	var joined bytes.Buffer
	joined.WriteByte('[')
	scanner := bufio.NewScanner(f)
	for scanner.Scan() {
		if len(bytes.TrimSpace(scanner.Bytes())) == 0 {
			continue // skip blank lines
		}
		if joined.Len() > 1 {
			joined.WriteByte(',')
		}
		joined.Write(scanner.Bytes())
	}
	joined.WriteByte(']')
	lines, err := insyra.ReadJSON(joined.Bytes())
	if err != nil {
		log.Fatal(err)
	}
	lines.ShowTypes()
	lines.Show()
}
```

```text
wrapped: 1 row, 2 columns: [orders page]
orders: 5 rows, 6 columns
DataTable Type Info (3 rows x 3 columns)
================================================================================
RowNames   A(amount)  B(city)  C(order_id) 
---------- ---------- -------- ------------
DataType   number     string   number      
---------- ---------- -------- ------------
0:         int64      string   int64       
1:         int64      string   int64       
2:         nil        string   int64       

DataTable (3 rows x 3 columns)
================================================================================
 stat: A(mean=685.00, range=[660.00, 710.00]) C(mean=1002.00, range=[1001.00, 1003.00]) 
--------------------------------------------------------------------------------
RowNames   A(amount)  B(city)   C(order_id) 
---------- ---------- --------- ------------
0:               710  'Taipei'         1001 
1:               660  'Tainan'         1002 
2:         nil        'Taipei'         1003 
```

程式裡用本機的測試伺服器模擬 API。第一次 `ReadJSON` 得到 1 列、`orders` 和 `page` 兩欄；`orders` 那一格是 `[]any`，`ReadJSON` 也接受這種值，所以第二次呼叫就得到 5 筆訂單。

## JSON Lines 用 Go 語言怎麼讀？一行一個 JSON 物件

JSON Lines（也叫 JSONL、NDJSON）是一行一個 JSON 物件的檔案。`ReadJSON` 一次只讀一個 JSON 值，直接讀 JSON Lines 只會得到第一行，所以先把各行用逗號串起來，前後加上 `[` 和 `]`，組成一個 JSON 陣列再讀。

上一節程式最後那段 JSON Lines 迴圈就是這樣做的。串好之後交給 `ReadJSON`，3 行資料變成 3 列，數字一樣存成 `int64`。

## JSON 轉 Excel 用 Golang 怎麼做？順便寫回 JSON

先把資料表攤平，再用 `excel.Write` 寫成 `.xlsx`，參數是資料表、檔案路徑和 `excel.WriteOptions`。同一張表也能用 `ToJSON` 寫回 JSON。

```go
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/excel"
)

func main() {
	orders, err := insyra.ReadJSONFile("data/orders.json")
	if err != nil {
		log.Fatal(err)
	}

	// Flatten the nested customer object into two columns
	idx := orders.GetColIndexByName("customer")
	names := insyra.NewDataList()
	cities := insyra.NewDataList()
	for i := 0; i < orders.NumRows(); i++ {
		customer := orders.GetElement(i, idx).(map[string]any)
		names.Append(customer["name"])
		cities.Append(customer["city"])
	}
	orders.AppendCols(names.SetName("customer_name"), cities.SetName("customer_city"))
	orders.DropColsByName("customer", "items")

	// excel.Write: write the flat table to an .xlsx workbook
	err = excel.Write(orders, "orders.xlsx", excel.WriteOptions{
		Sheet:         "orders",
		IfSheetExists: excel.SheetExistsReplace,
	})
	if err != nil {
		log.Fatal(err)
	}

	// ToJSON: write the same table back out as a JSON array of objects
	if err := orders.ToJSON("orders-flat.json", true); err != nil {
		log.Fatal(err)
	}

	out, _ := os.ReadFile("orders-flat.json")
	fmt.Println(string(out))
}
```

```text
[
  {
    "amount": 710,
    "customer_city": "Taipei",
    "customer_name": "Amy Chen",
    "note": null,
    "order_id": 1001,
    "status": "paid"
  },
  {
    "amount": 660,
    "customer_city": "Tainan",
    "customer_name": "Ben Lin",
    "note": null,
    "order_id": 1002,
    "status": "paid"
  },
  {
    "amount": null,
    "customer_city": "Taipei",
    "customer_name": "Cara Wu",
    "note": null,
    "order_id": 1003,
    "status": "pending"
  },
  {
    "amount": 620,
    "customer_city": "Kaohsiung",
    "customer_name": "Dan Hsu",
    "note": null,
    "order_id": 1004,
    "status": "shipped"
  },
  {
    "amount": 1400,
    "customer_city": "Tainan",
    "customer_name": "Eva Kao",
    "note": "gift wrap",
    "order_id": 1005,
    "status": "paid"
  }
]
```

`excel.Write` 預設會把欄名寫在第一列。如果活頁簿裡已經有同名的工作表，它會回傳錯誤，除非把 `IfSheetExists` 設成 `excel.SheetExistsReplace` 直接取代那張工作表。`ToJSON` 每一列寫成一個 JSON 物件，第二個參數是 `true` 時用欄名當鍵，缺少的值會寫成 `null`。讀取 Excel 的做法可以看 [Golang 讀寫 Excel](/zh-tw/posts/read-write-excel-in-go-with-insyra/)。

## pandas 攤平 JSON 的 json_normalize，可以從 Go 語言呼叫嗎？

可以。Insyra 的 `py` 套件能從 Go 執行 Python，`DataTable` 用 `$v1` 傳進 Python 時會變成 pandas DataFrame。接著用 pandas 的 `json_normalize` 攤平巢狀物件，再用 `insyra.Return` 把結果送回 Go，變回 `DataTable`。

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/pd"
	"github.com/HazelnutParadise/insyra/py"
)

func main() {
	orders, err := insyra.ReadJSONFile("data/orders.json")
	if err != nil {
		log.Fatal(err)
	}

	// $v1 arrives in Python as a pandas DataFrame; json_normalize flattens the nested customer
	var flat *insyra.DataTable
	err = py.RunCodef(&flat, `
import pandas as pd

df = $v1
flat = pd.json_normalize(df.to_dict(orient="records"), sep="_")
flat = flat.drop(columns=["items"])
insyra.Return(flat)
`, orders)
	if err != nil {
		log.Fatal(err)
	}
	flat.Show()

	// pd.FromDataTable: the same table as a gpandas DataFrame, in pure Go
	gdf, err := pd.FromDataTable(flat)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(gdf.DataFrame.String())
}
```

```text
DataTable (5 rows x 6 columns)
================================================================================
 stat: B(mean=1003.00, range=[1001.00, 1005.00]) 
--------------------------------------------------------------------------------
RowNames   A(amount)  B(order_id)  C(status)  D(note)      E(customer_city)  F(customer_name) 
---------- ---------- ------------ ---------- ------------ ----------------- -----------------
0: 0             710         1001  'paid'             NaN  'Taipei'          'Amy Chen'       
1: 1             660         1002  'paid'             NaN  'Tainan'          'Ben Lin'        
2: 2             NaN         1003  'pending'          NaN  'Taipei'          'Cara Wu'        
3: 3             620         1004  'shipped'          NaN  'Kaohsiung'       'Dan Hsu'        
4: 4            1400         1005  'paid'     'gift wrap'  'Tainan'          'Eva Kao'        

+--------+----------+---------+-----------+---------------+---------------+
| amount | order_id | status  | note      | customer_city | customer_name |
+--------+----------+---------+-----------+---------------+---------------+
| 710    | 1001     | paid    | NaN       | Taipei        | Amy Chen      |
| 660    | 1002     | paid    | NaN       | Tainan        | Ben Lin       |
| NaN    | 1003     | pending | NaN       | Taipei        | Cara Wu       |
| 620    | 1004     | shipped | NaN       | Kaohsiung     | Dan Hsu       |
| 1400   | 1005     | paid    | gift wrap | Tainan        | Eva Kao       |
+--------+----------+---------+-----------+---------------+---------------+
[5 rows x 6 columns]
```

`json_normalize` 把 `customer` 拆成 `customer_city` 和 `customer_name`，結果和前面的 Go 迴圈一樣。差別在缺少的值：經過 pandas 之後會變成 `NaN`，Go 這邊原本是 `nil`。第一次呼叫時，`py` 會用 `uv` 建立 Python 環境，所以第一次會多花一些時間。最後 `pd.FromDataTable` 再把結果轉成 gpandas DataFrame（Go 的 pandas 風格資料表），這一步不用啟動 Python。

## Golang 處理 JSON 還缺什麼功能？到 GitHub 開 issue

如果你的 JSON 檔讀進來的結果和預期不同，或是希望能直接讀 JSON Lines，歡迎到 [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) 開 issue，附上一個小的範例檔和讀檔的程式碼最有幫助。回報 bug、提功能需求，或是問「這個用 Go 要怎麼寫？」都可以。

[Insyra GitHub](https://github.com/HazelnutParadise/insyra) · [文件](https://hazelnutparadise.github.io/insyra/)（[DataList](https://hazelnutparadise.github.io/insyra/#/DataList)、[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[excel](https://hazelnutparadise.github.io/insyra/#/excel)、[py](https://hazelnutparadise.github.io/insyra/#/py)、[pd](https://hazelnutparadise.github.io/insyra/#/pd)）· [官方網站](https://insyra.hazelnut-paradise.com)

還有其他檔案格式要處理？可以看 [Golang Parquet](/zh-tw/posts/parquet-in-go-with-insyra/) 和 [Golang SQL 查詢轉成 DataTable](/zh-tw/posts/sql-to-datatable-in-go/)。第一次接觸 Insyra，可以從[用 Insyra 做第一份 Go 資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)開始。
