---
title: "Golang SQL 轉 DataFrame：用 gorm 把查詢讀成資料表的 6 個用法"
description: "Golang 怎麼把 SQL 查詢結果轉成 DataFrame？用 Insyra 一行讀進資料表，附參數化查詢、日期型別、大表分批讀取、寫回資料庫與串 Python pandas。"
pubDate: 2026-12-05
category: guides
tags: ["sql", "gorm", "sqlite", "datatable", "golang", "go語言", "dataframe", "資料分析"]
faq: [{"q": "Golang 怎麼把 SQL 查詢結果轉成 DataFrame？", "a": "拿 gorm 連線呼叫 insyra.ReadSQL(db, \"\", insyra.ReadSQLOptions{Query: \"SELECT ...\", Params: []any{...}})，就會帶著參數執行查詢，直接回傳一張 DataTable。不用自己寫 struct，也不用寫 rows.Scan 迴圈。"}, {"q": "Go 語言讀 SQL，日期為什麼變成字串？", "a": "SQLite 把日期存成文字，所以 ReadSQL 讀回來就是字串。在 ReadSQLOptions 加上 ParseDates: []string{\"ordered_at\"}，那一欄就會變成 time.Time。"}, {"q": "Golang 要怎麼讀取超大的 SQL 資料表，才不會吃光記憶體？", "a": "用 insyra.ReadSQLStream 並設定 ChunkSize，查詢結果會一批一批變成 DataTable 從 channel 送出來，一次只處理一批。中途不讀了的話，要把 channel 讀完或取消 context。"}, {"q": "Golang 怎麼把資料表寫回 SQL？", "a": "呼叫 dt.ToSQL(db, \"表名\")。表已經存在時預設會回傳錯誤；把 IfExists 設成 SQLActionIfTableExistsReplace 會取代整張表，設成 SQLActionIfTableExistsAppend 則會接在原本的資料後面。"}]
draft: false
---

查詢寫好了，撈出來的剛好是你要的資料。接下來卻要先定義一個每欄都要對上欄位的 struct、寫 `rows.Next()` 迴圈、用 `Scan` 把欄位照順序一個一個列出來、再塞進 slice，結果只是想把其中一欄加總。

其實有短很多的寫法。這篇整理 Golang SQL 轉 DataFrame 最常用到的 6 個用法，每段都附可以直接複製的程式碼和實際輸出：

1. 把 SQL 資料表一行讀成 DataTable
2. 用參數化查詢，只撈需要的資料
3. 修正日期和欄位型別
4. 大表分批讀取
5. 把結果寫回 SQL 資料表
6. 把資料交給 Python pandas

範例用的是 Go 的資料分析套件 [Insyra](https://github.com/HazelnutParadise/insyra)，資料讀進來是一張 `DataTable`（資料表），接著就能分組、統計、畫圖。如果你在找能直接接 SQL 的 Golang DataFrame 套件，又不想自己寫一層對應程式，可以從這篇開始。

一行就把 Insyra 所有子套件裝好，再裝一個 gorm 驅動連資料庫。這篇用純 Go 的 SQLite 驅動，不用設定 cgo：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
go get github.com/glebarez/sqlite gorm.io/gorm
```

## Golang 怎麼用 SQLite 準備練習資料？

用 gorm 開資料庫，下幾行 SQL 就好。後面的範例都讀 `shop.db` 裡的 `orders` 資料表：兩間門市、四天內賣的茶、咖啡和可可。下面這支程式會把它建好：

```go
package main

import (
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}
	stmts := []string{
		`DROP TABLE IF EXISTS orders`,
		`DROP TABLE IF EXISTS store_summary`,
		`CREATE TABLE orders (
			id INTEGER PRIMARY KEY,
			ordered_at TEXT,
			store TEXT,
			product TEXT,
			units INTEGER,
			price REAL
		)`,
		`INSERT INTO orders VALUES
			(1, '2026-11-01 09:15:00', 'Taipei', 'tea',    12, 250.0),
			(2, '2026-11-01 11:40:00', 'Tainan', 'tea',     8, 250.0),
			(3, '2026-11-02 10:05:00', 'Taipei', 'coffee',  5, 320.5),
			(4, '2026-11-02 14:30:00', 'Tainan', 'coffee',  9, 320.5),
			(5, '2026-11-03 09:50:00', 'Taipei', 'tea',     7, 250.0),
			(6, '2026-11-03 16:20:00', 'Tainan', 'cocoa',   4, 180.0),
			(7, '2026-11-04 12:00:00', 'Taipei', 'cocoa',  11, 180.0),
			(8, '2026-11-04 15:45:00', 'Tainan', 'tea',    10, 250.0)`,
	}
	for _, s := range stmts {
		if err := db.Exec(s).Error; err != nil {
			panic(err)
		}
	}
}
```

如果你用的是 PostgreSQL 或 MySQL，只有開頭那幾行不同：改用該資料庫的 gorm 驅動開連線，例如 `gorm.Open(mysql.Open(dsn), &gorm.Config{})`，後面的 `ReadSQL`、`ToSQL` 一個字都不用改。

## Go 語言查 SQL 一定要寫 struct 和 rows.Scan 嗎？

不用。`insyra.ReadSQL` 會把查到的資料直接變成 `DataTable`，欄位名稱和型別都從查詢結果來。先看一般用 `database/sql` 的寫法：定義 struct、跑迴圈、每個欄位都 `Scan`，最後還要手動加總每個品項的數量：

```go
package main

import (
	"database/sql"
	"fmt"

	_ "github.com/glebarez/go-sqlite"
)

type Order struct {
	ID      int64
	Store   string
	Product string
	Units   int64
	Price   float64
}

func main() {
	db, err := sql.Open("sqlite", "shop.db")
	if err != nil {
		panic(err)
	}
	defer db.Close()

	rows, err := db.Query("SELECT id, store, product, units, price FROM orders WHERE store = ?", "Tainan")
	if err != nil {
		panic(err)
	}
	defer rows.Close()

	var orders []Order
	for rows.Next() {
		var o Order
		if err := rows.Scan(&o.ID, &o.Store, &o.Product, &o.Units, &o.Price); err != nil {
			panic(err)
		}
		orders = append(orders, o)
	}
	if err := rows.Err(); err != nil {
		panic(err)
	}

	// Now total the units per product... by hand.
	units := map[string]int64{}
	for _, o := range orders {
		units[o.Product] += o.Units
	}
	fmt.Println(units)
}
```

```text
map[cocoa:4 coffee:9 tea:18]
```

同一個問題換成 `ReadSQL`：查詢帶著參數執行，加總交給 `GroupBy`：

```go
package main

import (
	"github.com/HazelnutParadise/insyra"
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}

	orders, err := insyra.ReadSQL(db, "", insyra.ReadSQLOptions{
		Query:  "SELECT product, units FROM orders WHERE store = ?",
		Params: []any{"Tainan"},
	})
	if err != nil {
		panic(err)
	}

	byProduct := orders.GroupBy("product").Aggregate(
		insyra.AggregateConfig{SourceCol: "units", Op: insyra.OpSum, As: "units"},
	)
	byProduct.Show()
}
```

```text
DataTable (3 rows x 2 columns)
================================================================================
 stat: B(mean=10.33, range=[4.00, 18.00]) 
--------------------------------------------------------------------------------
RowNames   A(product)  B(units) 
---------- ----------- ---------
0:         'tea'             18 
1:         'coffee'           9 
2:         'cocoa'            4 
```

沒有 struct，沒有 `Scan`，明天查詢多加一個欄位，其他程式也不用跟著改。

## Golang 怎麼把 SQL 資料表讀成 DataFrame？

把 gorm 連線和資料表名稱交給 `insyra.ReadSQL`，整張表就會讀成一張 `DataTable`：

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}

	// The whole table.
	orders, err := insyra.ReadSQL(db, "orders")
	if err != nil {
		panic(err)
	}
	rows, cols := orders.Size()
	fmt.Println("rows:", rows, "cols:", cols, "columns:", orders.ColNames())

	// A table with the id column as row names, newest first, three rows.
	top, err := insyra.ReadSQL(db, "orders", insyra.ReadSQLOptions{
		IndexCol: "id",
		Columns:  []string{"id", "store", "product", "units"},
		OrderBy:  "id DESC",
		Limit:    3,
	})
	if err != nil {
		panic(err)
	}
	fmt.Println("-- IndexCol, Columns, OrderBy, Limit --")
	top.Show()
}
```

```text
rows: 8 cols: 6 columns: [id ordered_at store product units price]
-- IndexCol, Columns, OrderBy, Limit --
DataTable (3 rows x 3 columns)
================================================================================
 stat: C(mean=8.33, range=[4.00, 11.00]) 
--------------------------------------------------------------------------------
RowNames   A(store)  B(product)  C(units) 
---------- --------- ----------- ---------
0: 8       'Tainan'  'tea'             10 
1: 7       'Taipei'  'cocoa'           11 
2: 6       'Tainan'  'cocoa'            4 
```

第二個呼叫用了幾個選項：`IndexCol` 把 `id` 欄變成列名稱（概念和 pandas `read_sql` 的 `index_col` 一樣），`Columns` 指定要哪些欄，`OrderBy`、`Limit`、`Offset` 控制排序和筆數。`OrderBy` 和 `WhereClause` 是直接放進去的 SQL 文字，不要把使用者輸入放進去；有使用者輸入的條件，請用下一段的參數化查詢。

## Go 語言怎麼用 gorm 參數化查詢，把 SQL 結果讀進資料表？

把 SQL 寫在 `ReadSQLOptions.Query`，要代入的值放進 `Params`。任何 `SELECT` 都可以，連 JOIN 和計算欄位都行，`?` 佔位符由資料庫驅動負責代入：

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}

	// Any SELECT you can write, with bound parameters.
	tainanTea, err := insyra.ReadSQL(db, "", insyra.ReadSQLOptions{
		Query: `SELECT ordered_at, product, units, units * price AS revenue
		        FROM orders
		        WHERE store = ? AND units >= ?
		        ORDER BY ordered_at`,
		Params: []any{"Tainan", 8},
	})
	if err != nil {
		panic(err)
	}
	fmt.Println("-- query with params --")
	tainanTea.Show()
}
```

```text
-- query with params --
DataTable (3 rows x 4 columns)
================================================================================
 stat: C(mean=9.00, range=[8.00, 10.00]) 
--------------------------------------------------------------------------------
RowNames   A(ordered_at)          B(product)  C(units)  D(revenue) 
---------- ---------------------- ----------- --------- -----------
0:         '2026-11-01 11:40:00'  'tea'              8        2000 
1:         '2026-11-02 14:30:00'  'coffee'           9      2884.5 
2:         '2026-11-04 15:45:00'  'tea'             10        2500 
```

設了 `Query` 之後，資料表名稱會被忽略，所以第二個參數傳空字串就好。查詢可能跑很久的話，改用 `ReadSQLContext`，第一個參數傳 `context.Context`，設了逾時就能中途停掉。

## Golang SQL 日期變成字串怎麼辦？怎麼指定欄位型別？

SQLite 把日期存成文字，所以日期欄讀回來是字串。用 `ParseDates` 轉成 `time.Time`，用 `DType` 強制指定某一欄的 Go 型別。下面同一張表用兩種方式讀，再用 `ShowTypes` 印出型別：

```go
package main

import (
	"fmt"
	"reflect"

	"github.com/HazelnutParadise/insyra"
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}

	before, err := insyra.ReadSQL(db, "orders", insyra.ReadSQLOptions{
		Columns: []string{"ordered_at", "units", "price"},
		Limit:   2,
	})
	if err != nil {
		panic(err)
	}
	fmt.Println("-- default types --")
	before.ShowTypes()

	after, err := insyra.ReadSQL(db, "orders", insyra.ReadSQLOptions{
		Columns:    []string{"ordered_at", "units", "price"},
		Limit:      2,
		ParseDates: []string{"ordered_at"},
		DType:      map[string]reflect.Type{"units": reflect.TypeFor[float64]()},
	})
	if err != nil {
		panic(err)
	}
	fmt.Println("-- ParseDates + DType --")
	after.ShowTypes()
}
```

```text
-- default types --
DataTable Type Info (2 rows x 3 columns)
================================================================================
RowNames   A(ordered_at)  B(units)  C(price) 
---------- -------------- --------- ---------
DataType   string         number    number   
---------- -------------- --------- ---------
0:         string         int64     float64  
1:         string         int64     float64  

-- ParseDates + DType --
DataTable Type Info (2 rows x 3 columns)
================================================================================
RowNames   A(ordered_at)  B(units)  C(price) 
---------- -------------- --------- ---------
DataType   time           number    number   
---------- -------------- --------- ---------
0:         time.Time      float64   float64  
1:         time.Time      float64   float64  
```

`ordered_at` 變成了 `time.Time`，`units` 則從 `int64` 變成 `float64`。數值欄預設會讀成 `int64` 和 `float64`；MySQL 驅動常把數字當成位元組回傳，`ReadSQL` 會看欄位型別幫你轉好；`BLOB` 欄位則維持位元組。

## Go 語言怎麼讀取超大的 SQL 資料表，才不會吃光記憶體？

用 `insyra.ReadSQLStream`。查詢只跑一次，結果一批一批變成 `DataTable` 從 channel 送出來，每批 `ChunkSize` 列（預設 1000）：

```go
package main

import (
	"context"
	"fmt"

	"github.com/HazelnutParadise/insyra"
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	chunks, err := insyra.ReadSQLStream(ctx, db, "orders", insyra.ReadSQLOptions{ChunkSize: 3})
	if err != nil {
		panic(err)
	}
	for chunk := range chunks {
		if chunk.Err != nil {
			panic(chunk.Err)
		}
		rows, _ := chunk.Table.Size()
		fmt.Println("chunk rows:", rows)
	}
}
```

```text
chunk rows: 3
chunk rows: 3
chunk rows: 2
```

這張表有 8 列、批次大小設 3，所以分成 3、3、2 三批。每一批都是正常的 `DataTable`，可以先分組、彙總或寫到別的地方，再處理下一批。要把 channel 讀到關閉為止；中途不讀了的話，記得取消 context，不然背景讀取的 goroutine 和資料庫連線會一直開著。

## Golang 怎麼把資料表寫回 SQL？

呼叫 `dt.ToSQL(db, "表名")`。它會建立資料表、依資料推斷欄位型別，再分批 INSERT。下面把訂單依門市加總，存成 `store_summary`：

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}

	orders, err := insyra.ReadSQL(db, "", insyra.ReadSQLOptions{
		Query: "SELECT store, product, units, units * price AS revenue FROM orders",
	})
	if err != nil {
		panic(err)
	}

	byStore := orders.GroupBy("store").Aggregate(
		insyra.AggregateConfig{SourceCol: "units", Op: insyra.OpSum, As: "units"},
		insyra.AggregateConfig{SourceCol: "revenue", Op: insyra.OpSum, As: "revenue"},
	)
	fmt.Println("-- by store --")
	byStore.Show()

	// First write creates the table.
	if err := byStore.ToSQL(db, "store_summary"); err != nil {
		panic(err)
	}

	// A second write fails by default instead of overwriting.
	err = byStore.ToSQL(db, "store_summary")
	fmt.Println("second write:", err)

	// Say what you want: replace the table (or append to it).
	if err := byStore.ToSQL(db, "store_summary", insyra.ToSQLOptions{
		IfExists: insyra.SQLActionIfTableExistsReplace,
	}); err != nil {
		panic(err)
	}

	back, err := insyra.ReadSQL(db, "store_summary")
	if err != nil {
		panic(err)
	}
	fmt.Println("-- read back --")
	back.Show()
}
```

```text
-- by store --
DataTable (2 rows x 3 columns)
================================================================================
 stat: B(mean=33.00, range=[31.00, 35.00]) C(mean=8218.50, range=[8104.50, 8332.50]) 
--------------------------------------------------------------------------------
RowNames   A(store)  B(units)  C(revenue) 
---------- --------- --------- -----------
0:         'Taipei'        35      8332.5 
1:         'Tainan'        31      8104.5 

second write: table store_summary already exists
-- read back --
DataTable (2 rows x 3 columns)
================================================================================
 stat: B(mean=33.00, range=[31.00, 35.00]) C(mean=8218.50, range=[8104.50, 8332.50]) 
--------------------------------------------------------------------------------
RowNames   A(store)  B(units)  C(revenue) 
---------- --------- --------- -----------
0:         'Taipei'        35      8332.5 
1:         'Tainan'        31      8104.5 
```

第二次 `ToSQL` 會直接失敗，因為表已經存在，錯誤訊息也講得很清楚：`table store_summary already exists`。排程不小心跑兩次，不會在昨晚的彙總後面默默疊一份重複的資料。真的想換個行為，就用 `IfExists` 明說：`SQLActionIfTableExistsReplace` 取代整張表，`SQLActionIfTableExistsAppend` 保留原表、把新資料接在後面。`RowNames: true` 會把列名稱存成 `row_name` 欄，`ColumnTypes` 可以自己指定 SQL 型別。

## Golang 有哪些 DataFrame 套件能讀 SQL 資料庫？

有幾個，差別在怎麼連線。[GPandas](https://github.com/apoplexi24/gpandas) 有 `Read_sql(query, config)`，連線資訊要用 `DbConfig` 另外填（文件範例是 SQL Server 和 PostgreSQL）。[dataframe-go](https://github.com/rocketlaunchr/dataframe-go) 用 `imports.LoadFromSQL` 讀 MySQL 和 PostgreSQL 的結果，README 也寫 API 還不穩定。Insyra 的 `ReadSQL` 直接收你服務裡現成的 gorm 連線，所以連線池、驅動、資料庫設定都沿用原本的。怎麼選，看讀進來之後要做什麼：Insyra 可以在同一張 `DataTable` 上繼續做分組、統計、圖表和機器學習。更完整的比較在〈[Insyra vs Gota vs dataframe-go：Go 的 Pandas 替代方案](/zh-tw/posts/insyra-vs-gota-vs-dataframe-go/)〉。

## Go 語言讀出來的 SQL 資料可以交給 Python pandas 嗎？

可以，而且不用在 Go 和 Python 之間二選一。Insyra 透過 `py` 和 `pd` 兩個子套件直接串 Python 和 pandas。`py.RunCodef` 會把 `DataTable` 以真正的 `pandas.DataFrame` 交給 Python，你傳給 `insyra.Return` 的東西會變回 `DataTable`：

```go
package main

import (
	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/py"
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}
	orders, err := insyra.ReadSQL(db, "", insyra.ReadSQLOptions{
		Query: "SELECT store, product, units, price FROM orders",
	})
	if err != nil {
		panic(err)
	}

	// $v1 arrives in Python as a pandas.DataFrame.
	var out *insyra.DataTable
	err = py.RunCodef(&out, `
df = $v1
df["revenue"] = df["units"] * df["price"]
pivot = df.pivot_table(index="store", columns="product", values="revenue", aggfunc="sum", fill_value=0).reset_index()
insyra.Return(pivot)
`, orders)
	if err != nil {
		panic(err)
	}
	out.Show()
}
```

```text
DataTable (2 rows x 4 columns)
================================================================================
 stat: B(mean=1350.00, range=[720.00, 1980.00]) C(mean=2243.50, range=[1602.50, 2884.50]) 
--------------------------------------------------------------------------------
RowNames   A(store)  B(cocoa)  C(coffee)  D(tea) 
---------- --------- --------- ---------- -------
0: 0       'Tainan'       720     2884.5    4500 
1: 1       'Taipei'      1980     1602.5    4750 
```

`py` 第一次執行時會用 `uv` 建好 Python 環境，pandas 已經裝好。想完全留在 Go 裡的話，`pd.FromDataTable` 會把 `DataTable` 轉成 gpandas 的 `DataFrame`，再用 `ToDataTable()` 轉回來：

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/pd"
	"github.com/glebarez/sqlite"
	"gorm.io/gorm"
)

func main() {
	db, err := gorm.Open(sqlite.Open("shop.db"), &gorm.Config{})
	if err != nil {
		panic(err)
	}
	orders, err := insyra.ReadSQL(db, "orders", insyra.ReadSQLOptions{
		Columns: []string{"store", "product", "units", "price"},
		Limit:   3,
	})
	if err != nil {
		panic(err)
	}

	// DataTable -> gpandas DataFrame, in pure Go.
	gdf, err := pd.FromDataTable(orders)
	if err != nil {
		panic(err)
	}
	fmt.Println(gdf.DataFrame.String())
}
```

```text
+--------+---------+-------+-------+
| store  | product | units | price |
+--------+---------+-------+-------+
| Taipei | tea     | 12    | 250   |
| Tainan | tea     | 8     | 250   |
| Taipei | coffee  | 5     | 320.5 |
+--------+---------+-------+-------+
[3 rows x 4 columns]
```

資料庫的讀取留在 Go，只有需要 pandas 功能的那一步借用 Python。pandas 熟的話，可以搭配〈[pandas 常用指令用 Go 怎麼寫？20 個 Golang 對照速查表，還能直接串 Python](/zh-tw/posts/pandas-for-golang-cheat-sheet/)〉，裡面有 `read_sql`、`to_sql`、`groupby` 的逐行對照。

## Golang 讀 SQL 還缺什麼功能？到 GitHub 開 issue

如果你的資料庫、欄位型別或查詢寫法跟預期不一樣，歡迎到 GitHub [開一個 issue](https://github.com/HazelnutParadise/insyra/issues)，說說你讀的那張表長什麼樣子。回報 bug、許願新功能、問「這個 SQL 操作在 Go 要怎麼寫」都可以。

[Insyra GitHub 儲存庫](https://github.com/HazelnutParadise/insyra) · [使用文件](https://hazelnutparadise.github.io/insyra/)（[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[py](https://hazelnutparadise.github.io/insyra/#/py)、[pd](https://hazelnutparadise.github.io/insyra/#/pd)） · [官網](https://insyra.hazelnut-paradise.com)

剛開始接觸的話，可以先看〈[用 Insyra 在 Go 裡做第一次資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)〉或〈[Go 可以做資料分析嗎？4 個 Golang 套件比較，還能直接串 Python](/zh-tw/posts/can-you-do-data-analysis-in-go/)〉。
