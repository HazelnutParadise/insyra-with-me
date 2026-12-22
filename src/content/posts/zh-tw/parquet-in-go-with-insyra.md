---
title: "Golang Parquet 教學：讀寫、CSV 轉 Parquet 的 7 個範例"
description: "用 Go 語言讀寫 Parquet：Insyra 的 parquet 套件把 CSV 轉成 Parquet、讀成 DataTable、只讀部分欄位、篩選和分批讀大檔，還能跟 pandas 互通。"
pubDate: 2026-12-23
category: guides
tags: ["parquet", "csv", "datatable", "pandas", "arrow", "golang"]
faq: [{"q":"Parquet 是什麼？跟 CSV 差在哪？","a":"Parquet 是 Apache 的開放欄式儲存格式：同一欄的資料存在一起，每一欄的型別寫在檔案裡，還可以壓縮。CSV 則是一列一列的純文字，沒有型別。同一份 53,940 筆的鑽石資料，CSV 是 2.8 MB，存成 Parquet 是 582 KB，用 Zstd 壓縮後只剩 436 KB。"},{"q":"Golang 怎麼把 CSV 轉成 Parquet？","a":"先用 insyra.ReadCSV_File 讀進 CSV，再把 DataTable 交給 parquet.Write。要壓縮就改用 parquet.WriteContext，傳入 parquet.WriteOptions{Compression: parquet.CompressionZstd}，Snappy、Gzip、Brotli 也都支援。"},{"q":"Go 語言怎麼讀取 Parquet 檔？","a":"呼叫 Insyra parquet 套件的 parquet.Read，傳入 context、檔案路徑和 parquet.ReadOptions，整個檔案就會變成一張 DataTable，每一欄都已經是對應的 Go 型別。"},{"q":"Golang 怎麼篩選大型 Parquet 檔？","a":"用 parquet.FilterWithCCL。它每次讀 1,000 列，只把符合 CCL 條件的資料列放進回傳的 DataTable，條件可以寫成 (['price'] > 15000) && (['cut'] == 'Ideal')，原本的檔案不會被改動。"},{"q":"Parquet 怎麼跟 pandas 互通？","a":"Go 寫、pandas 讀，或反過來都可以。Insyra parquet 套件寫出的檔案，pandas.read_parquet 可以直接讀；pandas 用 to_parquet 寫的檔案，parquet.Read 也讀得進來，category 欄位會變成字串。pandas 讀寫 Parquet 需要 pyarrow 這類引擎，從 Go 呼叫 py.PipInstall(\"pyarrow\") 就能裝好。"}]
draft: false
---

Go 語言讀寫 Parquet，用 [Insyra](https://github.com/HazelnutParadise/insyra)（Go 語言的資料分析套件）的 `parquet` 套件，一行就能把檔案讀成 `DataTable`，寫回去也是一行。這篇用 7 個範例，從 CSV 轉 Parquet、讀檔、看欄位型別，一路做到篩選大檔、分批讀取，最後跟 pandas 交換檔案。

這篇用的是 [seaborn 公開資料集](https://github.com/mwaskom/seaborn-data)裡的鑽石資料（diamonds），共 53,940 顆鑽石，每顆有克拉數、切工、顏色、淨度、尺寸和價格。

先裝好 Insyra。一行就把所有子套件裝好，這篇用到的 `insyra`（讀 CSV）、`parquet`（讀寫 Parquet）、`py`（呼叫 pandas）都包含在內：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## Parquet 是什麼？用 Go 語言看它跟 CSV 差在哪

Parquet 是 Apache 的開放欄式儲存格式：同一欄的資料存在一起，每一欄的型別寫在檔案裡，還可以壓縮。CSV 則是一列一列的純文字，沒有型別。同一份 53,940 筆的鑽石資料，CSV 是 2.8 MB，存成 Parquet 是 582 KB，用 Zstd 壓縮後只剩 436 KB。

| | CSV | Parquet |
|---|---|---|
| 存法 | 一列一列的純文字 | 一欄一欄存，二進位格式 |
| 欄位型別 | 沒有，讀進來再判斷 | 👑 寫在檔案裡 |
| 這篇的鑽石資料 | 2.8 MB | 👑 582 KB，Zstd 壓縮後 436 KB |
| 只讀其中幾欄 | 要從頭掃完整個檔案 | 👑 只讀需要的欄 |
| 用記事本直接打開 | 👑 可以 | 不行，要用程式或檢視器 |

所以 CSV 適合給人看、給 Excel 開，Parquet 適合程式之間傳大量資料。

## Golang 怎麼把 CSV 轉成 Parquet？

先用 `insyra.ReadCSV_File` 讀進 CSV，再把 `DataTable` 交給 `parquet.Write`。要壓縮就改用 `parquet.WriteContext`，傳入 `parquet.WriteOptions{Compression: parquet.CompressionZstd}`，Snappy、Gzip、Brotli 也都支援。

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

沒壓縮的 Parquet 已經只有 CSV 的五分之一左右，加上 Zstd 大約是六分之一。`WriteContext` 還會先寫到暫存檔，寫完才換掉目標檔案，寫到一半失敗的話，舊檔案不會被弄壞。

## Go 語言怎麼讀取 Parquet 檔？

呼叫 Insyra parquet 套件的 `parquet.Read`，傳入 context、檔案路徑和 `parquet.ReadOptions`，整個檔案就會變成一張 `DataTable`，每一欄都已經是對應的 Go 型別。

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

跑起來會印出 `53940 rows, 10 columns`、前三顆鑽石，還有平均價格 `mean price: 3932.80`。克拉數 `carat` 是 `float64`，切工 `cut` 是 `string`，價格 `price` 是 `int64`，不用像讀 CSV 那樣自己轉型。時間欄位會變成 `time.Time`；Parquet 的十進位數字會變成 [go-decimal](https://github.com/TimLai666/go-decimal)（Go 的精確十進位套件）的 `decimal.Decimal`，金額讀進來不會有小數誤差。

如果直接用 Insyra 底層的 arrow-go（Apache Arrow 的 Go 版本）來讀，同樣算一個平均價格要寫 47 行，還得先知道 `price` 存成 `Int64` 陣列、一段一段加總；用 `parquet.Read` 是 21 行，還順便印出前幾列。

## Go 語言怎麼看 Parquet 檔案的欄位和型別？

用 `parquet.Inspect`。它只讀檔案的 metadata（描述檔案內容的資訊），不讀任何資料值，就能告訴你總列數、row group 數量、是誰寫的，還有每一欄的實體型別和邏輯型別。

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

row group 是 Parquet 把資料橫切成的一段一段。`parquet.Write` 每段最多放 1,048,576 列，這份資料一段就裝得下。只想讀某幾段的話，把編號放進 `parquet.ReadOptions.RowGroups`。

## Go 語言怎麼只讀 Parquet 的其中幾欄？

把欄名放進 `parquet.ReadOptions.Columns`；只要一欄的話，`parquet.ReadColumn` 會直接回傳一個 `DataList`。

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

最後一行印出 `53940 prices, max 18823`。Parquet 每一欄分開存，所以沒列出來的另外八欄不會出現在你的表裡，這正是它比 CSV 好用的地方。檔案可能比預期大的時候，設定 `parquet.ReadColumnOptions.MaxValues`，`ReadColumn` 會先看 metadata 裡的列數，超過上限就直接回傳錯誤，一個值都不讀。

## Golang 怎麼篩選大型 Parquet 檔？不用整份讀進記憶體

用 `parquet.FilterWithCCL`。它每次讀 1,000 列，只把符合 CCL 條件的資料列放進回傳的 `DataTable`，條件可以寫成 `(['price'] > 15000) && (['cut'] == 'Ideal')`，原本的檔案不會被改動。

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

結果是 `531 ideal-cut diamonds over $15,000`：理想切工、價格超過 15,000 美元的鑽石有 531 顆。CCL 是 Insyra 的欄位公式語言，跟在 DataTable 上用的 `AddColUsingCCL` 是同一套，`['price']` 就是用欄名指定欄位。條件裡也能放平均這類統計：`['price'] > AVG(['price'])` 會先算出整個檔案的平均，再挑出高於平均的列。

怕條件太寬、一次撈出太多資料，可以加上 `parquet.FilterWithCCLOptions{MaxRows: 1_000_000}`，超過一百萬列就停下來回傳錯誤，不會把記憶體塞爆。

## Go 語言怎麼分批讀取 Parquet？

用 `parquet.Stream`，指定每批幾列。它會用 channel 一批一批送來 `DataTable`，另一個 channel 回報錯誤，所以批次收完後記得檢查錯誤。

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

迴圈每次拿到的是最多 10,000 列的一批，不是 53,940 列的整張表；設了 `Columns` 之後，每一批也只有 `price` 這一欄。要邊篩選邊分批處理，例如一批一批寫進資料庫，可以改用 `parquet.StreamFilterWithCCL`，直接在 `for range` 迴圈裡拿到篩選後的資料。

## Parquet 怎麼跟 pandas 互通？Go 和 Python 交換資料

Go 寫、pandas 讀，或反過來都可以。Insyra parquet 套件寫出的檔案，`pandas.read_parquet` 可以直接讀；pandas 用 `to_parquet` 寫的檔案，`parquet.Read` 也讀得進來，category 欄位會變成字串。pandas 讀寫 Parquet 需要 pyarrow 這類引擎，從 Go 呼叫 `py.PipInstall("pyarrow")` 就能裝好。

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

Python 先印出 Go 寫的檔案形狀 `(53940, 10)`，接著算出每種切工的平均價格、存成 Parquet，Go 再讀回來變成 `DataTable`。Python 這段是 Insyra 的 `py` 套件在同一個 Go 程式裡執行的，第一次呼叫會用 `uv` 建好 Python 環境，所以會比較久。想不經過檔案直接傳表格，`py.RunCodef` 可以把 `DataTable` 當成 pandas DataFrame 傳給 Python，[Golang 和 Python 資料分析比較](/zh-tw/posts/go-vs-python-for-data-analysis/)那篇有範例。

## Golang 要用哪個 Parquet 套件？

看你要拿資料做什麼。資料本來就是 Go struct，用 parquet-go/parquet-go；要接 Apache Arrow，用 arrow-go；讀進來就要分析，用 Insyra 的 `parquet`。

- **[parquet-go/parquet-go](https://github.com/parquet-go/parquet-go)**：用 struct 型別和 tag 定義欄位，`parquet.WriteFile`、`parquet.ReadFile` 把 struct slice 寫成檔案、再讀回來。
- **[arrow-go](https://github.com/apache/arrow-go)**：Apache Arrow（一種欄式記憶體格式）的 Go 版本，用它的 `pqarrow` 套件把 Parquet 讀成 Arrow 陣列，比較底層，要自己處理每一欄的型別。
- **Insyra 的 `parquet`**：建立在 arrow-go 上，讀進來就是 `DataTable`，接著可以排序、分組、做統計或畫圖。

## Golang Parquet 還缺什麼功能？到 GitHub 開 issue

如果你的 Parquet 檔讀出來不對，或需要 `parquet` 套件還沒有的功能，例如用欄名直接讀巢狀欄位，歡迎到 [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) 開 issue，附上一個小的範例檔和讀檔的程式碼最有幫助。回報 bug、提功能需求，或是問「這個用 Go 要怎麼寫？」都可以。

[Insyra GitHub](https://github.com/HazelnutParadise/insyra) · [文件](https://hazelnutparadise.github.io/insyra/)（[DataList](https://hazelnutparadise.github.io/insyra/#/DataList)、[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[parquet](https://hazelnutparadise.github.io/insyra/#/parquet)、[CCL](https://hazelnutparadise.github.io/insyra/#/CCL)、[py](https://hazelnutparadise.github.io/insyra/#/py)）· [官方網站](https://insyra.hazelnut-paradise.com)

還有其他檔案格式要處理？可以看 [Golang 讀寫 Excel](/zh-tw/posts/read-write-excel-in-go-with-insyra/) 和 [Golang SQL 查詢轉成 DataTable](/zh-tw/posts/sql-to-datatable-in-go/)。第一次接觸 Insyra，可以從[用 Insyra 做第一份 Go 資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)開始。
