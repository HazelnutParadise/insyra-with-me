---
title: "Golang SQL to DataFrame: Load SQL Queries into a DataTable"
description: "Golang SQL to DataFrame in one call: read a table or query into an Insyra DataTable with gorm, fix date types, stream big tables and write results back."
pubDate: 2026-12-05
category: guides
tags: ["sql", "gorm", "sqlite", "datatable", "golang", "dataframe", "data-analysis"]
faq: [{"q": "How do you load a SQL query into a DataFrame in Golang?", "a": "Call insyra.ReadSQL(db, \"\", insyra.ReadSQLOptions{Query: \"SELECT ...\", Params: []any{...}}) with a gorm connection. It runs the query with bound parameters and returns a DataTable, so you don't write a struct or a rows.Scan loop."}, {"q": "Why does a SQL date come back as a string in Golang?", "a": "SQLite stores dates as text, so ReadSQL returns the column as a string. Pass ParseDates: []string{\"ordered_at\"} in ReadSQLOptions and the column becomes time.Time."}, {"q": "How do you read a huge SQL table in Go without running out of memory?", "a": "Use insyra.ReadSQLStream with a ChunkSize. It sends the result on a channel as a series of DataTables, so you process one chunk at a time. Drain the channel or cancel the context when you stop early."}, {"q": "How do you write a DataTable back to a SQL table in Golang?", "a": "Call dt.ToSQL(db, \"table_name\"). If the table already exists it returns an error by default; set IfExists to SQLActionIfTableExistsReplace or SQLActionIfTableExistsAppend to replace the table or add rows to it."}]
draft: false
---

You wrote the query. It returns exactly the rows you need. Now you're about to write a struct with a field for every column, a `rows.Next()` loop, a `Scan` call that has to list every field in order, and a slice, all so you can add up one column.

There's a shorter way. This post shows how to go from Golang SQL to DataFrame in one call: read a table or any `SELECT` into a `DataTable` with [Insyra](https://github.com/HazelnutParadise/insyra), a data analysis library for Golang, then group it, fix its column types, stream it in chunks, write it back to a database, or hand it to pandas. If you've been looking for a Golang DataFrame library that talks to SQL without a hand-written mapping layer, this is the walkthrough.

One line installs every Insyra package, and a gorm driver connects it to your database. This post uses the pure-Go SQLite driver, so there's no cgo to set up:

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
go get github.com/glebarez/sqlite gorm.io/gorm
```

## How do you set up a SQLite database in Golang to follow along?

Open it with gorm and run a few statements. The examples below read from a small `orders` table in `shop.db`, two stores selling tea, coffee and cocoa over four days. This program creates it:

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

For PostgreSQL or MySQL, only the first lines change. Open the connection with that database's gorm driver, for example `gorm.Open(mysql.Open(dsn), &gorm.Config{})`, and every `ReadSQL` and `ToSQL` call stays the same.

## Do you still need structs and rows.Scan to read SQL in Go?

No. `insyra.ReadSQL` returns the rows as a `DataTable` and takes the column names and types from the query. First, the usual way with `database/sql`: define a struct, loop over the rows, scan every field, and total the units by hand:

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

Now the same question with `ReadSQL`. The query runs with a bound parameter, and `GroupBy` does the totals:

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

No struct, no `Scan`, and if you add a column to the query tomorrow, nothing else changes.

## How do you read a SQL table into a DataFrame in Golang?

Pass the gorm connection and the table name to `insyra.ReadSQL`. It reads the whole table into a `DataTable`:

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

The second call uses a few options. `IndexCol` turns the `id` column into row names (the same idea as `index_col` in pandas' `read_sql`), `Columns` picks the columns, and `OrderBy`, `Limit` and `Offset` shape the result. `OrderBy` and `WhereClause` take SQL text, so keep user input out of them. For anything with user input, use the parameterized query in the next section.

## How do you load a SQL query with parameters into a DataTable in Go?

Put the SQL in `ReadSQLOptions.Query` and the values in `Params`. Any `SELECT` works, joins and computed columns included, and the `?` placeholders are bound by the driver:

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

When `Query` is set, the table name is ignored, so pass an empty string. Need to cancel a slow query? `ReadSQLContext` takes a `context.Context` first, so a timeout stops the read.

## Why does a SQL date come back as a string in Go, and how do you fix the column types?

SQLite stores dates as text, so a date column arrives as a string. `ParseDates` turns it into `time.Time`, and `DType` forces a column to another Go type. Here is the same table read both ways, printed with `ShowTypes`:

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

`ordered_at` is now a `time.Time`, and `units` is a `float64` instead of an `int64`. Numeric columns come in as `int64` and `float64` by default. MySQL drivers often hand numbers back as bytes, and `ReadSQL` converts those by checking the column type. A `BLOB` column stays as bytes.

## How do you read a huge SQL table in Go without running out of memory?

Use `insyra.ReadSQLStream`. It runs the query once and sends the rows on a channel as a series of `DataTable`s, `ChunkSize` rows each (1000 by default):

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

The table has 8 rows and the chunk size is 3, so it arrives as chunks of 3, 3 and 2. Each chunk is a normal `DataTable`, so you can group it, aggregate it or write it somewhere before the next one arrives. Drain the channel until it closes, or cancel the context if you stop early. Otherwise the reader goroutine and its database connection stay open.

## How do you write a DataTable back to a SQL table in Golang?

Call `dt.ToSQL(db, "table_name")`. It creates the table, infers the column types from your data, and inserts the rows in batches. Here the order totals are grouped by store and saved as `store_summary`:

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

The second `ToSQL` call fails on purpose, because the table already exists, and the error says so: `table store_summary already exists`. A job that runs twice can't quietly pile duplicate rows onto last night's summary. When you do want a different behavior, say so with `IfExists`: `SQLActionIfTableExistsReplace` replaces the table, and `SQLActionIfTableExistsAppend` keeps it and adds the new rows. Use `RowNames: true` to save the row names as a `row_name` column, and `ColumnTypes` to pick the SQL types yourself.

## Which Golang DataFrame library can read from a SQL database?

A few can, and the difference is how they connect. [GPandas](https://github.com/apoplexi24/gpandas) has `Read_sql(query, config)`, which builds the connection from a `DbConfig` (its docs show SQL Server and PostgreSQL). [dataframe-go](https://github.com/rocketlaunchr/dataframe-go) loads MySQL and PostgreSQL results through `imports.LoadFromSQL`, and its README says the API isn't stable yet. Insyra's `ReadSQL` takes the gorm connection you already have in your service, so it reuses your pool, driver and database settings. Pick by what you need after the load: Insyra goes on to grouping, statistics, charts and machine learning on the same `DataTable`. The full comparison is in [Insyra vs Gota vs dataframe-go: a Pandas alternative for Go](/posts/insyra-vs-gota-vs-dataframe-go/).

## Can Go send SQL data to Python pandas?

Yes, and you don't have to choose between Go and Python. Insyra connects to Python and pandas directly through its `py` and `pd` packages. `py.RunCodef` passes a `DataTable` into Python as a real `pandas.DataFrame`, and whatever you hand to `insyra.Return` comes back as a `DataTable`:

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

The first run of `py` builds a Python environment with `uv`, with pandas already installed. For a pure-Go route, `pd.FromDataTable` turns a `DataTable` into a gpandas `DataFrame` and `ToDataTable()` brings it back:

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

So the database read stays in Go, and the one step that needs a pandas feature can borrow it. New to the pandas side? [Pandas for Golang cheat sheet: 20 pandas operations in Go](/posts/pandas-for-golang-cheat-sheet/) maps `read_sql`, `to_sql` and `groupby` line by line.

## Missing a SQL feature for data analysis in Golang? Open an issue

If your database, column type or query pattern doesn't work the way you expect, open an issue at [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) and describe the table you're reading. Bug reports, feature requests and "how do I do this SQL thing in Go?" questions are all welcome.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [py](https://hazelnutparadise.github.io/insyra/#/py), [pd](https://hazelnutparadise.github.io/insyra/#/pd)) · [Official site](https://insyra.hazelnut-paradise.com)

New here? Start with [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/) or [Can you do data analysis in Go?](/posts/can-you-do-data-analysis-in-go/).
