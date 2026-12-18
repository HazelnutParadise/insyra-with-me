---
title: "Golang 機器學習教學：決策樹、隨機森林、線性迴歸的 8 個範例"
description: "用 Go 語言做機器學習：Insyra 的 ml 套件訓練決策樹、隨機森林、線性迴歸，做交叉驗證、跟 scikit-learn 對答案，再匯出 ONNX。"
pubDate: 2026-12-16
category: guides
tags: ["machine-learning", "ml", "scikit-learn", "random-forest", "decision-tree", "golang", "onnx"]
faq: [{"q":"Go 語言可以做機器學習嗎？","a":"可以。Insyra 的 ml 套件就是照 scikit-learn 的習慣設計的：資料放進 DataTable，把特徵欄和答案欄交給 Fit 開頭的函式，訓練好的模型用 Predict 預測新資料。Insyra 的 README 寫明 ml 不需要 Python，也不用 cgo（Go 呼叫 C 程式的機制），每個模型都跟 scikit-learn、R 或 statsmodels 對過結果。"},{"q":"Golang 隨機森林怎麼寫？","a":"呼叫 ml.FitRandomForestClassifier。隨機森林是一次種很多棵決策樹：每棵樹用抽樣過的資料訓練，每次分岔只看隨機挑的幾個欄位，最後把所有樹的機率平均起來決定答案。Seed 固定，同樣的資料就會得到同樣的森林。"},{"q":"Go 語言線性迴歸怎麼做？","a":"呼叫 ml.FitLinearRegression，給它特徵表和一個數值答案，例如用花萼長、花萼寬、花瓣長來預測鳶尾花的花瓣寬。訓練好的 *ml.LinearModel 把完整的統計結果放在 Result，係數、p 值、R² 都拿得到。"},{"q":"Golang 交叉驗證怎麼做？","a":"用 ml.CrossValidate 做 k-fold 交叉驗證：資料切成 k 份（例如 5 份），輪流拿 1 份當測試、其他份訓練，回傳每一份的分數和平均。ml.GridSearch 則是把好幾組設定放在同樣切好的資料上比，挑出最好的再用全部資料重新訓練，就是 scikit-learn 的 GridSearchCV。"},{"q":"Go 語言訓練的模型跟 scikit-learn 一樣嗎？","a":"在鳶尾花的測試裡一樣：同樣 120 朵訓練花、深度 3，scikit-learn 的 DecisionTreeClassifier 和 Insyra 的 ml.FitDecisionTreeClassifier（開 ExactSplits）對 30 朵測試花的預測全部相同，準確率都是 0.9000。"},{"q":"Golang 模型怎麼匯出 ONNX？","a":"呼叫 ml.ExportONNX，給它一個 io.Writer 和訓練好的模型。ONNX 是機器學習模型的開放檔案格式，Go 訓練出來的模型存成 ONNX 後，其他語言可以用 onnxruntime 載入。匯出過程不需要任何 C 函式庫。"}]
draft: false
---

講到機器學習，大家第一個想到的是 Python 的 scikit-learn。可是如果你的服務本來就是 Go 寫的，訓練模型也可以留在 Go 裡。這篇用 [Insyra](https://github.com/HazelnutParadise/insyra)（Go 語言的資料分析套件）的 `ml` 套件，拿鳶尾花資料集跑 8 個範例：切資料、決策樹、隨機森林、線性迴歸、交叉驗證、標準化加 KNN、跟 scikit-learn 對答案、匯出 ONNX。

先裝好 Insyra。一行就把所有子套件裝好，這篇用到的 `ml`、`preprocess`、`py` 都包含在內：

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## Go 語言可以做機器學習嗎？有像 scikit-learn 的套件嗎？

可以。Insyra 的 `ml` 套件就是照 scikit-learn 的習慣設計的：資料放進 `DataTable`，把特徵欄和答案欄交給 `Fit` 開頭的函式，訓練好的模型用 `Predict` 預測新資料。Insyra 的 README 寫明 `ml` 不需要 Python，也不用 cgo（Go 呼叫 C 程式的機制），每個模型都跟 scikit-learn、R 或 statsmodels 對過結果。

從 scikit-learn 過來的人，可以直接對照這張表：

| scikit-learn | Insyra `ml` |
|---|---|
| `DecisionTreeClassifier` 決策樹 | `ml.FitDecisionTreeClassifier` |
| `RandomForestClassifier` 隨機森林 | `ml.FitRandomForestClassifier` |
| `LinearRegression` 線性迴歸 | `ml.FitLinearRegression` |
| `LogisticRegression` 邏輯迴歸 | `ml.FitLogisticRegression` |
| `KNeighborsClassifier` KNN | `ml.FitKNNClassifier` |
| `cross_validate`、`GridSearchCV` | `ml.CrossValidate`、`ml.GridSearch` |
| `Pipeline`、`StandardScaler` | `ml.NewPipeline`、`preprocess.NewStandardScaler` |

要做神經網路的話，Insyra 另外有 `nn` 套件，這篇先專心看傳統機器學習。

## Golang 機器學習怎麼準備資料？鳶尾花資料集切訓練集、測試集

用 `insyra.ReadCSV_File` 讀進 CSV，留一部分資料當測試集，再把每張表拆成特徵和答案。這裡用的是經典的[鳶尾花（iris）資料集](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv)：150 朵花、3 個品種各 50 朵，每朵量了花萼長、花萼寬、花瓣長、花瓣寬 4 個數字（公分）。

切法很簡單：每 5 朵抽 1 朵當測試集，所以訓練集 120 朵、測試集 30 朵，每個品種各 10 朵。

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
)

func main() {
	trainX, trainY, testX, testY := loadIris()
	r, c := trainX.Size()
	fmt.Println("train:", r, "rows,", c, "features")
	r, c = testX.Size()
	fmt.Println("test: ", r, "rows,", c, "features")
	fmt.Println("labels:", trainY.Len(), testY.Len())
	trainX.ShowHead(3)
}

// loadIris reads iris.csv and holds out every 5th flower for testing:
// 120 rows to train on, 30 rows (10 per species) to test on.
func loadIris() (trainX *insyra.DataTable, trainY *insyra.DataList, testX *insyra.DataTable, testY *insyra.DataList) {
	iris, err := insyra.ReadCSV_File("iris.csv", false, true, "utf-8")
	if err != nil {
		log.Fatal(err)
	}
	var trainRows, testRows []int
	for i := 0; i < iris.NumRows(); i++ {
		if i%5 == 4 {
			testRows = append(testRows, i)
		} else {
			trainRows = append(trainRows, i)
		}
	}
	train := iris.Clone().DropRowsByIndex(testRows...)
	test := iris.Clone().DropRowsByIndex(trainRows...)

	trainY = train.GetColByName("species")
	testY = test.GetColByName("species")
	trainX = train.DropColsByName("species")
	testX = test.DropColsByName("species")
	return trainX, trainY, testX, testY
}
```

```text
train: 120 rows, 4 features
test:  30 rows, 4 features
labels: 120 30
DataTable (120 rows x 4 columns) [showing rows 0 to 2]
================================================================================
 stat (selected range): A(mean=4.90, range=[4.70, 5.10]) B(mean=3.23, range=[3.00, 3.50]) C(mean=1.37, range=[1.30, 1.40]) 
--------------------------------------------------------------------------------
RowNames   A(sepal_length)  B(sepal_width)  C(petal_length)  D(petal_width) 
---------- ---------------- --------------- ---------------- ---------------
0:                     5.1             3.5              1.4             0.2 
1:                     4.9               3              1.4             0.2 
2:                     4.7             3.2              1.3             0.2
```

後面每個範例都是同一個檔案，最下面貼上這個 `loadIris` 函式就能跑。

## Go 語言決策樹怎麼訓練？分類模型和特徵重要性一次看

呼叫 `ml.FitDecisionTreeClassifier`，給它訓練集的特徵、答案和 `DecisionTreeOptions`，再用 `ml.Score` 在測試集上算準確率。決策樹就是一連串「花瓣長度大於某個值嗎？」的是非題，一路問到底就得到品種。

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/ml"
)

func main() {
	trainX, trainY, testX, testY := loadIris()

	tree, err := ml.FitDecisionTreeClassifier(trainX, trainY, ml.DecisionTreeOptions{
		MaxDepth:    3,
		ExactSplits: true, // scikit-learn's CART split search
	})
	if err != nil {
		log.Fatal(err)
	}

	acc, err := ml.Score(tree, testX, testY, ml.AccuracyMetric{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("test accuracy: %.4f\n", acc.Score)

	pred, err := tree.Predict(testX)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("first 3 predictions:", pred.Get(0), pred.Get(10), pred.Get(20))

	for i, name := range tree.Features() {
		fmt.Printf("%-13s importance %.3f\n", name, tree.FeatureImportances()[i])
	}
}
```

```text
test accuracy: 0.9000
first 3 predictions: setosa versicolor virginica
sepal_length  importance 0.000
sepal_width   importance 0.000
petal_length  importance 0.538
petal_width   importance 0.462
```

三層的決策樹在 30 朵測試花裡答對 27 朵，準確率 0.9000。特徵重要性告訴你它只看花瓣：花萼的兩個欄位重要性都是 0。

`ExactSplits: true` 會像 scikit-learn 一樣，把每兩個相鄰數值的中點都試一遍。不開的話，預設是每個欄位最多 32 個候選切點的直方圖切法，比較省計算。

## Golang 隨機森林怎麼寫？跟決策樹差在哪？

呼叫 `ml.FitRandomForestClassifier`。隨機森林是一次種很多棵決策樹：每棵樹用抽樣過的資料訓練，每次分岔只看隨機挑的幾個欄位，最後把所有樹的機率平均起來決定答案。`Seed` 固定，同樣的資料就會得到同樣的森林。

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/ml"
)

func main() {
	trainX, trainY, testX, testY := loadIris()

	seed := int64(42)
	forest, err := ml.FitRandomForestClassifier(trainX, trainY, ml.RandomForestOptions{
		Trees: 200,
		Seed:  &seed,
	})
	if err != nil {
		log.Fatal(err)
	}

	acc, err := ml.Score(forest, testX, testY, ml.AccuracyMetric{})
	if err != nil {
		log.Fatal(err)
	}
	f1, err := ml.Score(forest, testX, testY, ml.F1Metric{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("accuracy %.4f, macro F1 %.4f\n", acc.Score, f1.Score)

	for i, name := range forest.Features() {
		fmt.Printf("%-13s importance %.3f\n", name, forest.FeatureImportances()[i])
	}

	proba, err := forest.PredictProba(testX.Clone().SliceRows(20, 21))
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("classes:", forest.Classes().Data())
	proba.Show()
}
```

```text
accuracy 0.8667, macro F1 0.8704
sepal_length  importance 0.112
sepal_width   importance 0.040
petal_length  importance 0.450
petal_width   importance 0.398
classes: [setosa versicolor virginica]
DataTable (1 rows x 3 columns)
================================================================================
 stat: A(mean=0.00, range=[0.00, 0.00]) B(mean=0.00, range=[0.00, 0.00]) C(mean=1.00, range=[1.00, 1.00]) 
--------------------------------------------------------------------------------
RowNames   A(setosa)  B(versicolor)  C(virginica) 
---------- ---------- -------------- -------------
0:                 0              0             1
```

200 棵樹的森林答對 26 朵（0.8667），比單一棵決策樹少對 1 朵。測試集只有 30 朵，1 朵就是 3.3 個百分點，只看一次切分分不出誰比較好，要比的話，看後面的交叉驗證就好。

另外兩個差別：森林的特徵重要性分散到 4 個欄位，花萼也有分到一點；`PredictProba` 會給每個品種一個機率，這朵測試花的機率全部落在 virginica。

品種有 3 種以上時要用隨機森林：v0.3.6 的梯度提升（gradient boosting）分類器只支援二元分類，3 個品種會直接回錯誤。

## Go 語言線性迴歸怎麼做？係數、p 值、R² 怎麼看

呼叫 `ml.FitLinearRegression`，給它特徵表和一個數值答案，例如用花萼長、花萼寬、花瓣長來預測鳶尾花的花瓣寬。訓練好的 `*ml.LinearModel` 把完整的統計結果放在 `Result`，係數、p 值、R² 都拿得到。

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/ml"
)

func main() {
	trainX, _, testX, _ := loadIris()

	// Predict petal width from the other three measurements.
	trainY := trainX.GetColByName("petal_width")
	testY := testX.GetColByName("petal_width")
	trainX = trainX.Clone().DropColsByName("petal_width")
	testX = testX.Clone().DropColsByName("petal_width")

	model, err := ml.FitLinearRegression(trainX, trainY)
	if err != nil {
		log.Fatal(err)
	}
	lm := model.(*ml.LinearModel)
	fmt.Printf("intercept %.4f\n", lm.Result.Coefficients[0])
	for i, name := range lm.Features() {
		fmt.Printf("%-13s %.4f (p = %.4f)\n", name, lm.Result.Coefficients[i+1], lm.Result.PValues[i+1])
	}
	fmt.Printf("train R² %.4f\n", lm.Result.RSquared)

	rmse, err := ml.Score(model, testX, testY, ml.RMSEMetric{})
	if err != nil {
		log.Fatal(err)
	}
	r2, err := ml.Score(model, testX, testY, ml.R2Metric{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("test RMSE %.4f, test R² %.4f\n", rmse.Score, r2.Score)
}
```

```text
intercept -0.1054
sepal_length  -0.2151 (p = 0.0000)
sepal_width   0.1999 (p = 0.0002)
petal_length  0.5203 (p = 0.0000)
train R² 0.9421
test RMSE 0.2195, test R² 0.9199
```

怎麼看：

- **係數**：花萼不變時，花瓣每長 1 公分，花瓣寬大約多 0.52 公分。
- **p 值**：3 個特徵的 p 值都小於 0.001，代表這些關係不太可能只是巧合。
- **R²**：模型能解釋測試集花瓣寬 92% 的變異（0.9199），預測誤差（RMSE）大約 0.22 公分。

只要統計結果、不需要 `Predict` 的話，Insyra 的 `stats.LinearRegression` 回傳的是同一種結果。

## Golang 交叉驗證怎麼做？用網格搜尋挑決策樹深度

用 `ml.CrossValidate` 做 k-fold 交叉驗證：資料切成 k 份（例如 5 份），輪流拿 1 份當測試、其他份訓練，回傳每一份的分數和平均。`ml.GridSearch` 則是把好幾組設定放在同樣切好的資料上比，挑出最好的再用全部資料重新訓練，就是 scikit-learn 的 `GridSearchCV`。

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/ml"
)

func treeWithDepth(depth int) ml.Estimator {
	return ml.Estimator{
		Name: fmt.Sprintf("tree depth %d", depth),
		Fit: func(x *insyra.DataTable, y *insyra.DataList) (ml.Model, error) {
			return ml.FitDecisionTreeClassifier(x, y, ml.DecisionTreeOptions{MaxDepth: depth})
		},
	}
}

func main() {
	trainX, trainY, _, _ := loadIris()
	seed := insyra.SamplingOptions{UseSeed: true, Seed: 42}

	cv, err := ml.CrossValidate(trainX, trainY, treeWithDepth(3), 5, ml.AccuracyMetric{}, seed)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("5-fold accuracy: %.4f\n", cv.Scores)
	fmt.Printf("mean: %.4f\n", cv.Mean)

	grid, err := ml.GridSearch(trainX, trainY, []ml.Estimator{
		treeWithDepth(1), treeWithDepth(2), treeWithDepth(3), treeWithDepth(4),
	}, 5, ml.AccuracyMetric{}, seed)
	if err != nil {
		log.Fatal(err)
	}
	for i, r := range grid.Results {
		fmt.Printf("depth %d: mean accuracy %.4f\n", i+1, r.Mean)
	}
	fmt.Println("best:", grid.BestName)
}
```

```text
5-fold accuracy: [0.9583 0.9167 1.0000 1.0000 1.0000]
mean: 0.9750
depth 1: mean accuracy 0.6667
depth 2: mean accuracy 0.9750
depth 3: mean accuracy 0.9750
depth 4: mean accuracy 0.9750
best: tree depth 2
```

深度 1 的樹只能把 setosa 分出來，平均準確率 0.6667。深度 2 以後都是 0.9750，平手時 `GridSearch` 留下排在前面的那個，所以選了最簡單的深度 2。把最簡單的設定放在清單最前面，平手時就會選它，比較不容易過度配適。

## KNN 為什麼要先標準化？Go 語言 pipeline 怎麼寫

KNN 是用「距離」找最像的幾朵花，數字比較大的欄位會主導距離，所以要先標準化，把每個欄位調成平均 0、標準差 1。在 Insyra 裡，把 scaler 包成 `ml.Step`，跟模型一起交給 `ml.NewPipeline`：

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/ml"
	"github.com/HazelnutParadise/insyra/preprocess"
)

func main() {
	trainX, trainY, testX, testY := loadIris()

	knn := ml.NewPipeline([]ml.Step{{
		Name: "standardize",
		Fit: func(x *insyra.DataTable, _ *insyra.DataList) (ml.Transformer, error) {
			scaler := preprocess.NewStandardScaler()
			if err := scaler.Fit(x,
				insyra.Name("sepal_length"), insyra.Name("sepal_width"),
				insyra.Name("petal_length"), insyra.Name("petal_width"),
			); err != nil {
				return nil, err
			}
			return scaler, nil
		},
	}}, ml.Estimator{
		Name: "knn",
		Fit: func(x *insyra.DataTable, y *insyra.DataList) (ml.Model, error) {
			return ml.FitKNNClassifier(x, y, 5)
		},
	})

	model, err := knn.Fit(trainX, trainY)
	if err != nil {
		log.Fatal(err)
	}
	acc, err := ml.Score(model, testX, testY, ml.AccuracyMetric{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("scaled 5-NN test accuracy: %.4f\n", acc.Score)

	cv, err := ml.CrossValidate(trainX, trainY, knn, 5, ml.AccuracyMetric{},
		insyra.SamplingOptions{UseSeed: true, Seed: 42})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("5-fold mean accuracy: %.4f\n", cv.Mean)
}
```

```text
scaled 5-NN test accuracy: 0.9333
5-fold mean accuracy: 0.9500
```

pipeline 每次訓練都會重新 fit 一次 scaler，交叉驗證時測試那一份的資料不會先被 scaler 看到，不會有資料洩漏。訓練好的 pipeline 就是一般的模型，`Predict`、`ml.Score`、`ml.CrossValidate` 都能直接用。

## Go 語言訓練的模型跟 scikit-learn 一樣嗎？直接呼叫 Python 對答案

在鳶尾花的測試裡一樣：同樣 120 朵訓練花、深度 3，scikit-learn 的 DecisionTreeClassifier 和 Insyra 的 ml.FitDecisionTreeClassifier（開 ExactSplits）對 30 朵測試花的預測全部相同，準確率都是 0.9000。

對答案不用離開 Go。Insyra 的 `py` 套件可以從 Go 直接跑 Python，環境會自動建好，pandas 和 scikit-learn 都已經裝在裡面：

```go
package main

import (
	"fmt"
	"log"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/ml"
	"github.com/HazelnutParadise/insyra/py"
)

func main() {
	trainX, trainY, testX, _ := loadIris()

	tree, err := ml.FitDecisionTreeClassifier(trainX, trainY, ml.DecisionTreeOptions{
		MaxDepth:    3,
		ExactSplits: true,
	})
	if err != nil {
		log.Fatal(err)
	}
	pred, err := tree.Predict(testX)
	if err != nil {
		log.Fatal(err)
	}

	var sk struct {
		Pred     []string `json:"pred"`
		Accuracy float64  `json:"accuracy"`
	}
	err = py.RunCodef(&sk, `
import pandas as pd
from sklearn.tree import DecisionTreeClassifier

iris = pd.read_csv("iris.csv")
test = iris.iloc[4::5]
train = iris.drop(test.index)
cols = ["sepal_length", "sepal_width", "petal_length", "petal_width"]

clf = DecisionTreeClassifier(max_depth=3, random_state=0)
clf.fit(train[cols], train["species"])
insyra.Return({
    "pred": clf.predict(test[cols]).tolist(),
    "accuracy": clf.score(test[cols], test["species"]),
})
`)
	if err != nil {
		log.Fatal(err)
	}

	same := 0
	for i, p := range sk.Pred {
		if pred.Get(i) == p {
			same++
		}
	}
	fmt.Printf("scikit-learn accuracy: %.4f\n", sk.Accuracy)
	fmt.Printf("same prediction on %d of %d test flowers\n", same, len(sk.Pred))
}
```

```text
scikit-learn accuracy: 0.9000
same prediction on 30 of 30 test flowers
```

第一次執行 `py` 時會用 `uv` 建 Python 環境，要等一下。反過來也一樣：需要的模型只有 Python 有，就用 `py` 呼叫，其他部分繼續用 Go 寫。Go 和 Python 怎麼分工，可以看 [Golang Python 比較：資料分析用哪個？](/zh-tw/posts/go-vs-python-for-data-analysis/)。

## Golang 模型怎麼匯出 ONNX？

呼叫 `ml.ExportONNX`，給它一個 `io.Writer` 和訓練好的模型。ONNX 是機器學習模型的開放檔案格式，Go 訓練出來的模型存成 ONNX 後，其他語言可以用 onnxruntime 載入。匯出過程不需要任何 C 函式庫。

```go
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/HazelnutParadise/insyra"
	"github.com/HazelnutParadise/insyra/ml"
)

func main() {
	trainX, trainY, _, _ := loadIris()

	seed := int64(42)
	forest, err := ml.FitRandomForestClassifier(trainX, trainY, ml.RandomForestOptions{
		Trees: 200,
		Seed:  &seed,
	})
	if err != nil {
		log.Fatal(err)
	}

	f, err := os.Create("iris_forest.onnx")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()
	if err := ml.ExportONNX(f, forest); err != nil {
		log.Fatal(err)
	}
	fmt.Println("wrote iris_forest.onnx")
}
```

```text
wrote iris_forest.onnx
```

能匯出的有線性、Ridge、Lasso、邏輯迴歸、決策樹、隨機森林、梯度提升，還有包含 Insyra scaler、encoder（預設設定）的 pipeline。KNN、KMeans、PCA 和多項式、指數、對數迴歸不能匯出，`ExportONNX` 會在寫檔之前就回傳錯誤。

## Golang 機器學習還缺什麼功能？到 GitHub 開 issue

你在 scikit-learn 常用的模型 `ml` 還沒有，或是結果跟 scikit-learn 對不上，歡迎到 [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) 開 issue，附上你用的資料和參數。回報 bug、許願新功能，或問「這個在 Go 裡要怎麼做」都可以。

[Insyra GitHub](https://github.com/HazelnutParadise/insyra) · [文件](https://hazelnutparadise.github.io/insyra/)（[DataList](https://hazelnutparadise.github.io/insyra/#/DataList)、[DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable)、[ml](https://hazelnutparadise.github.io/insyra/#/ml)、[preprocess](https://hazelnutparadise.github.io/insyra/#/preprocess)、[py](https://hazelnutparadise.github.io/insyra/#/py)）· [官方網站](https://insyra.hazelnut-paradise.com)

第一次用 Insyra？可以從[用 Insyra 在 Go 裡做第一次資料分析](/zh-tw/posts/first-data-analysis-in-go-with-insyra/)或 [Go 可以做資料分析嗎？](/zh-tw/posts/can-you-do-data-analysis-in-go/)開始。
