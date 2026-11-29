---
title: "Insyra v0.3.6 \"Huashan\": Excel-style formulas and Taiwan market data"
description: "Insyra v0.3.6 adds Excel-style CCL formulas (IFERROR, COUNTIF), Fugle and Taiwan market data, and 5 breaking changes. Upgrade notes included."
pubDate: 2026-11-29
category: releases
tags: ["release", "v0.3.6", "ccl", "excel", "datafetch", "taiwan-stock", "quant", "stats"]
faq: [{"q": "What's new in Insyra v0.3.6?", "a": "Insyra v0.3.6 brings CCL closer to Excel (COUNTIF, SUMIF, IFERROR, DATE, TODAY, NOW), four Taiwan data sources in datafetch (Fugle, FinMind institutional futures, TWSE/TPEx listings, central bank rates), CronbachAlpha, portfolio rebalancing, a GPU tanh about 90x faster, and a container image per release."}, {"q": "Does Insyra v0.3.6 have breaking changes?", "a": "Yes. Five breaking changes, each turning a wrong or silent result into a right one or an error: a CCL row past the table end, an unknown CSV Encoding name, py missing values now nil, different PrecisionFloat32Rounded bits, and named slice return types from stats.VarianceRatio and stats.Autocorrelation."}, {"q": "How do you avoid a division-by-zero error in an Insyra CCL formula?", "a": "Wrap the expression in IFERROR, added in Insyra v0.3.6: IFERROR(B / C, 0) gives 0 on the rows where C is 0 instead of failing the whole column. A misspelt function or a missing column still fails."}, {"q": "How do you upgrade to Insyra v0.3.6?", "a": "Run go get -u github.com/HazelnutParadise/insyra/allpkgs@v0.3.6. That one line installs every Insyra package, including datafetch, stats and quant. Insyra v0.3.6 still requires Go 1.26.9, the same as v0.3.5."}]
draft: false
---

Insyra v0.3.6, the next release on the "Huashan" 0.3.x line, came out on November 29, 2026. The short version: CCL formulas now read like Excel, `datafetch` gets a lot more Taiwan market data, and five breaking changes turn quiet wrong answers into right ones or errors.

## What's new in Insyra v0.3.6

- **CCL reads more like Excel.** `COUNTIF`, `SUMIF`, `AVGIF`, `IFERROR`, `DATE`, `TODAY`, `NOW`, `DUR`, `INT`, `ROUNDUP`, `ROUNDDOWN`, the `IS…` family, `CEIL` and `FLOOR` with a multiple, and `TEXT` and `FORMAT_DATE` that take Excel format codes as well as Go's. `VALUE('10%')` is 0.1, and `ROUND(1.005, 2)` is 1.01, as in Excel.
- **Taiwan market data in `datafetch`.** Fugle's stock, futures and options API with a live WebSocket stream, FinMind institutional futures and options data back to 2018, every TWSE and TPEx listing (current and ended), and two risk-free rates from Taiwan's central bank.
- **New statistics in `stats`.** `CronbachAlpha` with item statistics, Feldt's confidence interval and Guttman's lambda 6, matching R's `psych::alpha`; `Autocorrelation` with Ljung-Box, `RunsTest`, `WrightVarianceRatio` and `DiscreteTimeHazard`.
- **Portfolio rebalancing in `quant`.** `OptimizePortfolio` plans a rebalance from `CurrentWeights` with a `TransactionCostRate`, turnover and exposure limits; `BacktestSignal` takes short positions; `MomentumPortfolios` builds Jegadeesh and Titman's momentum portfolios.
- **GPU `tanh` about 90 times faster, still bit for bit.** The release notes measure 16.8 million values on an Apple M3 at 31 ms, down from 2.85 s.
- **Parquet and Arrow.** In the `parquet` package, `StreamFilterWithCCL` gives kept rows batch by batch and `ExplainFilterWithCCL` says how a filter will run before it reads, and the new read-only `arrowipc` package streams Arrow IPC and Feather V2 files.
- **Core niceties.** `DataTable.ColRange("B", "D")` takes columns with both ends included, like Excel's `B:D`, and `fmt.Println(dt)` prints the table itself.
- **A container image with every release**, `ghcr.io/hazelnutparadise/insyra:0.3.6`, for `linux/amd64` and `linux/arm64`, with the Vulkan drivers `accel` needs to reach a host GPU.

## Excel-style formulas in Go: IFERROR, VALUE and ROUND in CCL

CCL is Insyra's formula language for adding and editing columns. In v0.3.6 it picks up the Excel functions people reach for first. Here is a small sample table of four stores, one of which sold nothing this month:

```go
package main

import (
	"fmt"

	"github.com/HazelnutParadise/insyra"
)

func main() {
	// Sample data: four stores, one of them sold nothing this month.
	dt := insyra.NewDataTable(
		insyra.NewDataList("Taipei", "Tainan", "Hsinchu", "Taichung").SetName("store"),
		insyra.NewDataList(36000, 22400, 0, 19600).SetName("revenue"),
		insyra.NewDataList(120, 80, 0, 70).SetName("units"),
		insyra.NewDataList("10%", "5%", "0%", "12%").SetName("discount"),
	)

	dt.AddColUsingCCL("avg_price", "IFERROR(B / C, 0)") // 0 where units is 0
	dt.AddColUsingCCL("rate", "VALUE(D)")               // '10%' -> 0.1

	fmt.Println(dt)
}
```

Output with v0.3.6:

```text
DataTable (4 rows x 6 columns)
================================================================================
 stat: B(mean=19500.00, range=[0.00, 36000.00]) C(mean=67.50, range=[0.00, 120.00]) 
--------------------------------------------------------------------------------
RowNames   A(store)    B(revenue)  C(units)  D(discount)  E(avg_price)  F(rate) 
---------- ----------- ----------- --------- ------------ ------------- --------
0:         'Taipei'         36000       120  '10%'                 300      0.1 
1:         'Tainan'         22400        80  '5%'                  280     0.05 
2:         'Hsinchu'            0         0  '0%'                    0        0 
3:         'Taichung'       19600        70  '12%'                 280     0.12 
```

On v0.3.5, a plain `B / C` stops at Hsinchu with a division-by-zero warning and the `avg_price` column is never added. `VALUE('10%')` comes back empty there, and `ROUND(1.005, 2)` gives 1 instead of 1.01.

On v0.3.6, `IFERROR(B / C, 0)` gives 0 on the rows where C is 0 instead of failing the whole column. A misspelt function or a missing column still fails.

A few more that now work the way an Excel user expects:

- `COUNTIF(A > 0)`, `SUMIF(A > 0, B)` and `AVGIF(STARTSWITH(C, 'a'), B)` take a condition written without quotes, so `&&`, `||` and functions work inside it.
- `DATE(2024, 3, 9)`, `TODAY()` and `NOW()`. `TODAY` and `NOW` read the clock once per call, so every row gets the same moment.
- `TEXT(x, '0.00')` and `TEXT(x, '%.2f')` both give `1.50`, and `FORMAT_DATE(d, 'yyyy-mm-dd')` works next to the Go layout `'2006-01-02'`.

`fmt.Println(dt)` in the example is new as well: `DataList` and `DataTable` now have a `String()` method, so `%v` prints the table instead of its internal fields.

## Taiwan stock data in Go: Fugle, FinMind, TWSE and TPEx listings, central bank rates

`datafetch` gets four Taiwan sources in this release:

- **`datafetch.Fugle`** reads Fugle's market data API: historical and intraday candles, quotes and trades for stocks, plus futures and options through `client.FutOpt`. `client.Stock.Stream()` opens Fugle's WebSocket stream of live trades, candles and order books, and reconnects and resubscribes on its own after a drop. It needs a Fugle API key, and some endpoints need a paid Fugle plan.
- **`FinMindClient.InstitutionalFutures` and `InstitutionalOptions`** return institutional trader data for one contract back to 2018, in the same columns as the TAIFEX client, so the two join. The exchange's website only serves the last three years.
- **`TWStock.Listings`** returns every listing the TWSE and the TPEx publish, current and ended, including companies that moved from the TPEx to the TWSE.
- **`datafetch.TWCentralBank`** reads the interbank overnight call-loan rate (daily from 1991) and the five major banks' average one-year deposit rate (monthly from 2001) from the central bank's open data, with no key, for Sharpe ratios and excess returns.

The last two need no API key:

```go
package main

import (
	"fmt"
	"time"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/datafetch"
)

func main() {
	// Central bank open data: no API key needed.
	cb, err := datafetch.TWCentralBank(datafetch.TWStockConfig{})
	if err != nil {
		panic(err)
	}
	overnight, err := cb.OvernightRate(time.Date(2026, 9, 1, 0, 0, 0, 0, time.UTC), time.Time{})
	if err != nil {
		panic(err)
	}
	overnight.ShowTail(3)

	// Every TWSE and TPEx listing, current and ended.
	stocks, err := datafetch.TWStock(datafetch.TWStockConfig{Interval: 300 * time.Millisecond})
	if err != nil {
		panic(err)
	}
	listings, err := stocks.Listings(datafetch.TWMarketAuto)
	if err != nil {
		panic(err)
	}
	fmt.Println(listings.NumRows(), "listings")

	// Companies that moved from the TPEx to the TWSE: MovedTo is "TWSE".
	moved := listings.FilterRowsWhere(func(row *insyra.DataList) bool {
		return row.Get(6) == "TWSE"
	})
	fmt.Println(moved.NumRows(), "moved from TPEx to TWSE")
	moved.ColRange("A", "B").ShowHead(3)
}
```

Output with v0.3.6 on November 29, 2026 (the central bank's file is updated about once a month, so its last day is usually one to two months back):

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

2778 listings
291 moved from TPEx to TWSE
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

`Listings` asks the TPEx twice for every year since 1994, about seventy requests in all, which is why the example sets `Interval`.

## Cronbach's alpha, Ljung-Box and other new statistics in Go

- **`stats.CronbachAlpha(dt, items, opts...)`** gives raw and standardized alpha, the mean inter-item correlation and, per item, its mean, SD, item-rest correlation (SPSS's Corrected Item-Total Correlation) and alpha if the item is deleted. `ReverseScored` names reverse-scored items, and the result also carries Feldt's confidence interval and Guttman's lambda 6. The results agree with R's `psych::alpha` on complete data.
- **`stats.Autocorrelation(series, maxLag)`** matches R's `acf`, and each lag carries the Ljung-Box statistic, equal to R's `Box.test`, plus a version that holds up when volatility changes, as with daily returns.
- **`stats.RunsTest`**, **`stats.WrightVarianceRatio`** (matching R's `vrtest::Wright`) and **`stats.DiscreteTimeHazard`** (equal to R's `glm`) test for randomness, random walks and how likely a spell is to end the longer it lasts.

## Portfolio rebalancing with trading costs in Go

`quant.OptimizePortfolio` can now plan a rebalance instead of a portfolio from scratch. The `MaximumUtility` objective takes your `CurrentWeights` and a `TransactionCostRate`, `MaxTurnover` caps how much you trade, `NetExposure` and the gross, long and short exposure caps set the leverage, and `Equalities` adds industry or factor neutrality. The release notes say the results agree with cvxpy to about 1e-11.

`quant.BacktestSignal` now accepts positions from -1 (fully short) to 1, with an optional `BorrowFee`, and every call that worked before gives the same result. `quant.MomentumPortfolios` builds Jegadeesh and Titman's momentum portfolios, with each group's monthly turnover for charging a trading cost.

## GPU tanh and the softmax fix in nn

The device `tanh` now settles almost every input in 64-bit integer arithmetic, which the release notes measure at about 90 times faster on an Apple M3 (31 ms instead of 2.85 s for 16.8 million values), with the same bits as `nn.Tanh` on the CPU. `Tape.Tanh`, `Tape.EdgeSum` and `Tape.Custom` (your own WGSL kernel through `accel.NewKernel`) run on tensors that stay on the GPU, and a lost GPU device now comes back as `accel.ErrDeviceLost`.

`nn`'s softmax and cross-entropy are fixed following Barron, Gnanapragasam and Tschannen, [A Fix for Softmax and Cross-Entropy](https://arxiv.org/abs/2610.31642). `SoftmaxCrossEntropy` no longer loses the label's gradient once the label's logit leads by more than about 16.6, and the new `SoftTargetCrossEntropy` (label smoothing, mixup) and `DistillationLoss` keep their gradients accurate in the same case.

## Upgrading to Insyra v0.3.6: 5 breaking changes

Each of the five turns a wrong or silent result into a right one or an error:

- **CCL refuses a row past the end of a table.** `@.5000`, or `@.(# + 1)` on the last row, used to read as a row of nils. It now fails the way `A.5000` does.
- **An unknown CSV `Encoding` name is an error** in `ReadCSV`, `ReadCSV_FileWithOptions`, `StreamCSV`, `csvxl.CsvToExcel` and `AppendCsvToExcel`. A typo such as `"big6"` used to read a Big5 file as mojibake. The error lists the supported names, and `cp950` and `cp936` are now accepted as Big5 and GBK.
- **`py`: a missing value in a polars DataFrame, or a pandas `pd.NA`, comes back as `nil`**, where it came back as `NaN` or made `insyra.Return` raise. Use `ClearNils` where you used `ClearNaNs` for these values.
- **`PrecisionFloat32Rounded` gives different bits** for cross-entropy and the `tanh` gradient, so a run recorded in that mode will not reproduce. The default precision is not affected.
- **`stats.VarianceRatio` and `stats.Autocorrelation` return named slice types**, `VarianceRatioResults` and `AutocorrelationResults`, with a `Show()`. Ranging over the result is unchanged; only a variable declared with the old function type needs the new result type.

## What Insyra 0.4 removes, and what to use now

Every old name keeps working on 0.3.x and logs one warning the first time it runs. Switch now and the code runs on 0.4 as it is.

| Deprecated | Use instead |
| --- | --- |
| CCL `TOBOOL`, `TONUM`, `TOSTR`, `SUBSTR` | `BOOL`, `VALUE`, `TEXT`, `MID` |
| CCL `REGEX_MATCH` | `REGEXTEST` |
| CCL `DATEPART`, `DAYOFMONTH` | `DAY`, `HOUR`, `MINUTE`, `SECOND` |
| CCL `DAY`, `HOUR`, `MINUTE`, `SECOND` on a duration | `DUR(x, 'day')` and the other units |
| `ReadExcelSheet`, `ReadExcel` | `excel.Read`, `excel.ReadFrom` |
| `DataTable.ToExcel`, `DataTable.WriteExcel`, `ExcelWriteOptions`, `ErrSheetExists` | `excel.Write`, `excel.WriteTo`, `excel.WriteOptions` |
| `csvxl.SheetNames` | `excel.SheetNames` |
| `DataTable.StandardScale`, `MinMaxScale`, `OneHotEncode` and the other scalers and encoders | the same names in `preprocess` |

`MOD` and the `%` operator, `WEEKDAY`, `TRIM` and `COUNT` keep their names and switch to Excel's answers in 0.4. They warn now only where the answer will change: `MOD` takes the sign of the second number (`MOD(-7, 3)` goes from -1 to 2), `WEEKDAY` counts Sunday as 1, `TRIM` collapses runs of spaces inside the text, and `COUNT` counts numbers and dates only. Use the new `COUNTA` to count every non-nil value on both lines.

## How to upgrade

One line installs every Insyra package, including the `datafetch`, `stats` and `quant` packages this post uses:

```sh
go get -u github.com/HazelnutParadise/insyra/allpkgs@v0.3.6
```

Insyra v0.3.6 still requires Go 1.26.9, the same as v0.3.5. If you'd rather run the `insyra` CLI in a container, `docker pull ghcr.io/hazelnutparadise/insyra:0.3.6` gets this release; see [Docs/container.md](https://github.com/HazelnutParadise/insyra/blob/main/Docs/container.md) for GPU flags.

The previous release: [Insyra v0.3.5 "Huashan": what's new](/posts/insyra-v0-3-5-huashan/).

New to Insyra? Start with [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/), or the [pandas for Golang cheat sheet](/posts/pandas-for-golang-cheat-sheet/) if you already know pandas.

## Missing a formula or a data source? Open an issue

If there's an Excel function CCL still spells differently, or a Taiwan data source you want in `datafetch`, [open an issue on GitHub](https://github.com/HazelnutParadise/insyra/issues). Bug reports from the upgrade are just as welcome there.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataList](https://hazelnutparadise.github.io/insyra/#/DataList), [DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [CCL](https://hazelnutparadise.github.io/insyra/#/CCL), [datafetch](https://hazelnutparadise.github.io/insyra/#/datafetch), [stats](https://hazelnutparadise.github.io/insyra/#/stats), [quant](https://hazelnutparadise.github.io/insyra/#/quant)) · [Full release notes](https://github.com/HazelnutParadise/insyra/releases/tag/v0.3.6) · [Official site](https://insyra.hazelnut-paradise.com)
