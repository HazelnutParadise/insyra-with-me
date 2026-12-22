---
title: "技術分析有用嗎？用 Go 回測 0050（2015–2024），均線、RSI 都輸買進持有"
description: "用 Go 語言和 Insyra 算均線、RSI、MACD，抓 0050 還原股價回測，扣掉手續費和交易稅後，兩種技術分析策略的報酬都輸給買進持有。"
pubDate: 2026-12-26
category: guides
tags: ["technical-analysis", "backtest", "quant", "rsi", "macd", "taiwan-stocks", "golang"]
faq: [{"q":"技術分析有用嗎？","a":"以 0050 在 2015 年 4 月到 2024 年底的資料來看，扣掉台灣的交易成本後，買進持有的年化報酬是 14.82%，站上季線才持有的策略是 8.16%，RSI 30/70 策略是 6.31%，兩種技術分析策略的報酬都輸給買進持有。均線策略唯一贏的是最大回撤，從 33.96% 降到 21.89%。"},{"q":"Golang 有技術分析套件嗎？","a":"有。Insyra 的 quant/ta 套件可以從 DataList 算出 SMA、EMA、MACD、RSI、布林通道、KD、ATR 等指標，其中 SMA、EMA、MACD、布林通道、TrueRange、ATR 都照 TA-Lib 的定義，測試也逐一跟 TA-Lib 比對過。"},{"q":"Go 語言怎麼算 RSI？","a":"把收盤價放進 DataList，交給 Insyra 的 ta.RSI，例如 ta.RSI(closes, 14)。預設用威爾德（Wilder）的平滑方法，每天回傳一個值，前 14 天因為還湊不滿 14 個漲跌，結果是 NaN。"},{"q":"Golang 量化交易怎麼回測？","a":"先做出每天的持股訊號，1 是全部持有、0 是空手，再跟每日報酬一起交給 quant.BacktestSignal。訊號會在隔天才生效，BuyCost 和 SellCost 會扣掉手續費和交易稅，回測出來的 NetReturns 再交給 quant.SharpeRatio 和 quant.MaxDrawdown 算績效。"},{"q":"Go 算的技術指標跟 pandas 一樣嗎？","a":"簡單移動平均對得上：0050 的 2,439 個交易日，ta.SMA 和 pandas 的 rolling(20).mean() 最多只差 2.6e-13。這個比對是用 Insyra 的 py 套件，在同一個 Go 程式裡呼叫 pandas 完成的。"}]
draft: false
---

先講結論：以 0050 在 2015 年 4 月到 2024 年底的資料來看，扣掉台灣的交易成本後，買進持有的年化報酬是 14.82%，站上季線才持有的策略是 8.16%，RSI 30/70 策略是 6.31%，兩種技術分析策略的報酬都輸給買進持有。均線策略唯一贏的是最大回撤，從 33.96% 降到 21.89%。

這篇的工具是 [Insyra](https://github.com/HazelnutParadise/insyra)（Go 語言的資料分析套件）。它的技術分析套件 `quant/ta`，文件開頭就用粗體寫著「Technical analysis is bullshit.」，下一句接著說：這些工具是讓你自己驗證這句話用的。所以這篇就來驗證，用 6 個 Go 程式完成：抓股價、算指標、回測、畫圖、洗牌對照、跟 pandas 比對。

先裝好 Insyra。一行就把所有子套件裝好，這篇用到的 `datafetch`（抓股價）、`quant/ta`（技術指標）、`quant`（回測和績效）、`gplot`（畫圖）、`py`（呼叫 pandas）都包含在內：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## 技術分析有用嗎？用 Go 回測 0050 的結果

在 0050 上，兩種技術分析策略的報酬都沒贏過買進持有。兩種策略都是很常見的用法，回測期間從 2015 年 4 月到 2024 年 12 月，交易成本照台灣的算：買賣各收 0.1425% 手續費，賣出 ETF 再加 0.1% 證券交易稅。

- **站上季線才持有：** 0050 收盤價在 60 日均線（季線）之上就持有，跌破就空手。
- **RSI 30/70：** RSI(14) 跌破 30（超賣）買進，漲過 70（超買）賣出。

| 2015/4～2024/12 | 買進持有 | 站上季線才持有 | RSI 30/70 |
|---|---|---|---|
| 年化報酬 | 👑 14.82% | 8.16% | 6.31% |
| 夏普值 | 👑 0.88 | 0.69 | 0.59 |
| 最大回撤 | 33.96% | 👑 21.89% | 29.10% |
| 交易次數 | 1 | 133 | 18 |

![0050 扣掉交易成本後，每投入 1 元的價值變化折線圖，橫軸是年份（標出 2016、2020、2024），實線是買進持有，虛線是站上季線才持有的策略，最後停在實線下方](../../../assets/posts/technical-analysis-in-go-equity.png "0050 買進持有和季線策略比較，用 gplot 畫的")

虛線平平不動的地方，就是策略空手的日子。大跌時它躲掉一部分，接下來的反彈也跟著少賺一部分，進出 133 次的成本又一直在扣。下面看這些數字怎麼用 Go 算出來。

## Golang 怎麼抓台股股價？下載 0050 還原股價

用 `datafetch.TWStock` 建一個客戶端，呼叫 `DailyPricesAdjusted`，給股票代號、日期區間和市場，就能從台灣證券交易所抓到每天的開高低收，不用 API 金鑰，回傳的就是 `DataTable`。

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

`AdjOpen`、`AdjHigh`、`AdjLow`、`AdjClose` 是還原股價：除息那天的價格下跌被調整掉，0050 每次配息，報酬率才不會多出一筆假的虧損。證交所一次只給一個月，十年就是 120 次請求；請求太密集會被擋，文件建議長時間回補先從 3 秒間隔加上重試開始。抓一次存成 CSV，後面每個程式都讀 `0050.csv`，總共 2,439 個交易日，從 2015 年 1 月到 2024 年 12 月。

## 均線、RSI、MACD 怎麼算？Go 語言一次算完

把收盤價的 `DataList` 分別交給 `ta.SMA`、`ta.EMA`、`ta.RSI`、`ta.MACD`，再給天數就好。每個函式都是一天回傳一個值，資料還不夠天數的日子會是 `NaN`。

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

這幾個數字怎麼看：

- **SMA(20)** 是最近 20 個收盤價的平均，也就是常說的月線。**EMA(20)** 比較看重最近幾天，所以這裡它比 SMA 更貼近最後的收盤價。
- **RSI** 介於 0 到 100，算的是一段期間平均漲幅和平均跌幅的比例。常見看法是 70 以上超買、30 以下超賣，這天的 51 剛好在中間。
- **MACD** 一次回傳三條線：`MACD`、`Signal` 和 `Histogram`，柱狀體 `Histogram` 就是前兩條線的差。

### Golang 有技術分析套件嗎？

有。Insyra 的 `quant/ta` 套件可以從 `DataList` 算出 SMA、EMA、MACD、RSI、布林通道、KD、ATR 等指標，其中 SMA、EMA、MACD、布林通道、TrueRange、ATR 都照 TA-Lib 的定義，測試也逐一跟 TA-Lib 比對過。TA-Lib 是一套用 C 寫的開源技術指標函式庫。

### Go 語言怎麼算 RSI？

把收盤價放進 `DataList`，交給 Insyra 的 `ta.RSI`，例如 `ta.RSI(closes, 14)`。預設用威爾德（Wilder）的平滑方法，每天回傳一個值，前 14 天因為還湊不滿 14 個漲跌，結果是 NaN。KD 預設是台灣券商看盤軟體的算法，跟 TA-Lib 的 STOCH 不一樣；遇到缺值或無限大，函式會回傳錯誤並指出是哪一列，不會默默給你一個錯的數字。

## Golang 量化交易怎麼回測？用 BacktestSignal 跑策略

先做出每天的持股訊號，1 是全部持有、0 是空手，再跟每日報酬一起交給 `quant.BacktestSignal`。訊號會在隔天才生效，`BuyCost` 和 `SellCost` 會扣掉手續費和交易稅，回測出來的 `NetReturns` 再交給 `quant.SharpeRatio` 和 `quant.MaxDrawdown` 算績效。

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

訊號隔天才生效這點很重要：用今天收盤算出來的訊號，賺不到今天的漲幅，回測就不會偷看到未來。最上面的比較表和折線圖就是這支程式的結果，折線圖則是用 `gplot.CreateLineChart` 把同一份回測畫出來。

## 均線策略真的有抓到趨勢嗎？用 Go 洗牌股價對照

有抓到一點，但不夠付成本。`ta.ShuffleBars` 會把每天的 K 棒打亂順序、重新接成一條股價路徑：每天自己的漲跌幅不變，第一天和最後一天的價格也不變，只有「日子的先後順序」不見了。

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

在真實股價上，季線策略的夏普值比買進持有低 0.19；200 條洗牌路徑裡，有 168 條輸得比這還多。也就是說，0050 真實的走勢確實有一點順序，均線抓得到，但這一點點不夠彌補空手錯過的漲幅和 133 次進出的成本。

這跟 `quant/ta` 文件裡的研究（2026 年 10 月）一致：他們在台股、美股和 47 個國家指數上檢驗了 17 種常見理論，扣掉交易成本，規則也事先定好。只看 2015 到 2026 年的資料，逐檔照指標操作能贏過買進持有的台股和美股只有 0% 到 0.1%；90 多種進出大盤的規則，沒有一種顯著贏過買進持有。

要測自己的策略，`quant` 也有防止自己騙自己的工具：`DeflatedSharpeRatio` 和 `PBO` 看試了很多規則之後，最好的那個回測有多少是運氣；`WalkForward` 在一段資料上挑參數、在下一段資料上打分數。

## Go 算的技術指標跟 Python pandas 一樣嗎？

簡單移動平均對得上：0050 的 2,439 個交易日，`ta.SMA` 和 pandas 的 `rolling(20).mean()` 最多只差 2.6e-13。這個比對是用 Insyra 的 `py` 套件，在同一個 Go 程式裡呼叫 pandas 完成的。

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

2.6e-13 只是浮點數的捨入誤差。`DataList` 用 `$v1` 傳過去，在 Python 那邊就是 pandas Series，`insyra.Return` 再把結果傳回來變成 `DataList`。第一次呼叫會用 `uv` 建好 Python 環境，所以會比較久。原本用 Python 寫的分析，也能用同一個方法從 Go 呼叫，[Golang 和 Python 資料分析比較](/zh-tw/posts/go-vs-python-for-data-analysis/)那篇有更多例子。

## Golang 還缺哪個技術指標？到 GitHub 開 issue

如果你常用的指標 `quant/ta` 還沒有，或算出來跟你對照的軟體不一樣，歡迎到 [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) 開 issue，附上股價資料和你預期的數值最有幫助。回報 bug、提功能需求，或是問「這個策略用 Go 要怎麼測？」都可以。

[Insyra GitHub](https://github.com/HazelnutParadise/insyra) · [文件](https://hazelnutparadise.github.io/insyra/)（[DataList](https://hazelnutparadise.github.io/insyra/#/DataList)、[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[ta](https://hazelnutparadise.github.io/insyra/#/quant-ta)、[quant](https://hazelnutparadise.github.io/insyra/#/quant)、[datafetch](https://hazelnutparadise.github.io/insyra/#/datafetch)、[gplot](https://hazelnutparadise.github.io/insyra/#/gplot)、[py](https://hazelnutparadise.github.io/insyra/#/py)）· [官方網站](https://insyra.hazelnut-paradise.com)

更多台股資料，從上市櫃清單到央行利率，可以看 [v0.3.6 版本介紹](/zh-tw/posts/insyra-v0-3-6-huashan/)。第一次接觸 Insyra，可以從[用 Insyra 做第一份 Go 資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)開始。
