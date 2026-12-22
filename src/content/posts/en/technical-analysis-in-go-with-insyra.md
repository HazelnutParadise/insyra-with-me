---
title: "Golang Technical Analysis: RSI, MACD and a Backtest in Go"
description: "Golang technical analysis with Insyra: SMA, EMA, RSI and MACD in Go, a backtest on 10 years of Taiwan's 0050 ETF after costs, and a random-walk check."
pubDate: 2026-12-26
category: guides
tags: ["technical-analysis", "backtest", "quant", "rsi", "macd", "taiwan-stocks", "golang"]
faq: [{"q":"Is there a technical analysis library for Golang?","a":"Yes. Insyra's quant/ta package computes SMA, EMA, MACD, RSI, Bollinger bands, KD, ATR and more from a DataList. SMA, EMA, MACD, Bollinger, TrueRange and ATR follow TA-Lib's definitions, and their tests compare every one with TA-Lib."},{"q":"How do you calculate RSI in Golang?","a":"Pass a price DataList and a window to ta.RSI, for example ta.RSI(closes, 14). It uses Wilder's smoothing by default and returns one value per price, and the first 14 values are NaN because they don't have 14 price changes yet."},{"q":"How do you backtest a trading strategy in Golang?","a":"Build a signal of positions, 1 for fully invested and 0 for cash, and pass it with the asset's daily returns to quant.BacktestSignal. Each signal takes effect one day later, and BuyCost and SellCost take trading costs off. Feed the NetReturns to quant.SharpeRatio and quant.MaxDrawdown."},{"q":"Does technical analysis beat buy and hold?","a":"Not on 0050 from April 2015 to the end of 2024. After Taiwan trading costs, buy and hold returned 14.82% a year, holding only above the 60-day moving average returned 8.16%, and an RSI 30/70 rule returned 6.31%. The moving-average rule did cut the worst drawdown, from 33.96% to 21.89%."},{"q":"Do Insyra's indicators match pandas?","a":"Yes for the simple moving average: on 2,439 days of 0050 prices, ta.SMA and pandas rolling(20).mean() differed by at most 2.6e-13. Insyra's py package runs that pandas check from the same Go program."}]
draft: false
---

The docs of Insyra's technical analysis package open with a warning in bold: **"Technical analysis is bullshit."** The very next sentence says the tools are there so you can test that claim yourself. So let's test it.

[Insyra](https://github.com/HazelnutParadise/insyra) is a data analysis library for Golang, and its `quant/ta` package computes the usual indicators: moving averages, RSI, MACD and more. This post pulls ten years of daily prices for 0050, the Yuanta Taiwan Top 50 ETF, computes SMA, EMA, RSI and MACD in Go, backtests two classic rules against buy and hold after Taiwan trading costs, and then runs one rule on shuffled prices to see what's left once the order of the days is gone.

One line installs every Insyra package, including `datafetch` for the prices, `quant/ta` for the indicators, `quant` for the backtest, `gplot` for the chart and `py` for the pandas check:

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## Is there a technical analysis library for Golang?

Yes. Insyra's `quant/ta` package computes SMA, EMA, MACD, RSI, Bollinger bands, KD, ATR and more from a `DataList`. SMA, EMA, MACD, Bollinger, TrueRange and ATR follow TA-Lib's definitions, and their tests compare every one with TA-Lib.

TA-Lib is an open-source library of technical indicator formulas, written in C. `RSI` uses Wilder's original 1978 smoothing by default, and its tests pin the values of the StockCharts worked example. Every function returns an `error` instead of silently returning a wrong number: a missing price or an infinity comes back as an error that names the row.

The package also covers KD the way Taiwanese brokers' software computes it, plus channels, volume indicators, candlestick and chart patterns. Its sibling `quant` is the evaluation side: backtests, Sharpe ratios, drawdowns, walk-forward validation and overfitting checks.

## How do you get Taiwan stock prices into Go?

Call `DailyPricesAdjusted` on a `datafetch.TWStock` client with a stock code, a date range and the market. It reads daily bars from the Taiwan Stock Exchange with no API key and returns them as a `DataTable`.

```go
package main

import (
	"log"
	"time"

	"github.com/HazelnutParadise/insyra/datafetch"
)

func main() {
	stocks, err := datafetch.TWStock(datafetch.TWStockConfig{
		Interval:     3 * time.Second,
		Retries:      5,
		RetryBackoff: 3 * time.Second,
	})
	if err != nil {
		log.Fatal(err)
	}

	// DailyPricesAdjusted: daily bars with dividends taken out of the price drops
	prices, err := stocks.DailyPricesAdjusted("0050",
		time.Date(2015, 1, 1, 0, 0, 0, 0, time.UTC),
		time.Date(2024, 12, 31, 0, 0, 0, 0, time.UTC),
		datafetch.TWMarketTWSE)
	if err != nil {
		log.Fatal(err)
	}
	if err := prices.ToCSV("0050.csv", false, true, false); err != nil {
		log.Fatal(err)
	}
}
```

The adjusted columns (`AdjOpen`, `AdjHigh`, `AdjLow`, `AdjClose`) take dividends out of the price drops on ex-dividend days, so a return series built from them doesn't show a fake loss every time 0050 pays out. The exchange sends one month per request, so ten years is 120 requests. The exchange refuses requests that come too fast, and a 3-second `Interval` with retries is the starting point the docs suggest for a backfill like this. Save the result to CSV once, and every program below reads `0050.csv`: 2,439 trading days from January 2015 to December 2024.

## How do you calculate SMA, EMA, RSI and MACD in Golang?

Pass the closing prices as a `DataList` to `ta.SMA`, `ta.EMA`, `ta.RSI` or `ta.MACD` with the window you want. Each returns one value per day, and days without enough history yet are `NaN`.

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/quant/ta"
)

func main() {
	prices, err := insyra.ReadCSV_File("0050.csv", false, true)
	if err != nil {
		log.Fatal(err)
	}
	closes := prices.GetColByName("AdjClose")

	sma, err := ta.SMA(closes, 20)
	if err != nil {
		log.Fatal(err)
	}
	ema, err := ta.EMA(closes, 20)
	if err != nil {
		log.Fatal(err)
	}
	rsi, err := ta.RSI(closes, 14)
	if err != nil {
		log.Fatal(err)
	}
	macd, err := ta.MACD(closes, 12, 26, 9)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println("last day:", prices.GetColByName("Date").Get(-1))
	fmt.Printf("close %.2f, SMA(20) %.2f, EMA(20) %.2f, RSI(14) %.2f\n",
		closes.Get(-1), sma.Get(-1), ema.Get(-1), rsi.Get(-1))
	fmt.Printf("MACD %.2f, signal %.2f, histogram %.2f\n",
		macd.MACD.Get(-1), macd.Signal.Get(-1), macd.Histogram.Get(-1))
}
```

```text
last day: 2024-12-31 00:00:00 +0000 UTC
close 195.75, SMA(20) 196.15, EMA(20) 195.91, RSI(14) 51.12
MACD 1.26, signal 1.23, histogram 0.03
```

A quick read of those numbers: the SMA is the plain average of the last 20 closes, and the EMA weights recent days more, so here it sits closer to the last close. RSI runs from 0 to 100, and 51 is right in the middle. `ta.MACD` returns three lists at once, `MACD`, `Signal` and `Histogram`, and the histogram is just the gap between the first two.

RSI on its own works the same way. Pass a price `DataList` and a window to `ta.RSI`, for example `ta.RSI(closes, 14)`. It uses Wilder's smoothing by default and returns one value per price, and the first 14 values are NaN because they don't have 14 price changes yet.

## How do you backtest a trading strategy in Golang?

Build a signal of positions, 1 for fully invested and 0 for cash, and pass it with the asset's daily returns to `quant.BacktestSignal`. Each signal takes effect one day later, and `BuyCost` and `SellCost` take trading costs off. Feed the `NetReturns` to `quant.SharpeRatio` and `quant.MaxDrawdown`.

Two rules go up against buy and hold here:

- **Above SMA(60):** hold 0050 while it closes above its 60-day moving average, sit in cash otherwise.
- **RSI 30/70:** buy when RSI(14) drops below 30 (oversold), sell when it climbs above 70 (overbought).

The costs are Taiwan's: 0.1425% broker commission each way, plus the 0.1% transaction tax on ETF sales.

```go
package main

import (
	"fmt"
	"log"
	"time"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/quant"
	"github.com/HazelnutParadise/insyra/quant/ta"
)

func main() {
	prices, err := insyra.ReadCSV_File("0050.csv", false, true)
	if err != nil {
		log.Fatal(err)
	}
	closes := prices.GetColByName("AdjClose")
	sma, _ := ta.SMA(closes, 60)
	rsi, _ := ta.RSI(closes, 14)
	returns := prices.PctChangeCol("AdjClose", 1)

	// Start on row 60, the first row where SMA(60), RSI(14) and the return all exist.
	var assetReturns, hold, trend, oversold []float64
	inRSI := 0.0
	for t := 60; t < closes.Len(); t++ {
		assetReturns = append(assetReturns, returns.Get(t).(float64))
		hold = append(hold, 1)
		if closes.Get(t).(float64) > sma.Get(t).(float64) {
			trend = append(trend, 1)
		} else {
			trend = append(trend, 0)
		}
		if r := rsi.Get(t).(float64); r < 30 {
			inRSI = 1
		} else if r > 70 {
			inRSI = 0
		}
		oversold = append(oversold, inRSI)
	}

	first, _ := time.Parse("2006-01-02", prices.GetColByName("Date").Get(59).(string)[:10])
	last, _ := time.Parse("2006-01-02", prices.GetColByName("Date").Get(-1).(string)[:10])
	days := int(last.Sub(first).Hours() / 24)

	report("Buy and hold", hold, assetReturns, days)
	report("Above SMA(60)", trend, assetReturns, days)
	report("RSI 30/70", oversold, assetReturns, days)
}

// report backtests one signal with Taiwan ETF costs and prints the headline numbers.
func report(name string, signal, assetReturns []float64, days int) {
	res, err := quant.BacktestSignal(insyra.NewDataList(signal), insyra.NewDataList(assetReturns),
		quant.BacktestOptions{BuyCost: 0.001425, SellCost: 0.002425})
	if err != nil {
		log.Fatal(err)
	}
	equity := []float64{1}
	for _, r := range res.NetReturns.ToF64Slice() {
		equity = append(equity, equity[len(equity)-1]*(1+r))
	}
	annual, _ := quant.AnnualizedReturn(insyra.NewDataList(equity), days)
	sharpe, _ := quant.SharpeRatio(res.NetReturns, 0, 252)
	drawdown, _ := quant.MaxDrawdown(insyra.NewDataList(equity))
	fmt.Printf("%-13s annual %5.2f%%  Sharpe %.2f  max drawdown %5.2f%%  trades %d\n",
		name, annual*100, sharpe, drawdown*100, res.Trades)
}
```

```text
Buy and hold  annual 14.82%  Sharpe 0.88  max drawdown 33.96%  trades 1
Above SMA(60) annual  8.16%  Sharpe 0.69  max drawdown 21.89%  trades 133
RSI 30/70     annual  6.31%  Sharpe 0.59  max drawdown 29.10%  trades 18
```

| April 2015 to December 2024 | Buy and hold | Above SMA(60) | RSI 30/70 |
|---|---|---|---|
| Annual return | 👑 14.82% | 8.16% | 6.31% |
| Sharpe ratio | 👑 0.88 | 0.69 | 0.59 |
| Worst drawdown | 33.96% | 👑 21.89% | 29.10% |
| Trades | 1 | 133 | 18 |

Buy and hold wins on return and on Sharpe ratio. The moving-average rule wins one row, the worst drawdown, and needed 133 trades to do it.

![Line chart of the value of 1 invested in 0050 after costs, x axis Year with ticks at 2016, 2020 and 2024: buy and hold as a solid line, the SMA(60) rule as a dashed line that ends below it](../../../assets/posts/technical-analysis-in-go-equity.png "Buy and hold vs the SMA(60) rule on 0050, drawn with gplot")

The flat stretches of the dashed line are the days the rule sat in cash. It sidestepped part of the big drops and missed part of the rallies that followed. The chart is the same backtest, drawn with `gplot.CreateLineChart`.

## Does technical analysis beat buy and hold? A Go test on shuffled prices

Not on 0050 from April 2015 to the end of 2024. After Taiwan trading costs, buy and hold returned 14.82% a year, holding only above the 60-day moving average returned 8.16%, and an RSI 30/70 rule returned 6.31%. The moving-average rule did cut the worst drawdown, from 33.96% to 21.89%.

A shuffle shows why. `ta.ShuffleBars` rebuilds the price path with the days in random order, keeping each day's own move, so any pattern in the order of the days is gone while the first and last prices stay the same.

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/quant"
	"github.com/HazelnutParadise/insyra/quant/ta"
)

func main() {
	prices, err := insyra.ReadCSV_File("0050.csv", false, true)
	if err != nil {
		log.Fatal(err)
	}
	open := prices.GetColByName("AdjOpen")
	high := prices.GetColByName("AdjHigh")
	low := prices.GetColByName("AdjLow")
	closes := prices.GetColByName("AdjClose")

	real := edge(closes)
	fmt.Printf("real prices: SMA(60) rule Sharpe minus buy-and-hold Sharpe = %.2f\n", real)

	beat := 0
	for seed := uint64(0); seed < 200; seed++ {
		fake, err := ta.ShuffleBars(open, high, low, closes, ta.ShuffleOptions{Seed: seed})
		if err != nil {
			log.Fatal(err)
		}
		if edge(fake.GetColByName("Close")) >= real {
			beat++
		}
	}
	fmt.Printf("shuffled price paths with an edge at least that big: %d of 200\n", beat)
}

// edge returns the Sharpe ratio of "hold while above SMA(60)" minus that of buy and hold.
func edge(closes *insyra.DataList) float64 {
	sma, _ := ta.SMA(closes, 60)
	c, s := closes.ToF64Slice(), sma.ToF64Slice()
	var returns, hold, trend []float64
	for t := 60; t < len(c); t++ {
		returns = append(returns, c[t]/c[t-1]-1)
		hold = append(hold, 1)
		if c[t] > s[t] {
			trend = append(trend, 1)
		} else {
			trend = append(trend, 0)
		}
	}
	return sharpe(trend, returns) - sharpe(hold, returns)
}

// sharpe backtests one signal with Taiwan ETF costs and returns its annualized Sharpe ratio.
func sharpe(signal, returns []float64) float64 {
	res, err := quant.BacktestSignal(insyra.NewDataList(signal), insyra.NewDataList(returns),
		quant.BacktestOptions{BuyCost: 0.001425, SellCost: 0.002425})
	if err != nil {
		log.Fatal(err)
	}
	s, _ := quant.SharpeRatio(res.NetReturns, 0, 252)
	return s
}
```

```text
real prices: SMA(60) rule Sharpe minus buy-and-hold Sharpe = -0.19
shuffled price paths with an edge at least that big: 32 of 200
```

On real prices the SMA(60) rule's Sharpe ratio was 0.19 below buy and hold. On 168 of the 200 shuffled paths it did even worse than that. So real 0050 prices do have a bit of order the moving average picks up, but not enough to pay for the time out of the market and the 133 trades.

That lines up with the study in the `quant/ta` docs (October 2026), which checked 17 common theories on Taiwan stocks, US stocks and 47 national indexes, after costs and with rules fixed in advance. Scored on 2015 to 2026, following an indicator stock by stock beat buy and hold for 0% to 0.1% of Taiwan and US stocks, and of 90-odd rules for moving in and out of the whole market, none beat buy and hold significantly.

If you test your own rules, `quant` has the tools to catch a lucky backtest: `DeflatedSharpeRatio` and `PBO` for how much of a winning backtest is luck from trying many rules, and `WalkForward` for picking parameters on one stretch of data and scoring them on the next.

## Do Go's indicator numbers match pandas?

Yes for the simple moving average: on 2,439 days of 0050 prices, `ta.SMA` and pandas `rolling(20).mean()` differed by at most 2.6e-13. Insyra's `py` package runs that pandas check from the same Go program.

```go
package main

import (
	"fmt"
	"log"
	"math"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/py"
	"github.com/HazelnutParadise/insyra/quant/ta"
)

func main() {
	prices, err := insyra.ReadCSV_File("0050.csv", false, true)
	if err != nil {
		log.Fatal(err)
	}
	closes := prices.GetColByName("AdjClose")
	sma, err := ta.SMA(closes, 20)
	if err != nil {
		log.Fatal(err)
	}

	// $v1 arrives in Python as a pandas Series
	var fromPandas *insyra.DataList
	if err := py.RunCodef(&fromPandas, `insyra.Return($v1.rolling(20).mean())`, closes); err != nil {
		log.Fatal(err)
	}

	gap := 0.0
	for i := 19; i < closes.Len(); i++ {
		gap = math.Max(gap, math.Abs(sma.Get(i).(float64)-fromPandas.Get(i).(float64)))
	}
	fmt.Printf("%d days, largest gap between ta.SMA and pandas rolling(20).mean(): %.1e\n", closes.Len(), gap)
}
```

```text
2439 days, largest gap between ta.SMA and pandas rolling(20).mean(): 2.6e-13
```

A gap of 2.6e-13 is floating-point rounding, nothing more. A `DataList` passed as `$v1` arrives in Python as a pandas Series, and `insyra.Return` sends the result back as a `DataList`. The first call sets up the Python environment with `uv`, so it takes a while once. The same bridge works for any Python library you still rely on, as covered in [Golang vs Python for data analysis](/posts/go-vs-python-for-data-analysis/).

## Missing an indicator in Golang? Open an issue

If an indicator you use isn't in `quant/ta`, or its numbers don't match the software you compare against, open an issue at [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) with the prices and the values you expected. Bug reports, feature requests and "how do I test this rule in Go?" questions are all welcome.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataList](https://hazelnutparadise.github.io/insyra/#/DataList), [DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [ta](https://hazelnutparadise.github.io/insyra/#/quant-ta), [quant](https://hazelnutparadise.github.io/insyra/#/quant), [datafetch](https://hazelnutparadise.github.io/insyra/#/datafetch), [gplot](https://hazelnutparadise.github.io/insyra/#/gplot), [py](https://hazelnutparadise.github.io/insyra/#/py)) · [Official site](https://insyra.hazelnut-paradise.com)

More Taiwan market data, from listings to central bank rates, is in the [v0.3.6 release post](/posts/insyra-v0-3-6-huashan/). New here? Start with [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/).
