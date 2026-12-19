---
title: "Golang Plotting Library: Draw Charts in Go with Insyra"
description: "Golang charts with Insyra: line, bar, histogram, scatter, box plot, pie and candlestick charts in Go, saved as PNG, SVG, PDF or interactive HTML."
pubDate: 2026-12-19
category: guides
tags: ["charts", "plot", "gplot", "data-visualization", "go-echarts", "gonum", "golang"]
faq: [{"q":"What's the best Golang plotting library?","a":"Pick by where the chart ends up. For a page people open in a browser and hover over, use go-echarts, through Insyra's plot package. For an image file in a report, a README or a PDF, use gonum/plot, through Insyra's gplot package."},{"q":"How do you draw a line chart in Golang?","a":"Put each series in a named DataList and pass them to gplot.CreateLineChart. The list names become the legend, and gplot.SaveChart picks the file format from the extension."},{"q":"How do you make a box plot in Golang?","a":"Call plot.CreateBoxPlot with one BoxPlotSeries that holds one DataList per box, in the same order as XAxis. Each box shows the five-number summary: minimum, first quartile, median, third quartile and maximum."},{"q":"How do you draw a candlestick chart in Golang?","a":"Pass one plot.KlinePoint per day, each with Date, Open, High, Low and Close, to plot.CreateKlineChart. It sorts the points by date for you, in place, so your own slice gets reordered."},{"q":"How do you save a Go chart as PNG, SVG, PDF or HTML?","a":"With gplot, call gplot.SaveChart and the extension picks the format: .png, .jpg, .svg, .pdf, .tif or .tex. With plot, call plot.SaveHTML for the interactive page and plot.SavePNG for an image."},{"q":"Can Go plot with matplotlib or seaborn?","a":"Yes. Insyra's py package runs Python from Go, and its managed environment already includes matplotlib and seaborn (a Python charting library built on matplotlib). A DataTable passed as $v1 arrives in Python as a pandas DataFrame."}]
draft: false
---

Drawing a chart in Go means choosing between two libraries that draw very different things. [go-echarts](https://github.com/go-echarts/go-echarts) turns Apache ECharts, a JavaScript charting library, into interactive HTML pages. [gonum/plot](https://github.com/gonum/plot), the plotting part of Gonum (Go's numeric library), draws static PNG, SVG and PDF files.

[Insyra](https://github.com/HazelnutParadise/insyra), a data analysis library for Golang, wraps both: `plot` for go-echarts and `gplot` for gonum/plot. Charts like line, bar and histogram take Insyra's `DataList` columns directly, so a chart is one call after the analysis. This post draws seven chart types with them, on made-up store sales and the iris flower dataset.

One line installs every Insyra package, including `insyra` for the `DataTable`, `plot` and `gplot` for the charts, and `py` for the Python bridge at the end:

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## What's the best Golang plotting library?

Pick by where the chart ends up. For a page people open in a browser and hover over, use go-echarts, through Insyra's `plot` package. For an image file in a report, a README or a PDF, use gonum/plot, through Insyra's `gplot` package.

| | `plot` (go-echarts) | `gplot` (gonum/plot) |
|---|---|---|
| Output | interactive HTML, or PNG | PNG, JPG, SVG, PDF, TIFF, TeX |
| Chart types | 👑 13, including pie, box plot, candlestick, radar, Sankey | 7: bar, histogram, line, scatter, step, function, heatmap |
| Hover tooltips, legend toggling | 👑 yes, in the browser | no, static image |
| Vector files for print (SVG, PDF) | no | 👑 yes |
| Needs a browser to make a PNG | yes, Chrome or Chromium (or an online renderer) | 👑 no, pure Go |

## How do you draw a chart with gonum/plot by hand in Go?

You build the plot, convert every series into `plotter.XYs` points, create a line for each one, add it to the plot and the legend, then save. Here's a two-line sales chart with only gonum/plot:

```go
package main

import (
	"log"

	"gonum.org/v1/plot"
	"gonum.org/v1/plot/plotter"
	"gonum.org/v1/plot/vg"
)

func main() {
	storeA := []float64{120, 135, 128, 150, 162, 171}
	storeB := []float64{98, 110, 125, 119, 140, 158}

	p := plot.New()
	p.Title.Text = "Monthly sales"
	p.X.Label.Text = "Month"
	p.Y.Label.Text = "Units sold"

	for i, series := range [][]float64{storeA, storeB} {
		pts := make(plotter.XYs, len(series))
		for j, v := range series {
			pts[j].X = float64(j + 1)
			pts[j].Y = v
		}
		line, err := plotter.NewLine(pts)
		if err != nil {
			log.Fatal(err)
		}
		line.Color = plotter.DefaultLineStyle.Color
		if i == 1 {
			line.Dashes = []vg.Length{vg.Points(4), vg.Points(2)}
		}
		p.Add(line)
		p.Legend.Add([]string{"Store A", "Store B"}[i], line)
	}

	if err := p.Save(6*vg.Inch, 4*vg.Inch, "out/before.png"); err != nil {
		log.Fatal(err)
	}
}
```

That's 41 lines, with a loop to turn each `[]float64` into points and a manual dash style so the second line stands out.

## How do you draw a line chart in Golang?

Put each series in a named `DataList` and pass them to `gplot.CreateLineChart`. The list names become the legend, and `gplot.SaveChart` picks the file format from the extension.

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

![Line chart of monthly units sold for Store A and Store B over months 1 to 6, drawn with Insyra gplot](../../../assets/posts/plot-charts-in-go-line.png "Line chart from gplot.CreateLineChart")

The same chart in 24 lines, saved as PNG, SVG and PDF. The sales numbers are sample data made up for this post.

## How do you make an interactive bar chart in Go?

Call `plot.CreateBarChart` with a config and one `DataList` per series, then save it with `plot.SaveHTML` for the interactive page or `plot.SavePNG` for an image:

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

![Grouped bar chart of monthly units sold for Store A and Store B with value labels, drawn with Insyra plot](../../../assets/posts/plot-charts-in-go-bar.png "Bar chart from plot.CreateBarChart, saved with plot.SavePNG")

In `bar.html` you can hover over a bar to read its value and click a legend entry to hide a store. The page loads ECharts from the go-echarts asset site, so it needs an internet connection to display.

## How do you plot a histogram in Golang?

Pass one numeric column to `gplot.CreateHistogram` and set `Bins`. Here it's the petal length of the 150 flowers in the [iris dataset](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv), read straight from CSV:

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

![Histogram of iris petal length in 20 bins, with a tall cluster below 2 cm and a wider spread from 3 to 7 cm](../../../assets/posts/plot-charts-in-go-histogram.png "Histogram from gplot.CreateHistogram")

The gap is what to look at: one species (setosa) has petals under 2 cm, and the other two spread from about 3 to 7 cm. With `Bins` at zero or below, `gplot` uses 10.

## How do you draw a scatter plot in Go?

Group the points by series in a `map[string][][]float64`, each point an `{x, y}` pair, and pass the map to `gplot.CreateScatterPlot`. Each map key becomes one series with its own marker:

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

![Scatter plot of iris petal length against petal width, with setosa, versicolor and virginica as three separate marker groups](../../../assets/posts/plot-charts-in-go-scatter.png "Scatter plot from gplot.CreateScatterPlot")

Setosa sits apart in the corner, while versicolor and virginica overlap a little. Telling those two apart is the job of a classifier, which the [Golang machine learning post](/posts/machine-learning-in-go-with-insyra/) trains on the same data.

## How do you make a box plot in Golang?

Call `plot.CreateBoxPlot` with one `BoxPlotSeries` that holds one `DataList` per box, in the same order as `XAxis`. Each box shows the five-number summary: minimum, first quartile, median, third quartile and maximum.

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

![Box plot of iris sepal length for setosa, versicolor and virginica, with virginica highest](../../../assets/posts/plot-charts-in-go-boxplot.png "Box plot from plot.CreateBoxPlot")

The whiskers run to the minimum and maximum, so outliers aren't drawn as separate dots.

## How do you draw a pie chart in Go?

Pass `plot.PieItem` values (a name and a number each) to `plot.CreatePieChart`. `ShowPercent` adds each slice's share to its label:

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

![Ring-shaped pie chart of sales by channel: Online 46%, Store 38%, Wholesale 16%](../../../assets/posts/plot-charts-in-go-pie.png "Pie chart from plot.CreatePieChart")

The channel numbers are sample data. `Radius` sets the inner and outer radius of the ring, and `RoseType` turns it into a rose chart.

## How do you draw a candlestick chart in Golang?

Pass one `plot.KlinePoint` per day, each with `Date`, `Open`, `High`, `Low` and `Close`, to `plot.CreateKlineChart`. It sorts the points by date for you, in place, so your own slice gets reordered.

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

![Candlestick chart of five days of sample stock prices, rising days in red and falling days in green](../../../assets/posts/plot-charts-in-go-kline.png "Candlestick chart from plot.CreateKlineChart")

The prices are sample data, not a real stock. In the saved PNG, days that close higher than they opened are red and days that close lower are green. `DataZoom: true` turns on ECharts' data zoom for long histories. For real prices, Insyra's `datafetch` package pulls Taiwan market data into a `DataTable`, as covered in the [v0.3.6 release post](/posts/insyra-v0-3-6-huashan/).

## How do you save a Go chart as PNG, SVG, PDF or HTML?

With `gplot`, call `gplot.SaveChart` and the extension picks the format: `.png`, `.jpg`, `.svg`, `.pdf`, `.tif` or `.tex`. With `plot`, call `plot.SaveHTML` for the interactive page and `plot.SavePNG` for an image.

Two things to know before you ship it:

- **`plot.SavePNG` needs a browser.** It renders with a local Chrome or Chromium. If that fails, it sends the chart to HazelnutParadise's online renderer by default. Pass `false` as the third argument, as the examples above do, to keep your data on your machine.
- **A chart that can't be built comes back as `nil`.** No `Create...` function returns an error, and saving a `nil` chart panics, so check for `nil` first. In `gplot`, a file that can't be written ends the program unless `insyra.Config.SetDontPanic(true)` is set, so create the output folder before saving.

## Can Go plot with matplotlib or seaborn?

Yes. Insyra's `py` package runs Python from Go, and its managed environment already includes matplotlib and seaborn (a Python charting library built on matplotlib). A `DataTable` passed as `$v1` arrives in Python as a pandas DataFrame.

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

![Violin plot of iris petal length by species drawn with seaborn, called from Go](../../../assets/posts/plot-charts-in-go-violin.png "seaborn violin plot called from Go through py")

That's how you get a chart type neither Go library has, like this violin plot, and the rest of the program stays in Go. The first `py` call sets up the Python environment with `uv`, so it takes a while once. For more on how to split work between the two languages, see [Golang vs Python for data analysis](/posts/go-vs-python-for-data-analysis/).

## Missing a chart type in Golang? Open an issue

If a chart you need isn't in `plot` or `gplot`, or an option you use in ECharts or matplotlib has no Go equivalent yet, open an issue at [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) with a picture of what you're after. Bug reports, feature requests and "how do I draw this in Go?" questions are all welcome.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataList](https://hazelnutparadise.github.io/insyra/#/DataList), [DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [plot](https://hazelnutparadise.github.io/insyra/#/plot), [gplot](https://hazelnutparadise.github.io/insyra/#/gplot), [py](https://hazelnutparadise.github.io/insyra/#/py)) · [Official site](https://insyra.hazelnut-paradise.com)

New here? Start with [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/) or [Can you do data analysis in Go?](/posts/can-you-do-data-analysis-in-go/).
