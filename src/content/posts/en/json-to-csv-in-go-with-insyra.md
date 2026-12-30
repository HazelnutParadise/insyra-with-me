---
title: "Golang JSON to CSV: Read JSON into a DataTable with Insyra"
description: "Golang JSON to CSV with Insyra: read a JSON file into a DataTable without a struct, flatten nested objects, and write CSV, Excel or JSON back out."
pubDate: 2026-12-30
category: guides
tags: ["json", "csv", "excel", "datatable", "pandas", "golang"]
faq: [{"q": "How do you convert JSON to CSV in Golang?", "a": "Read the JSON into a `DataTable` with `insyra.ReadJSONFile`, then call `ToCSV` on the table. For flat JSON, those two calls are the whole conversion."}, {"q": "How do you read a JSON file in Go without a struct?", "a": "Call `insyra.ReadJSONFile` with the file path. It reads a JSON array of objects and returns a `DataTable` with one row per object and one column per key, and a file that holds a single object loads as one row."}, {"q": "How do you flatten nested JSON in Golang?", "a": "Read the nested object out of each cell, copy the fields you want into new columns, and drop the nested column. After that, `ToCSV` writes one plain value per cell."}, {"q": "How do you read JSON from an HTTP response in Go?", "a": "Pass the response body to `insyra.ReadJSON`. It reads any `io.Reader` in full, so `resp.Body` works directly. When the API wraps its rows in an object, the wrapper becomes one row, and reading the cell that holds the array gives you the table."}, {"q": "Can you call pandas json_normalize from Go?", "a": "Yes. Insyra's `py` package runs Python from Go, and a `DataTable` passed as `$v1` arrives in Python as a pandas DataFrame. pandas `json_normalize` then flattens nested objects into columns named like `customer_city`, and `insyra.Return` sends the result back as a `DataTable`."}]
draft: false
---

An API hands you a JSON file, and the next thing anyone asks for is a spreadsheet. Getting from one to the other in Go usually means writing a struct for every shape the JSON might take, then walking the result field by field to write CSV. Skip the struct, and you get `map[string]any` values that you still have to sort out by hand.

[Insyra](https://github.com/HazelnutParadise/insyra) is a data analysis library for Golang, and it reads JSON straight into a `DataTable`, its table type. From there, one call writes CSV, another writes Excel, and nested objects can be flattened into columns. This post turns a sample file of five tea-shop orders into CSV, flattens the nested customer, reads a wrapped API response and JSON Lines, writes an Excel file, and hands the table to pandas.

One line installs every Insyra package, including `excel` for the workbook, `py` for calling pandas and `pd` for the gpandas bridge:

```bash
go get github.com/HazelnutParadise/insyra/allpkgs@v0.3.6
```

The sample file, `orders.json`, is a JSON array of five orders. Each order has an id, a nested `customer` object, a list of `items`, an `amount` and a `status`. Order 1003 has `"amount": null`, and only order 1005 has a `note`:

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

## How do you convert JSON to CSV in Golang?

Read the JSON into a `DataTable` with `insyra.ReadJSONFile`, then call `ToCSV` on the table. For flat JSON, those two calls are the whole conversion.

With the standard library, the same job starts with types. Here is the version built from `encoding/json` and `encoding/csv`: a struct for the order, a nested struct for the customer, a pointer so a `null` amount stays empty, and a loop that formats every field as text.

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

That program is 71 lines long, and every new field in the JSON means another struct field and another column in the loop. The Insyra version doesn't need to know the fields in advance:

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

The CSV has one column per key, in alphabetical order, because `ReadJSONFile` adds new columns in sorted key order. Missing values come out as empty cells: the `null` amount of order 1003, and `note` for every order except 1005. The nested `customer` and `items` values, though, land in the CSV as Go's printed form of a map, `map[city:Taipei name:Amy Chen]`. That's not what a spreadsheet wants, so the nested objects need flattening first.

## How do you read a JSON file in Go without a struct?

Call `insyra.ReadJSONFile` with the file path. It reads a JSON array of objects and returns a `DataTable` with one row per object and one column per key, and a file that holds a single object loads as one row.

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

`ShowTypes` shows how each value was typed. Whole-number literals such as `710` and `1001` become `int64`, so large integers keep every digit. A key missing from some objects, like `note`, and a `null` value both show up as `nil`. Nested objects become `map[string]any` cells and arrays become `[]any` cells, which is why they print as `{...2 keys}` in `Show`.

`ReadJSON` does the same for JSON that isn't in a file: it accepts `[]byte`, a string, an `io.Reader` such as an HTTP response body, a `[]map[string]any` or a single `map[string]any`.

## How do you flatten nested JSON in Golang?

Read the nested object out of each cell, copy the fields you want into new columns, and drop the nested column. After that, `ToCSV` writes one plain value per cell.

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

Each `customer` cell is a `map[string]any`, so the loop reads `customer["name"]` and `customer["city"]` for every row and collects them in two `DataList` columns. `AppendCols` adds them as `customer_name` and `customer_city`, and `DropColsByName` removes `customer` and the `items` list. The flat CSV is ready to open in Excel or load into another program. If the nested objects are deep or differ from row to row, pandas has `json_normalize` for that, and the pandas section below calls it from Go.

## How do you read JSON from an HTTP response in Go?

Pass the response body to `insyra.ReadJSON`. It reads any `io.Reader` in full, so `resp.Body` works directly. When the API wraps its rows in an object, the wrapper becomes one row, and reading the cell that holds the array gives you the table.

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

The local test server returns `{"page": 1, "orders": [...]}`. `ReadJSON` turns that into one row with the columns `orders` and `page`. The `orders` cell holds the array of orders as `[]any`, and `ReadJSON` accepts that value too, so the second call returns the five orders as a table.

The same program reads JSON Lines, a file with one JSON object per line. `ReadJSON` expects one JSON value, an array or an object, so the loop joins the lines with commas between `[` and `]` and reads the result as an array. The numbers stay `int64`, just as they do when reading a file.

## How do you convert JSON to Excel in Golang?

Flatten the table, then call `excel.Write` with the table, the file path and `excel.WriteOptions`. The same table can go back out as JSON with `ToJSON`.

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

`excel.Write` writes the column names as the header row by default. If the workbook already has a sheet with that name, it stops with an error unless `IfSheetExists` is `excel.SheetExistsReplace`, which replaces that sheet. `ToJSON` writes one JSON object per row, keyed by column name when the second argument is `true`, and missing values become `null`. More Excel options, such as reading a sheet back, are in [reading and writing Excel in Golang](/posts/read-write-excel-in-go-with-insyra/).

## Can you call pandas json_normalize from Go?

Yes. Insyra's `py` package runs Python from Go, and a `DataTable` passed as `$v1` arrives in Python as a pandas DataFrame. pandas `json_normalize` then flattens nested objects into columns named like `customer_city`, and `insyra.Return` sends the result back as a `DataTable`.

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

pandas `json_normalize` splits the `customer` object into `customer_city` and `customer_name`, the same result as the Go loop above. Missing values come back as `NaN`, where the Go path keeps them as `nil`. The first call sets up the Python environment with `uv`, so it takes a while once. `pd.FromDataTable` then converts the result to a gpandas DataFrame, a pandas-style DataFrame for Go, without starting Python. More ways to mix Go and Python are in [Golang vs Python for data analysis](/posts/go-vs-python-for-data-analysis/).

## Missing a JSON feature in Golang? Open an issue

If a JSON file of yours loads differently than you expected, or you need something like reading JSON Lines directly, open an issue at [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) with a small sample file and the code that reads it. Bug reports, feature requests and "how do I do this in Go?" questions are all welcome.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataList](https://hazelnutparadise.github.io/insyra/#/DataList), [DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [excel](https://hazelnutparadise.github.io/insyra/#/excel), [py](https://hazelnutparadise.github.io/insyra/#/py), [pd](https://hazelnutparadise.github.io/insyra/#/pd)) · [Official site](https://insyra.hazelnut-paradise.com)

Working with other files? See [Golang Parquet](/posts/parquet-in-go-with-insyra/) and [loading a SQL query into a DataTable](/posts/sql-to-datatable-in-go/). New here? Start with [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/).
