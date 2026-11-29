---
title: "台股 API 怎麼用 Go 接？富果、FinMind、上市櫃清單、央行利率一把抓"
description: "台股 API 用 Go 怎麼接？Insyra v0.3.6 可抓富果行情、FinMind 期貨三大法人、上市櫃與下市櫃清單、央行隔夜拆款與定存利率，結果直接是 DataTable。附程式碼，並列出升級前的 5 個破壞性變更。"
pubDate: 2026-11-29
category: releases
tags: ["release", "v0.3.6", "台股", "台股api", "富果api", "finmind", "golang", "go語言"]
faq: [{"q": "台股 API 可以用 Go 抓嗎？", "a": "可以。Insyra v0.3.6 的 datafetch 能接台股 API：富果個股與期貨選擇權（含 WebSocket）、FinMind 期貨三大法人、證交所與櫃買上市櫃清單、央行利率，抓回來就是 DataTable。"}, {"q": "Insyra 的富果 API 要付費嗎？", "a": "要看資料。Insyra 的 datafetch.Fugle 需要富果的 API 金鑰；富果免費方案有個股的日內和歷史行情，期貨選擇權、快照、技術指標、股務事件和籌碼資料要富果的付費方案，免費金鑰呼叫這些會得到 ErrFuglePlan。"}, {"q": "期貨三大法人歷史資料可以抓到多久以前？", "a": "用 Insyra v0.3.6 的 FinMindClient.InstitutionalFutures，台指期（TX）可以抓到 2018 年 6 月 5 日。期交所網站只提供最近三年，FinMind 的資料欄位和 Insyra 的 TAIFEX 用戶端一樣，兩段可以直接接起來。"}, {"q": "台灣的無風險利率要去哪裡抓？", "a": "央行公開資料有兩種常用的：金融業隔夜拆款利率（1991 年起的日資料）和五大銀行一年期定存平均利率（2001 年起的月資料）。Insyra v0.3.6 的 datafetch.TWCentralBank 用 OvernightRate 和 DepositRate 直接抓，不用申請金鑰。"}, {"q": "升級 Insyra v0.3.6 會不會讓舊程式出錯？", "a": "會。v0.3.6 有 5 個破壞性變更，都是把安靜算錯改成算對或報錯：CCL 讀過最後一列會失敗、打錯 CSV Encoding 會報錯、py 缺值改為 nil、PrecisionFloat32Rounded 模式的位元會變、stats.VarianceRatio 和 stats.Autocorrelation 改回傳具名切片型別。升級指令是 go get -u github.com/HazelnutParadise/insyra/allpkgs@v0.3.6，Go 仍需 1.26.9。"}]
draft: false
---

想用 Go 抓台股資料，以前常常要自己寫爬蟲、自己整理欄位。Insyra v0.3.6（2026 年 11 月 29 日釋出）的 `datafetch` 套件一次多了 4 種台灣市場資料：**富果 API**、**FinMind 期貨三大法人**、**上市櫃（含下市櫃）公司清單**和**央行利率**，抓回來直接是一張 `DataTable`（資料表），可以接著做統計、回測。

這篇整理這 4 種資料怎麼用 Go 抓，每段都附程式碼；後面再補上這版其他值得知道的更新，包括像 Excel 一樣的 CCL 公式，以及升級前要看的 5 個破壞性變更。

一行就把 Insyra 所有子套件裝好，這篇用到的 `datafetch`、`stats`、`quant` 都包含在內：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs@v0.3.6
```

## 台股 API 有哪些？Insyra v0.3.6 新增的 4 種台灣市場資料

| 資料來源 | 能抓什麼 | 要不要金鑰 |
| :--- | :--- | :--- |
| 富果 API（`datafetch.Fugle`） | 個股歷史與盤中 K 線、報價、成交明細；期貨選擇權；WebSocket 即時行情 | 要，部分資料要富果付費方案 |
| FinMind（`InstitutionalFutures`、`InstitutionalOptions`） | 單一期貨或選擇權商品的三大法人買賣與未平倉，台指期從 2018 年 6 月起 | 免費版不帶 token 也能用 |
| 證交所、櫃買中心（`TWStock.Listings`） | 所有上市、上櫃公司，包含已經下市櫃的、從上櫃轉上市的 | 不用 |
| 中央銀行（`datafetch.TWCentralBank`） | 金融業隔夜拆款利率、五大銀行一年期定存平均利率 | 不用 |

下面一個一個看。

## 富果 API 怎麼用 Go 串接？歷史 K 線、盤中報價與 WebSocket

富果 API 的金鑰到[富果開發者平台](https://developer.fugle.tw)申請，Insyra 的 `datafetch.Fugle` 把它包成 Go 的用戶端：`client.Stock` 是個股，`client.FutOpt` 是期貨選擇權。

```go
package main

import (
	"fmt"
	"os"
	"time"

	"github.com/HazelnutParadise/insyra/datafetch"
)

func main() {
	// 金鑰到富果開發者平台申請，放在環境變數裡
	client, err := datafetch.Fugle(datafetch.FugleConfig{APIKey: os.Getenv("FUGLE_API_KEY")})
	if err != nil {
		panic(err)
	}

	// 台積電 2025 年的還原日 K
	bars, err := client.Stock.HistoricalCandles("2330", datafetch.FugleHistoricalCandlesOptions{
		From:      time.Date(2025, 1, 1, 0, 0, 0, 0, time.UTC),
		To:        time.Date(2025, 12, 31, 0, 0, 0, 0, time.UTC),
		Timeframe: datafetch.FugleTimeframeDay,
		Adjusted:  true,
	})
	if err != nil {
		panic(err)
	}
	bars.ShowTail(3)

	// 盤中即時報價
	quote, err := client.Stock.IntradayQuote("2330")
	if err != nil {
		panic(err)
	}
	fmt.Println(quote)
}
```

幾個用富果 API 前要知道的事：

- **歷史 K 線超過一年會自動切段再接起來**，不用自己寫迴圈。
- **WebSocket 即時行情**用 `client.Stock.Stream()` 開，`Subscribe` 訂閱成交、K 線、五檔等頻道，`Collect` 可以把收到的訊息整理成一張表。斷線會自己重連、重新訂閱。
- **請求間隔預設 1.1 秒**，剛好在富果每個方案都有的每分鐘 60 次以內。
- **付費資料會回傳 `ErrFuglePlan`**：期貨選擇權、快照、技術指標、股務事件和籌碼資料要富果的付費方案，免費金鑰呼叫會拿到這個錯誤，用 `errors.Is` 就能判斷。

## FinMind API 怎麼抓期貨三大法人？可以回溯到 2018 年

期交所網站的三大法人資料只給最近三年。v0.3.6 的 `FinMindClient.InstitutionalFutures` 和 `InstitutionalOptions` 從 FinMind 抓單一商品的三大法人資料，台指期（`TX`）可以抓到 2018 年 6 月 5 日，而且欄位、名稱和排列順序都跟 Insyra 的期交所用戶端一樣，新舊兩段可以直接接起來。

```go
package main

import (
	"fmt"
	"time"

	"github.com/HazelnutParadise/insyra/datafetch"
)

func main() {
	// FinMind 免費版不帶 token 也能用
	fm, err := datafetch.FinMind(datafetch.FinMindConfig{})
	if err != nil {
		panic(err)
	}
	tx, err := fm.InstitutionalFutures("TX",
		time.Date(2018, 6, 5, 0, 0, 0, 0, time.UTC),
		time.Date(2018, 6, 5, 0, 0, 0, 0, time.UTC))
	if err != nil {
		panic(err)
	}
	fmt.Println(tx.ColRange("A", "D"))
}
```

v0.3.6 的輸出：

```text
DataTable (3 rows x 4 columns)
================================================================================
RowNames   A(Date)              B(Contract)  C(Trader)     D(TradeLong) 
---------- -------------------- ------------ ------------- -------------
0:         2018-06-05 00:00:00  '臺股期貨'   '自營商'             16010 
1:         2018-06-05 00:00:00  '臺股期貨'   '投信'                  53 
2:         2018-06-05 00:00:00  '臺股期貨'   '外資及陸資'         43660 
```

完整的表還有空方口數、淨額、未平倉口數，以及每一欄對應的金額（千元）。口數跟期交所一樣；金額因為 FinMind 只給四捨五入後的多空兩邊，淨額可能跟期交所差一千元。

`ColRange("A", "D")` 也是這版新增的：取 A 到 D 欄，**頭尾都包含**，跟 Excel 的 `A:D` 一樣。

## 上市櫃公司清單怎麼下載？包含下市櫃與上櫃轉上市

`TWStock.Listings` 回傳證交所和櫃買中心公布的所有掛牌紀錄，現在還在上市櫃的、已經下市櫃的都有。一家公司在一個市場掛牌一段就是一列，所以從上櫃轉上市的公司會有兩列，`MovedTo` 欄是 `"TWSE"`。做好幾年的回測時，可以用它查一家公司什麼時候上市、什麼時候下市，避免只拿到現在還活著的股票。

```go
package main

import (
	"fmt"
	"time"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/datafetch"
)

func main() {
	stocks, err := datafetch.TWStock(datafetch.TWStockConfig{Interval: 300 * time.Millisecond})
	if err != nil {
		panic(err)
	}

	// 上市、上櫃都要：現在掛牌的和已經下市櫃的都在裡面
	listings, err := stocks.Listings(datafetch.TWMarketAuto)
	if err != nil {
		panic(err)
	}
	fmt.Println("總筆數：", listings.NumRows())

	// 從上櫃轉上市的公司：MovedTo 欄是 "TWSE"
	moved := listings.FilterRowsWhere(func(row *insyra.DataList) bool {
		return row.Get(6) == "TWSE"
	})
	fmt.Println("上櫃轉上市：", moved.NumRows())
	moved.ColRange("A", "B").ShowHead(3)
}
```

v0.3.6 在 2026 年 11 月 29 日的輸出：

```text
總筆數： 2778
上櫃轉上市： 291
DataTable (291 rows x 2 columns) [showing rows 0 to 2]
================================================================================
 stat (selected range): A(mean=1465.33, range=[1256.00, 1582.00]) 
--------------------------------------------------------------------------------
RowNames   A(Code)  B(Name)                
---------- -------- -----------------------
0:         '1256'   '鮮活控股股份有限公司' 
1:         '1558'   '伸興工業股份有限公司' 
2:         '1582'   '信錦企業股份有限公司' 
```

櫃買中心的下市櫃資料要一年一年查，從 1994 年到現在大約七十次請求，所以範例設了 `Interval`。證交所的下市清單從 2001 年開始，更早下市的公司不在表裡；清單裡只有公司，沒有 ETF。想知道某一天市場上有哪些股票（包含 ETF），用 `DailyQuotesOn(date, market)`。

## 台灣無風險利率怎麼抓？隔夜拆款利率與一年期定存利率

用 `datafetch.TWCentralBank` 從央行公開資料抓，不用申請金鑰：金融業隔夜拆款利率和五大銀行一年期定存平均利率。算夏普比率、超額報酬時可以當無風險利率使用。

- **`OvernightRate`**：金融業隔夜拆款利率，1991 年 10 月起的日資料，欄位有加權平均、當天最高和最低。
- **`DepositRate`**：五大銀行一年期定存平均利率（牌告、固定），2001 年 1 月起的月資料。

```go
package main

import (
	"time"

	"github.com/HazelnutParadise/insyra/datafetch"
)

func main() {
	// 央行公開資料，不用申請金鑰
	cb, err := datafetch.TWCentralBank(datafetch.TWStockConfig{})
	if err != nil {
		panic(err)
	}

	// 金融業隔夜拆款利率（日資料）
	overnight, err := cb.OvernightRate(time.Date(2026, 9, 1, 0, 0, 0, 0, time.UTC), time.Time{})
	if err != nil {
		panic(err)
	}
	overnight.ShowTail(3)

	// 五大銀行一年期定存平均利率（月資料）
	deposit, err := cb.DepositRate(time.Date(2025, 1, 1, 0, 0, 0, 0, time.UTC), time.Date(2025, 6, 1, 0, 0, 0, 0, time.UTC))
	if err != nil {
		panic(err)
	}
	deposit.ShowTail(3)
}
```

v0.3.6 在 2026 年 11 月 29 日的輸出：

```text
DataTable (20 rows x 4 columns) [showing rows 17 to 19]
================================================================================
 stat (selected range): B(mean=0.81, range=[0.81, 0.81]) C(mean=0.83, range=[0.83, 0.83]) 
--------------------------------------------------------------------------------
RowNames   A(Date)              B(Rate)  C(High)  D(Low) 
---------- -------------------- -------- -------- -------
17:        2026-09-24 00:00:00    0.812     0.83   0.804 
18:        2026-09-29 00:00:00    0.814     0.83   0.805 
19:        2026-09-30 00:00:00    0.812    0.828   0.805 

DataTable (6 rows x 2 columns) [showing rows 3 to 5]
================================================================================
 stat (selected range): B(mean=1.70, range=[1.70, 1.70]) 
--------------------------------------------------------------------------------
RowNames   A(Month)             B(Rate) 
---------- -------------------- --------
3:         2025-04-01 00:00:00      1.7 
4:         2025-05-01 00:00:00      1.7 
5:         2025-06-01 00:00:00      1.7 
```

利率是年利率百分比，`1.7` 就是 1.7%。央行的隔夜拆款檔案大約一個月更新一次，所以最後一天通常是一到兩個月前。

## Go 語言也能寫 Excel 公式嗎？CCL 新增 COUNTIF、SUMIF、IFERROR

可以。CCL 是 Insyra 用來新增、修改欄位的公式語言，v0.3.6 補上很多 Excel 使用者最常用的函式：`COUNTIF`、`SUMIF`、`AVGIF`、`IFERROR`、`DATE`、`TODAY`、`NOW`、`ROUNDUP`、`ROUNDDOWN`、`ISBLANK` 這類 `IS…` 函式，`TEXT` 和 `FORMAT_DATE` 也看得懂 Excel 的格式碼。

最實用的是 `IFERROR`：分母是 0 的那幾列給一個預設值，整欄照樣算完。

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
)

func main() {
	// 範例資料：四間門市，新竹店這個月掛零
	dt := insyra.NewDataTable(
		insyra.NewDataList("台北", "台南", "新竹", "台中").SetName("門市"),
		insyra.NewDataList(36000, 22400, 0, 19600).SetName("營收"),
		insyra.NewDataList(120, 80, 0, 70).SetName("件數"),
		insyra.NewDataList("10%", "5%", "0%", "12%").SetName("折扣"),
	)

	dt.AddColUsingCCL("平均單價", "IFERROR(B / C, 0)") // 件數是 0 的那列給 0
	dt.AddColUsingCCL("折扣率", "VALUE(D)")           // '10%' 變成 0.1

	fmt.Println(dt)
}
```

v0.3.6 的輸出：

```text
DataTable (4 rows x 6 columns)
================================================================================
 stat: B(mean=19500.00, range=[0.00, 36000.00]) C(mean=67.50, range=[0.00, 120.00]) 
--------------------------------------------------------------------------------
RowNames   A(門市)  B(營收)  C(件數)  D(折扣)  E(平均單價)  F(折扣率) 
---------- -------- -------- -------- -------- ------------ ----------
0:         '台北'     36000      120  '10%'            300        0.1 
1:         '台南'     22400       80  '5%'             280       0.05 
2:         '新竹'         0        0  '0%'               0          0 
3:         '台中'     19600       70  '12%'            280       0.12 
```

同樣的資料在 v0.3.5 用 `B / C`，算到新竹那列就因為除以 0 停下來，整欄都不會加進去；`VALUE('10%')` 是空的，`ROUND(1.005, 2)` 是 1。到了 v0.3.6，`VALUE('10%')` 是 0.1，`ROUND(1.005, 2)` 是 1.01，跟 Excel 一樣。

`COUNTIF` 的條件直接寫運算式、不用加引號，例如 `COUNTIF(A > 0)`、`SUMIF(A > 0, B)`，裡面也可以用 `&&`、`||`。範例最後的 `fmt.Println(dt)` 也是這版才有的：`DataList` 和 `DataTable` 現在可以直接用 `fmt.Println` 印出整張表。

## Insyra v0.3.6 還更新了什麼？

### Go 怎麼算 Cronbach's α 信度？

`stats.CronbachAlpha` 做信度分析：原始和標準化的 α、題目間平均相關，以及每一題的平均數、標準差、修正後題目總分相關（SPSS 的 Corrected Item-Total Correlation）和刪除該題後的 α。反向題用 `ReverseScored` 指定，結果還附 Feldt 信賴區間和 Guttman λ6，在沒有缺值的資料上跟 R 的 `psych::alpha` 一致。

### 投資組合再平衡怎麼把交易成本算進去？

`quant.OptimizePortfolio` 可以從目前的持股權重（`CurrentWeights`）出發規劃再平衡，`TransactionCostRate` 把換股成本算進目標，`MaxTurnover` 限制換手，還能設多空曝險上限和產業中立。釋出說明提到結果跟 cvxpy 的差距約 1e-11。`quant.BacktestSignal` 現在可以放空（部位 -1 到 1），`quant.MomentumPortfolios` 則是 Jegadeesh 和 Titman 的動能策略投組。

### Go 怎麼做 Ljung-Box 檢定和自我相關分析？

`stats.Autocorrelation` 跟 R 的 `acf` 一致，每個落後期都附 Ljung-Box 統計量（等於 R 的 `Box.test`），也有適合日報酬這種波動會變的序列的穩健版本。另外新增 `RunsTest`、`WrightVarianceRatio` 和 `DiscreteTimeHazard`。

### Insyra 的 GPU tanh 快了多少？

GPU 上的 `tanh` 改寫之後，釋出說明在 Apple M3 上量到約快 90 倍（1,680 萬個值從 2.85 秒變成 31 毫秒），結果仍然跟 CPU 逐位元相同。`nn` 的 softmax 和交叉熵也依照 Barron、Gnanapragasam 和 Tschannen 的論文 [A Fix for Softmax and Cross-Entropy](https://arxiv.org/abs/2610.31642) 修正，正確答案的 logit 領先超過約 16.6 時不會再丟掉梯度。

### Go 怎麼讀 Parquet 和 Arrow（Feather）檔？這版也有容器映像

`parquet` 套件的 `StreamFilterWithCCL` 可以一批一批取出篩選後的資料，`ExplainFilterWithCCL` 在讀檔前先說明篩選會怎麼跑；新的唯讀 `arrowipc` 套件可以讀 Arrow IPC 和 Feather V2 檔。每個版本也會發布容器映像檔，這版是 `ghcr.io/hazelnutparadise/insyra:0.3.6`，支援 `linux/amd64` 和 `linux/arm64`。

## 升級 Insyra v0.3.6 要注意什麼？5 個破壞性變更

這 5 個變更都是把原本「安靜算錯」的結果，改成算對或直接報錯：

1. **CCL 讀到資料表最後一列之後會報錯。** `@.5000`，或在最後一列用 `@.(# + 1)`，以前會讀到一整列 nil、安靜算出錯的答案，現在會跟 `A.5000` 一樣失敗。
2. **CSV 的 `Encoding` 名稱打錯會報錯。** 以前把 `"big5"` 打成 `"big6"`，Big5 檔案會變成亂碼而且不報錯；現在錯誤訊息會列出支援的名稱。Windows 的 `cp950`、`cp936` 也能用了，分別等於 Big5 和 GBK。
3. **`py` 回傳的缺值變成 `nil`。** polars DataFrame 的缺值或 pandas 的 `pd.NA`，以前會變成 `NaN` 或讓 `insyra.Return` 出錯；原本用 `ClearNaNs` 清這些值的地方，改用 `ClearNils`。
4. **`PrecisionFloat32Rounded` 模式的交叉熵和 `tanh` 梯度位元不同**，用這個模式記錄的訓練無法重現。預設精度不受影響。
5. **`stats.VarianceRatio` 和 `stats.Autocorrelation` 改回傳具名的切片型別**（`VarianceRatioResults`、`AutocorrelationResults`），多了 `Show()`。用 `range` 跑結果的程式不用改，只有宣告成舊函式型別的變數要換。

## Insyra 0.4 會移除哪些函式？現在該換成什麼

舊名稱在 0.3.x 都還能用，第一次執行時會印一次警告。現在先換成新名稱，升到 0.4 不用再改。

| 0.4 移除 | 改用 |
| :--- | :--- |
| CCL `TOBOOL`、`TONUM`、`TOSTR`、`SUBSTR` | `BOOL`、`VALUE`、`TEXT`、`MID` |
| CCL `REGEX_MATCH` | `REGEXTEST` |
| CCL `DATEPART`、`DAYOFMONTH` | `DAY`、`HOUR`、`MINUTE`、`SECOND` |
| CCL 用 `DAY`、`HOUR`、`MINUTE`、`SECOND` 換算時間長度 | `DUR(x, 'day')` 等單位 |
| `ReadExcelSheet`、`ReadExcel` | `excel.Read`、`excel.ReadFrom` |
| `DataTable.ToExcel`、`DataTable.WriteExcel`、`ExcelWriteOptions`、`ErrSheetExists` | `excel.Write`、`excel.WriteTo`、`excel.WriteOptions` |
| `csvxl.SheetNames` | `excel.SheetNames` |
| `DataTable.StandardScale`、`MinMaxScale`、`OneHotEncode` 等標準化與編碼 | `preprocess` 套件裡的同名函式 |

另外，`MOD` 和 `%`、`WEEKDAY`、`TRIM`、`COUNT` 名稱不變，但 0.4 會改成跟 Excel 一樣的答案，現在只在答案會變的地方警告：`MOD(-7, 3)` 會從 -1 變成 2，`WEEKDAY` 星期日算 1，`TRIM` 會把字中間連續的空白縮成一個，`COUNT` 只算數字和日期。要算所有非 nil 的格子，改用新的 `COUNTA`。

## 怎麼升級到 Insyra v0.3.6？

一行就把 Insyra 所有子套件升到 v0.3.6，這篇用到的 `datafetch`、`stats`、`quant` 都包含在內：

```bash
go get -u github.com/HazelnutParadise/insyra/allpkgs@v0.3.6
```

v0.3.6 需要的 Go 版本跟 v0.3.5 一樣是 1.26.9。如果只是要用 `insyra` 命令列工具，也可以直接 `docker pull ghcr.io/hazelnutparadise/insyra:0.3.6`，GPU 參數見[容器說明文件](https://github.com/HazelnutParadise/insyra/blob/main/Docs/container.md)。

上一版見〈[Insyra v0.3.5「Huashan」：有什麼新東西](/zh-tw/posts/insyra-v0-3-5-huashan/)〉。

剛開始用 Insyra 的話，可以先看〈[用 Insyra 在 Go 裡做第一次資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)〉；pandas 用得比較熟，可以搭配〈[pandas 常用指令用 Go 怎麼寫？20 個 Golang 對照速查表，還能直接串 Python](/zh-tw/posts/pandas-for-golang-cheat-sheet/)〉。

## 想要的台股資料還沒有？到 GitHub 開 issue

如果你需要的台灣市場資料 `datafetch` 還沒有，或是想用的 Excel 函式 CCL 還不支援，歡迎到 GitHub [開一個 issue](https://github.com/HazelnutParadise/insyra/issues)。升級遇到問題、回報 bug、許願新功能都可以。

[Insyra GitHub 儲存庫](https://github.com/HazelnutParadise/insyra) · [使用文件](https://hazelnutparadise.github.io/insyra/)（[DataList](https://hazelnutparadise.github.io/insyra/#/DataList)、[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[CCL](https://hazelnutparadise.github.io/insyra/#/CCL)、[datafetch](https://hazelnutparadise.github.io/insyra/#/datafetch)、[stats](https://hazelnutparadise.github.io/insyra/#/stats)、[quant](https://hazelnutparadise.github.io/insyra/#/quant)） · [完整釋出說明](https://github.com/HazelnutParadise/insyra/releases/tag/v0.3.6) · [官網](https://insyra.hazelnut-paradise.com)
