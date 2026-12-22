---
title: "Golang Parquet: Read and Write Parquet Files with Insyra"
description: "Golang Parquet with Insyra: convert CSV to Parquet, read files into a DataTable, filter and stream big files, and swap Parquet files with pandas."
pubDate: 2026-12-23
category: guides
tags: ["parquet", "csv", "datatable", "pandas", "arrow", "golang"]
faq: [{"q":"What's the best Golang Parquet library?","a":"Pick by what you want back. parquet-go/parquet-go maps Go structs to rows, Apache Arrow's arrow-go reads Parquet into Arrow tables, and Insyra's parquet package, built on arrow-go, reads a file straight into a DataTable you can analyze."},{"q":"How do you read a Parquet file in Golang?","a":"Call parquet.Read from Insyra's parquet package with a context, the file path and parquet.ReadOptions. It returns the whole file as a DataTable, with each column already in its Go type."},{"q":"How do you convert CSV to Parquet in Go?","a":"Read the CSV with insyra.ReadCSV_File, then pass the DataTable to parquet.Write. For a compressed file, call parquet.WriteContext with parquet.WriteOptions{Compression: parquet.CompressionZstd}. Snappy, Gzip and Brotli work the same way."},{"q":"How do you filter a Parquet file in Go without loading it into memory?","a":"Call parquet.FilterWithCCL with a CCL expression such as (['price'] > 15000) && (['cut'] == 'Ideal'). It reads the file 1,000 rows at a time and returns only the matching rows as a DataTable. The file itself isn't changed."},{"q":"Can pandas read a Parquet file written in Go?","a":"Yes. A file written with Insyra's parquet package opens with pandas.read_parquet, and a file pandas writes with to_parquet opens with parquet.Read, category columns included, which come back as strings. pandas needs a Parquet engine such as pyarrow, and py.PipInstall(\"pyarrow\") installs it from Go."}]
draft: false
---

Parquet is the file format data tools pass around: values stored column by column, each column's type written into the file, compression built in. [Insyra](https://github.com/HazelnutParadise/insyra), a data analysis library for Golang, reads a Parquet file into a `DataTable` in one call with its `parquet` package, and writes one back the same way.

In this post a 2.8 MB CSV becomes a 436 KB Parquet file. Then we read it back, look at its schema, filter it without loading it, stream it in batches and hand it to pandas. The data is the diamonds dataset from [seaborn's sample data](https://github.com/mwaskom/seaborn-data): 53,940 diamonds with their carat, cut, color, clarity, size and price.

One line installs every Insyra package, including `insyra` for reading the CSV, `parquet` for the Parquet files and `py` for the pandas part at the end:

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## What's the best Golang Parquet library?

Pick by what you want back. parquet-go/parquet-go maps Go structs to rows, Apache Arrow's arrow-go reads Parquet into Arrow tables, and Insyra's `parquet` package, built on arrow-go, reads a file straight into a `DataTable` you can analyze.

- **[parquet-go/parquet-go](https://github.com/parquet-go/parquet-go)** fits when your rows already are Go structs: you describe the schema with a struct type and its tags, and `parquet.WriteFile` and `parquet.ReadFile` turn slices of that struct into a file and back.
- **[arrow-go](https://github.com/apache/arrow-go)**, the Go version of Apache Arrow (a columnar in-memory format), reads Parquet into Arrow arrays through its `pqarrow` package. It's the low-level route, and the next sections show what that costs in code.
- **Insyra's `parquet`** fits when the file is the start of an analysis: columns land in a `DataTable` with their Go types, ready for sorting, grouping, statistics or a chart.

## How do you convert CSV to Parquet in Golang?

Read the CSV with `insyra.ReadCSV_File`, then pass the `DataTable` to `parquet.Write`. For a compressed file, call `parquet.WriteContext` with `parquet.WriteOptions{Compression: parquet.CompressionZstd}`. Snappy, Gzip and Brotli work the same way.

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/parquet"
)

func main() {
	diamonds, err := insyra.ReadCSV_File("diamonds.csv", false, true)
	if err != nil {
		log.Fatal(err)
	}

	// parquet.Write: uncompressed, the default
	if err := parquet.Write(diamonds, "data/diamonds.parquet"); err != nil {
		log.Fatal(err)
	}
	// parquet.WriteContext: same table, Zstandard compression
	err = parquet.WriteContext(context.Background(), diamonds, "data/diamonds-zstd.parquet",
		parquet.WriteOptions{Compression: parquet.CompressionZstd})
	if err != nil {
		log.Fatal(err)
	}

	for _, name := range []string{"diamonds.csv", "data/diamonds.parquet", "data/diamonds-zstd.parquet"} {
		info, err := os.Stat(name)
		if err != nil {
			log.Fatal(err)
		}
		fmt.Printf("%-26s %9d bytes\n", name, info.Size())
	}
}
```

```text
diamonds.csv                 2772143 bytes
data/diamonds.parquet         581822 bytes
data/diamonds-zstd.parquet    436098 bytes
```

The CSV is 2.8 MB. The same 53,940 rows as Parquet take 582 KB without compression and 436 KB with Zstandard, about a sixth of the CSV. `WriteContext` also writes to a temporary file first and swaps it in only once it's complete, so a failed write leaves the old file alone.

## How do you read a Parquet file in Golang?

Call `parquet.Read` from Insyra's `parquet` package with a context, the file path and `parquet.ReadOptions`. It returns the whole file as a `DataTable`, with each column already in its Go type.

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/parquet"
)

func main() {
	diamonds, err := parquet.Read(context.Background(), "data/diamonds-zstd.parquet", parquet.ReadOptions{})
	if err != nil {
		log.Fatal(err)
	}

	rows, cols := diamonds.Size()
	fmt.Println(rows, "rows,", cols, "columns")
	diamonds.ShowHead(3)
	fmt.Printf("mean price: %.2f\n", diamonds.GetColByName("price").Mean())
}
```

It prints `53940 rows, 10 columns`, the first three diamonds, and `mean price: 3932.80`. `carat` arrives as `float64`, `cut` as `string` and `price` as `int64`. Timestamps become `time.Time`, and Parquet decimals become exact `decimal.Decimal` values from [go-decimal](https://github.com/TimLai666/go-decimal), an exact decimal library for Go, so nothing gets rounded on the way in.

Here's the same mean price with arrow-go and nothing else:

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/apache/arrow-go/v18/arrow/array"
	"github.com/apache/arrow-go/v18/arrow/memory"
	"github.com/apache/arrow-go/v18/parquet/file"
	"github.com/apache/arrow-go/v18/parquet/pqarrow"
)

func main() {
	f, err := os.Open("data/diamonds-zstd.parquet")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()

	pf, err := file.NewParquetReader(f)
	if err != nil {
		log.Fatal(err)
	}
	defer pf.Close()

	reader, err := pqarrow.NewFileReader(pf, pqarrow.ArrowReadProperties{}, memory.DefaultAllocator)
	if err != nil {
		log.Fatal(err)
	}
	table, err := reader.ReadTable(context.Background())
	if err != nil {
		log.Fatal(err)
	}
	defer table.Release()

	idx := table.Schema().FieldIndices("price")[0]
	sum := 0.0
	for _, chunk := range table.Column(idx).Data().Chunks() {
		prices := chunk.(*array.Int64)
		for i := 0; i < prices.Len(); i++ {
			sum += float64(prices.Value(i))
		}
	}
	fmt.Printf("%d rows, mean price: %.2f\n", table.NumRows(), sum/float64(table.NumRows()))
}
```

That's 47 lines for one number, and you have to know that `price` is stored as an `Int64` array, chunk by chunk, before you can add it up. The `parquet.Read` version is 21 lines and prints the first rows too.

## How do you see a Parquet file's schema in Go?

Call `parquet.Inspect`. It reads only the file's metadata, never the values, and returns the row count, the row groups, the writer and every column's physical and logical type.

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/parquet"
)

func main() {
	info, err := parquet.Inspect("data/diamonds-zstd.parquet")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println("rows:", info.NumRows, "row groups:", info.NumRowGroups)
	fmt.Println("created by:", info.CreatedBy)
	for _, col := range info.Columns {
		fmt.Printf("%-8s %-10s %s\n", col.Name, col.PhysicalType, col.LogicalType)
	}
}
```

```text
rows: 53940 row groups: 1
created by: go-insyra v0.3.6
carat    DOUBLE     None
cut      BYTE_ARRAY String
color    BYTE_ARRAY String
clarity  BYTE_ARRAY String
depth    DOUBLE     None
table    DOUBLE     None
price    INT64      Int(bitWidth=64, isSigned=true)
x        DOUBLE     None
y        DOUBLE     None
z        DOUBLE     None
```

A row group is a horizontal slice of the file. This one fits in a single group, because `parquet.Write` puts up to 1,048,576 rows in each. `parquet.ReadOptions.RowGroups` reads just the groups you list.

## How do you read only some columns of a Parquet file in Go?

List them in `parquet.ReadOptions.Columns`, or call `parquet.ReadColumn` to get one column as a `DataList`.

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/parquet"
)

func main() {
	ctx := context.Background()

	// parquet.Read with ReadOptions.Columns: only two columns
	sizes, err := parquet.Read(ctx, "data/diamonds-zstd.parquet", parquet.ReadOptions{
		Columns: []string{"carat", "price"},
	})
	if err != nil {
		log.Fatal(err)
	}
	sizes.ShowHead(3)

	// parquet.ReadColumn: one column as a DataList
	price, err := parquet.ReadColumn(ctx, "data/diamonds-zstd.parquet", "price", parquet.ReadColumnOptions{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%d prices, max %.0f\n", price.Len(), price.Max())
}
```

`ReadColumn` prints `53940 prices, max 18823`. Parquet stores each column on its own, so the other eight columns don't end up in your table. Set `parquet.ReadColumnOptions.MaxValues` and `ReadColumn` checks the row count in the metadata first, then refuses a column longer than that before reading a single value.

## How do you filter a Parquet file in Golang without loading it all?

Call `parquet.FilterWithCCL` with a CCL expression such as `(['price'] > 15000) && (['cut'] == 'Ideal')`. It reads the file 1,000 rows at a time and returns only the matching rows as a `DataTable`. The file itself isn't changed.

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/parquet"
)

func main() {
	pricey, err := parquet.FilterWithCCL(context.Background(), "data/diamonds-zstd.parquet",
		"(['price'] > 15000) && (['cut'] == 'Ideal')")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println(pricey.NumRows(), "ideal-cut diamonds over $15,000")
	pricey.ShowHead(3)
}
```

It prints `531 ideal-cut diamonds over $15,000` and the first three of them. CCL is Insyra's column formula language, the same one `AddColUsingCCL` uses on a loaded table, and `['price']` points at a column by its name. Expressions with aggregates still work on a file this way: `['price'] > AVG(['price'])` computes the average over the whole file before it keeps any rows.

For a filter that might match far more than you planned for, `parquet.FilterWithCCLOptions{MaxRows: 1_000_000}` stops with an error past that many rows instead of filling your memory.

## How do you stream a large Parquet file in Go?

Call `parquet.Stream` with a batch size. It sends the file to you as a channel of `DataTable` batches, and a second channel reports any error, so check that one once the batches stop.

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra/parquet"
)

func main() {
	batches, errs := parquet.Stream(context.Background(), "data/diamonds-zstd.parquet",
		parquet.ReadOptions{Columns: []string{"price"}}, 10000)

	n, rows, total := 0, 0, 0.0
	for batch := range batches {
		n++
		rows += batch.NumRows()
		total += batch.GetColByName("price").Sum()
	}
	if err := <-errs; err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%d batches, %d rows, total price $%.0f\n", n, rows, total)
}
```

```text
6 batches, 53940 rows, total price $212135217
```

Your loop gets one batch of up to 10,000 rows at a time instead of one table with all 53,940, and with `Columns` set each batch holds only `price`. When you want the rows a filter keeps, batch by batch, `parquet.StreamFilterWithCCL` gives them to you in a `for range` loop.

## Can pandas read a Parquet file written in Go?

Yes. A file written with Insyra's `parquet` package opens with `pandas.read_parquet`, and a file pandas writes with `to_parquet` opens with `parquet.Read`, category columns included, which come back as strings. pandas needs a Parquet engine such as pyarrow, and `py.PipInstall("pyarrow")` installs it from Go.

```go
package main

import (
	"context"
	"log"

	"github.com/HazelnutParadise/insyra/parquet"
	"github.com/HazelnutParadise/insyra/py"
)

func main() {
	// pandas needs pyarrow to read and write Parquet
	if err := py.PipInstall("pyarrow"); err != nil {
		log.Fatal(err)
	}

	// pandas reads the file Go wrote, then writes one of its own
	err := py.RunCode(nil, `
import pandas as pd

df = pd.read_parquet("data/diamonds-zstd.parquet")
print(df.shape)
df["cut"] = df["cut"].astype("category")
df.groupby("cut", observed=True)["price"].mean().round(2).reset_index().to_parquet("data/from-pandas.parquet")
`)
	if err != nil {
		log.Fatal(err)
	}

	byCut, err := parquet.Read(context.Background(), "data/from-pandas.parquet", parquet.ReadOptions{})
	if err != nil {
		log.Fatal(err)
	}
	byCut.Show()
}
```

```text
(53940, 10)
DataTable (5 rows x 2 columns)
================================================================================
 stat: B(mean=4062.24, range=[3457.54, 4584.26]) 
--------------------------------------------------------------------------------
RowNames   A(cut)       B(price) 
---------- ------------ ---------
0:         'Fair'        4358.76 
1:         'Good'        3928.86 
2:         'Ideal'       3457.54 
3:         'Premium'     4584.26 
4:         'Very Good'   3981.76
```

Python prints the shape of the file Go wrote, `(53940, 10)`, then writes the mean price per cut, and Go reads that back as a `DataTable`. Insyra's `py` package runs the Python part from the same Go program, in an environment it sets up with `uv` on the first call, so the first run takes a while. If you'd rather pass a table without a file, `py.RunCodef` sends a `DataTable` to Python as a pandas DataFrame, as covered in [Golang vs Python for data analysis](/posts/go-vs-python-for-data-analysis/).

## Need more from Parquet in Golang? Open an issue

If a Parquet file of yours reads wrong, or needs something the `parquet` package doesn't do yet, such as picking a nested column by name, open an issue at [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues). A small sample file and the code that reads it help a lot. Bug reports, feature requests and "how do I do this in Go?" questions are all welcome.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataList](https://hazelnutparadise.github.io/insyra/#/DataList), [DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [parquet](https://hazelnutparadise.github.io/insyra/#/parquet), [CCL](https://hazelnutparadise.github.io/insyra/#/CCL), [py](https://hazelnutparadise.github.io/insyra/#/py)) · [Official site](https://insyra.hazelnut-paradise.com)

Working with other files? See [reading and writing Excel in Golang](/posts/read-write-excel-in-go-with-insyra/) and [loading a SQL query into a DataTable](/posts/sql-to-datatable-in-go/). New here? Start with [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/).
