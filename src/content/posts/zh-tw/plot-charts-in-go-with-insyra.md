---
title: "Go 資料視覺化教學：7 種圖表怎麼畫？從折線圖到 K 線圖"
description: "用 Go 語言畫圖表：Insyra 的 plot、gplot 畫折線圖、長條圖、直方圖、散佈圖、盒鬚圖、圓餅圖、K 線圖，存成 PNG、SVG、PDF 或互動 HTML。"
pubDate: 2026-12-19
category: guides
tags: ["charts", "plot", "gplot", "data-visualization", "go-echarts", "gonum", "golang"]
faq: [{"q":"Go 語言畫圖表要用哪個套件？","a":"看圖表最後要放哪裡。要在瀏覽器裡互動（滑過去看數字、點圖例隱藏某條線），用 go-echarts，也就是 Insyra 的 plot 套件；要一張圖片放進報告、README 或 PDF，用 gonum/plot，也就是 Insyra 的 gplot 套件。"},{"q":"Golang 直方圖怎麼畫？跟長條圖差在哪？","a":"把一個數值欄位交給 gplot.CreateHistogram，用 Bins 設定要切幾組。直方圖和長條圖長得像，用途不一樣：長條圖比較不同類別（A 店、B 店），直方圖看一個數值的分布，每根柱子是一段數值區間裡有幾筆資料。"},{"q":"Golang 盒鬚圖怎麼畫？","a":"呼叫 plot.CreateBoxPlot，給它一個 BoxPlotSeries，裡面每個 DataList 是一個盒子，順序跟 XAxis 一樣。每個盒子畫的是五數摘要：最小值、第一四分位數、中位數、第三四分位數、最大值。"},{"q":"Golang K 線圖怎麼畫？","a":"每天一個 plot.KlinePoint，填好 Date、Open、High、Low、Close（日期、開盤、最高、最低、收盤），交給 plot.CreateKlineChart。它會自動照日期排序，而且是直接排你傳進去的那個 slice。"},{"q":"Go 語言圖表怎麼存成 PNG、HTML？","a":"gplot 用 gplot.SaveChart，副檔名決定格式：.png、.jpg、.svg、.pdf、.tif、.tex 都可以。plot 則是 plot.SaveHTML 存互動網頁、plot.SavePNG 存圖片。"},{"q":"Go 語言可以用 matplotlib、seaborn 畫圖嗎？","a":"可以。Insyra 的 py 套件能從 Go 直接跑 Python，自動建好的環境裡已經有 matplotlib 和 seaborn（以 matplotlib 為基礎的 Python 畫圖套件）。DataTable 用 $v1 傳過去，在 Python 那邊就是 pandas DataFrame。"}]
draft: false
---

資料分析做完，最後一步通常是畫圖。用 Go 語言也能畫，而且不用另外開 Python。這篇用 [Insyra](https://github.com/HazelnutParadise/insyra)（Go 語言的資料分析套件）畫 7 種常用圖表：折線圖、長條圖、直方圖、散佈圖、盒鬚圖、圓餅圖、K 線圖。每一種都附上可以直接跑的程式和畫出來的圖。

先裝好 Insyra。一行就把所有子套件裝好，這篇用到的 `plot`、`gplot`、`py` 都包含在內：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## Go 語言畫圖表要用哪個套件？go-echarts 和 gonum/plot 比較

看圖表最後要放哪裡。要在瀏覽器裡互動（滑過去看數字、點圖例隱藏某條線），用 go-echarts，也就是 Insyra 的 plot 套件；要一張圖片放進報告、README 或 PDF，用 gonum/plot，也就是 Insyra 的 gplot 套件。

go-echarts 是把 JavaScript 圖表庫 Apache ECharts 搬到 Go 的套件，gonum/plot 則是 Gonum（Go 的數值運算套件）的畫圖工具。Insyra 把兩個都包好了，折線圖、長條圖、直方圖這類圖表，可以直接把 `DataList` 丟進去就好。

| | `plot`（go-echarts） | `gplot`（gonum/plot） |
|---|---|---|
| 輸出 | 互動 HTML，或 PNG | PNG、JPG、SVG、PDF、TIFF、TeX |
| 圖表種類 | 👑 13 種，含圓餅圖、盒鬚圖、K 線圖、雷達圖、桑基圖 | 7 種：長條圖、直方圖、折線圖、散佈圖、階梯圖、函數圖、熱力圖 |
| 滑鼠互動 | 👑 有 | 沒有，是靜態圖片 |
| 印刷用向量檔（SVG、PDF） | 沒有 | 👑 有 |
| 存 PNG 要不要瀏覽器 | 要 Chrome 或 Chromium（或線上算圖服務） | 👑 不用，純 Go |

## Golang 折線圖怎麼畫？一次存成 PNG、SVG、PDF

每條線放進一個有名字的 `DataList`，交給 `gplot.CreateLineChart`，再用 `gplot.SaveChart` 存檔，副檔名決定格式。

```go
package main

import (
	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/gplot"
)

func main() {
	storeA := insyra.NewDataList(120, 135, 128, 150, 162, 171).SetName("Store A")
	storeB := insyra.NewDataList(98, 110, 125, 119, 140, 158).SetName("Store B")

	chart := gplot.CreateLineChart(gplot.LineChartConfig{
		Title:     "Monthly sales",
		XAxis:     []float64{1, 2, 3, 4, 5, 6},
		XAxisName: "Month",
		YAxisName: "Units sold",
	}, []*insyra.DataList{storeA, storeB})
	if chart == nil {
		return
	}
	gplot.SaveChart(chart, "out/line.png")
	gplot.SaveChart(chart, "out/line.svg")
	gplot.SaveChart(chart, "out/line.pdf")
}
```

![用 Insyra gplot 畫的折線圖：A 店和 B 店 1 到 6 月的銷售量](../../../assets/posts/plot-charts-in-go-line.png "gplot.CreateLineChart 畫出的折線圖")

DataList 的名字會自動變成圖例。銷售數字是這篇自己編的示範資料。同一張圖存成 PNG、SVG、PDF 三種格式，只差在檔名。

如果直接用 gonum/plot 寫，要自己把每個數列轉成座標點、建線、加圖例，同一張圖寫了 41 行；用 `gplot` 是 24 行。

## Go 語言長條圖怎麼做？輸出可以互動的 HTML

呼叫 `plot.CreateBarChart`，每個系列給一個 `DataList`，要互動網頁就用 `plot.SaveHTML` 存檔，要圖片就用 `plot.SavePNG`。

```go
package main

import (
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/plot"
)

func main() {
	storeA := insyra.NewDataList(120, 135, 128, 150, 162, 171).SetName("Store A")
	storeB := insyra.NewDataList(98, 110, 125, 119, 140, 158).SetName("Store B")

	chart := plot.CreateBarChart(plot.BarChartConfig{
		Title:      "Monthly sales",
		XAxis:      []string{"Jan", "Feb", "Mar", "Apr", "May", "Jun"},
		YAxisName:  "Units sold",
		ShowLabels: true,
	}, storeA, storeB)
	if chart == nil {
		return
	}
	if err := plot.SaveHTML(chart, "out/bar.html"); err != nil {
		log.Fatal(err)
	}
	// false: render with local Chrome only, never the online fallback
	if err := plot.SavePNG(chart, "out/bar.png", false); err != nil {
		log.Fatal(err)
	}
}
```

![用 Insyra plot 畫的分組長條圖：A 店和 B 店每月銷售量，柱子上有數字](../../../assets/posts/plot-charts-in-go-bar.png "plot.CreateBarChart 畫出的長條圖")

打開 `bar.html`，滑鼠移到柱子上會顯示數字，點圖例可以把某一家店藏起來。這個網頁會從 go-echarts 的網站載入 ECharts，所以要有網路才看得到圖。

## Golang 直方圖怎麼畫？跟長條圖差在哪？

把一個數值欄位交給 `gplot.CreateHistogram`，用 `Bins` 設定要切幾組。直方圖和長條圖長得像，用途不一樣：長條圖比較不同類別（A 店、B 店），直方圖看一個數值的分布，每根柱子是一段數值區間裡有幾筆資料。

這裡用[鳶尾花（iris）資料集](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv) 150 朵花的花瓣長度：

```go
package main

import (
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/gplot"
)

func main() {
	iris, err := insyra.ReadCSV_File("iris.csv", false, true, "utf-8")
	if err != nil {
		log.Fatal(err)
	}

	chart := gplot.CreateHistogram(gplot.HistogramConfig{
		Title:     "Iris petal length",
		XAxisName: "Petal length (cm)",
		YAxisName: "Flowers",
		Bins:      20,
	}, iris.GetColByName("petal_length"))
	if chart == nil {
		return
	}
	gplot.SaveChart(chart, "out/histogram.png")
}
```

![鳶尾花花瓣長度的直方圖，切成 20 組：2 公分以下一群，3 到 7 公分一群](../../../assets/posts/plot-charts-in-go-histogram.png "gplot.CreateHistogram 畫出的直方圖")

中間那段空白就是重點：setosa 這個品種的花瓣都不到 2 公分，另外兩個品種落在 3 到 7 公分左右。`Bins` 設 0 或負數時，`gplot` 預設切 10 組。

## Go 語言散佈圖怎麼畫？看兩個欄位有沒有關係

把點依系列放進 `map[string][][]float64`，每個點是 `{x, y}`，再交給 `gplot.CreateScatterPlot`。map 的每個 key 會變成一個系列，有自己的點形狀。

```go
package main

import (
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/gplot"
)

func main() {
	iris, err := insyra.ReadCSV_File("iris.csv", false, true, "utf-8")
	if err != nil {
		log.Fatal(err)
	}

	// one series per species: [][]float64{{x, y}, ...}
	points := map[string][][]float64{}
	for i := 0; i < iris.NumRows(); i++ {
		row := iris.GetRow(i)
		species := row.Get(4).(string)
		points[species] = append(points[species],
			[]float64{row.Get(2).(float64), row.Get(3).(float64)})
	}

	chart := gplot.CreateScatterPlot(gplot.ScatterPlotConfig{
		Title:     "Iris petals",
		XAxisName: "Petal length (cm)",
		YAxisName: "Petal width (cm)",
	}, points)
	if chart == nil {
		return
	}
	gplot.SaveChart(chart, "out/scatter.png")
}
```

![鳶尾花花瓣長度對花瓣寬度的散佈圖，三個品種用不同形狀的點](../../../assets/posts/plot-charts-in-go-scatter.png "gplot.CreateScatterPlot 畫出的散佈圖")

怎麼看：點越接近一條斜線，兩個欄位的關係越強。這張圖的花瓣越長、花瓣也越寬，setosa 自己在左下角一群，versicolor 和 virginica 有一點重疊。要讓程式自己分辨這兩個品種，可以看 [Golang 機器學習教學](/zh-tw/posts/machine-learning-in-go-with-insyra/)。

## Golang 盒鬚圖怎麼畫、怎麼看？

呼叫 `plot.CreateBoxPlot`，給它一個 `BoxPlotSeries`，裡面每個 `DataList` 是一個盒子，順序跟 `XAxis` 一樣。每個盒子畫的是五數摘要：最小值、第一四分位數、中位數、第三四分位數、最大值。

```go
package main

import (
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/plot"
)

func main() {
	iris, err := insyra.ReadCSV_File("iris.csv", false, true, "utf-8")
	if err != nil {
		log.Fatal(err)
	}
	species := []string{"setosa", "versicolor", "virginica"}

	var groups []insyra.IDataList
	for _, s := range species {
		groups = append(groups, bySpecies(iris, "sepal_length", s))
	}

	chart := plot.CreateBoxPlot(plot.BoxPlotConfig{
		Title:     "Iris sepal length by species",
		XAxis:     species,
		YAxisName: "Sepal length (cm)",
	}, plot.BoxPlotSeries{Name: "sepal length", Data: groups})
	if chart == nil {
		return
	}
	if err := plot.SaveHTML(chart, "out/boxplot.html"); err != nil {
		log.Fatal(err)
	}
	if err := plot.SavePNG(chart, "out/boxplot.png", false); err != nil {
		log.Fatal(err)
	}
}

// bySpecies returns one column of iris.csv split by species.
func bySpecies(iris *insyra.DataTable, col string, species string) *insyra.DataList {
	rows := iris.Clone().FilterRowsWhere(func(row *insyra.DataList) bool {
		return row.Get(4) == species
	})
	return rows.GetColByName(col).SetName(species)
}
```

![鳶尾花三個品種花萼長度的盒鬚圖，virginica 最高](../../../assets/posts/plot-charts-in-go-boxplot.png "plot.CreateBoxPlot 畫出的盒鬚圖")

怎麼看：盒子中間那條線是中位數，盒子本身是中間 50% 的資料，上下的鬚一路畫到最大值和最小值。所以這裡的離群值不會另外畫成點，virginica 往下拉長的鬚，就是一朵花萼只有 4.9 公分的花，其他 virginica 都在 5.6 公分以上。

## Go 語言圓餅圖怎麼做？自動顯示百分比

把 `plot.PieItem`（名稱加數值）交給 `plot.CreatePieChart`，打開 `ShowPercent` 就會在標籤上顯示每一塊占幾 %。

```go
package main

import (
	"log"

	"github.com/HazelnutParadise/insyra/plot"
)

func main() {
	chart := plot.CreatePieChart(plot.PieChartConfig{
		Title:       "Sales by channel",
		ShowLabels:  true,
		ShowPercent: true,
	},
		plot.PieItem{Name: "Online", Value: 46},
		plot.PieItem{Name: "Store", Value: 38},
		plot.PieItem{Name: "Wholesale", Value: 16},
	)
	if chart == nil {
		return
	}
	if err := plot.SavePNG(chart, "out/pie.png", false); err != nil {
		log.Fatal(err)
	}
}
```

![各通路銷售占比的環形圓餅圖：線上 46%、門市 38%、批發 16%](../../../assets/posts/plot-charts-in-go-pie.png "plot.CreatePieChart 畫出的圓餅圖")

通路數字是示範資料。百分比是自動算的，不用自己除。`Radius` 可以調環的內外半徑，`RoseType` 可以改成玫瑰圖。

## Golang K 線圖怎麼畫？紅漲綠跌的蠟燭圖

每天一個 `plot.KlinePoint`，填好 `Date`、`Open`、`High`、`Low`、`Close`（日期、開盤、最高、最低、收盤），交給 `plot.CreateKlineChart`。它會自動照日期排序，而且是直接排你傳進去的那個 slice。

```go
package main

import (
	"log"
	"time"

	"github.com/HazelnutParadise/insyra/plot"
)

func day(d int) time.Time {
	return time.Date(2026, time.December, d, 0, 0, 0, 0, time.UTC)
}

func main() {
	// sample prices for one week, not a real stock
	chart := plot.CreateKlineChart(plot.KlineChartConfig{
		Title:      "Sample stock, one week",
		DateFormat: "MM-DD",
	},
		plot.KlinePoint{Date: day(7), Open: 100, High: 104, Low: 99, Close: 103},
		plot.KlinePoint{Date: day(8), Open: 103, High: 106, Low: 101, Close: 102},
		plot.KlinePoint{Date: day(9), Open: 102, High: 103, Low: 96, Close: 97},
		plot.KlinePoint{Date: day(10), Open: 97, High: 101, Low: 95, Close: 100},
		plot.KlinePoint{Date: day(11), Open: 100, High: 108, Low: 100, Close: 107},
	)
	if chart == nil {
		return
	}
	if err := plot.SaveHTML(chart, "out/kline.html"); err != nil {
		log.Fatal(err)
	}
	if err := plot.SavePNG(chart, "out/kline.png", false); err != nil {
		log.Fatal(err)
	}
}
```

![五天示範股價的 K 線圖，上漲紅色、下跌綠色](../../../assets/posts/plot-charts-in-go-kline.png "plot.CreateKlineChart 畫出的 K 線圖")

股價是示範資料，不是真的股票。存出來的 PNG 裡，收盤比開盤高的日子是紅色、比開盤低的是綠色，跟台灣看盤軟體的紅漲綠跌一樣。資料一長，可以打開 `DataZoom: true` 縮放。要真的台股資料，Insyra 的 `datafetch` 套件可以把台股資料直接讀成 `DataTable`，詳細可以看 [Insyra v0.3.6 介紹](/zh-tw/posts/insyra-v0-3-6-huashan/)。

## Go 語言圖表怎麼存成 PNG、HTML？兩個容易踩的坑

`gplot` 用 `gplot.SaveChart`，副檔名決定格式：`.png`、`.jpg`、`.svg`、`.pdf`、`.tif`、`.tex` 都可以。`plot` 則是 `plot.SaveHTML` 存互動網頁、`plot.SavePNG` 存圖片。

兩個坑：

- **`plot.SavePNG` 需要瀏覽器。** 它用電腦上的 Chrome 或 Chromium 算圖；算不出來時，預設會把圖表送到 HazelnutParadise 的線上服務。第三個參數傳 `false`（上面的範例都這樣寫），資料就不會離開你的電腦。
- **畫不出來的圖會是 `nil`。** `Create...` 系列函式都不回傳 error，把 `nil` 圖表拿去存檔會 panic，所以存檔前先檢查。`gplot` 遇到寫不進去的路徑會直接結束程式（除非設了 `insyra.Config.SetDontPanic(true)`），存檔前記得先建好資料夾。

## Go 語言可以用 matplotlib、seaborn 畫圖嗎？

可以。Insyra 的 `py` 套件能從 Go 直接跑 Python，自動建好的環境裡已經有 matplotlib 和 seaborn（以 matplotlib 為基礎的 Python 畫圖套件）。`DataTable` 用 `$v1` 傳過去，在 Python 那邊就是 pandas DataFrame。

```go
package main

import (
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/py"
)

func main() {
	iris, err := insyra.ReadCSV_File("iris.csv", false, true, "utf-8")
	if err != nil {
		log.Fatal(err)
	}

	// $v1 arrives in Python as a pandas DataFrame
	err = py.RunCodef(nil, `
import matplotlib
matplotlib.use("Agg")
import seaborn as sns

df = $v1
ax = sns.violinplot(data=df, x="species", y="petal_length")
ax.figure.savefig("out/violin.png", dpi=100)
`, iris)
	if err != nil {
		log.Fatal(err)
	}
}
```

![從 Go 呼叫 seaborn 畫出的鳶尾花花瓣長度小提琴圖](../../../assets/posts/plot-charts-in-go-violin.png "透過 py 從 Go 呼叫 seaborn 畫的小提琴圖")

Go 這兩個套件都沒有的圖，例如這張小提琴圖，就這樣交給 Python 畫，程式其他部分還是 Go。第一次執行 `py` 時會用 `uv` 建 Python 環境，要等一下。Go 和 Python 怎麼分工，可以看 [Golang Python 比較：資料分析用哪個？](/zh-tw/posts/go-vs-python-for-data-analysis/)。

## Golang 還缺哪種圖表？到 GitHub 開 issue

需要的圖表 `plot`、`gplot` 還沒有，或是 ECharts、matplotlib 常用的設定在 Go 裡找不到，歡迎到 [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) 開 issue，附上一張你想要的圖。回報 bug、許願新功能，或問「這張圖在 Go 裡要怎麼畫」都可以。

[Insyra GitHub](https://github.com/HazelnutParadise/insyra) · [文件](https://hazelnutparadise.github.io/insyra/)（[DataList](https://hazelnutparadise.github.io/insyra/#/DataList)、[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[plot](https://hazelnutparadise.github.io/insyra/#/plot)、[gplot](https://hazelnutparadise.github.io/insyra/#/gplot)、[py](https://hazelnutparadise.github.io/insyra/#/py)）· [官方網站](https://insyra.hazelnut-paradise.com)

第一次用 Insyra？可以從[用 Insyra 在 Go 裡做第一次資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)或 [Go 可以做資料分析嗎？](/zh-tw/posts/can-you-do-data-analysis-in-go/)開始。
