---
title: "Golang Machine Learning: scikit-learn-Style Models in Go"
description: "Golang machine learning with Insyra's ml package: decision trees, random forests, linear regression, cross-validation, a scikit-learn check and ONNX export."
pubDate: 2026-12-16
category: guides
tags: ["machine-learning", "ml", "scikit-learn", "random-forest", "decision-tree", "golang", "onnx"]
faq: [{"q":"How do you do machine learning in Golang?","a":"Load your data into a DataTable, pass the feature columns and the target column to a Fit function in Insyra's ml package, and call Predict on new rows. Insyra's README says ml runs with no Python runtime and no cgo (Go's way of calling C code), and that every estimator is verified against scikit-learn, R or statsmodels."},{"q":"How do you train a random forest in Golang?","a":"Call ml.FitRandomForestClassifier with a RandomForestOptions. Each tree grows on a bootstrap sample of the rows and looks at a random subset of the columns at every split, and the forest averages the trees' class probabilities. Fix Seed and the same data always gives the same forest."},{"q":"How do you run linear regression in Golang?","a":"Call ml.FitLinearRegression with the feature table and a numeric target, for example iris petal width predicted from sepal length, sepal width and petal length. The fitted *ml.LinearModel keeps the full statistics result in Result, so you get coefficients, p-values and R² along with predictions."},{"q":"How do you cross-validate a model in Go?","a":"ml.CrossValidate fits an Estimator once per fold and returns every fold's score plus the mean. ml.GridSearch runs that for a list of candidates on identical folds and refits the winner on all the rows. An Estimator is a name plus a Fit function, so each setting you want to try is a closure."},{"q":"Does Go machine learning with Insyra match scikit-learn?","a":"Yes, on this test: trained on the same 120 iris flowers with depth 3, scikit-learn's DecisionTreeClassifier and Insyra's ml.FitDecisionTreeClassifier with ExactSplits make the same prediction for all 30 test flowers, and both score 0.9000 accuracy."},{"q":"How do you export a Go machine learning model to ONNX?","a":"Call ml.ExportONNX with any io.Writer and the fitted model. ONNX is an open file format for machine learning models, so a random forest trained in Go can be loaded by onnxruntime (the ONNX runtime) from other languages. The exporter writes the file itself, with no C dependency."}]
draft: false
---

The usual way to put a model behind a Go service is to train it in Python, then carry it across. With [Insyra](https://github.com/HazelnutParadise/insyra), a data analysis library for Golang, the training happens in Go too. Its `ml` package fits scikit-learn-style models (scikit-learn is the usual Python library for classic machine learning), scores them, cross-validates them and exports them to ONNX.

This post trains a decision tree, a random forest, a linear regression and a scaled k-nearest-neighbors model on the iris dataset, then checks the tree against scikit-learn itself.

One line installs every Insyra package, including `insyra` for the `DataTable`, `ml` for the models, `preprocess` for scaling and `py` for the Python check at the end:

```bash
go get github.com/HazelnutParadise/insyra/allpkgs
```

## How do you do machine learning in Golang?

Load your data into a `DataTable`, pass the feature columns and the target column to a `Fit` function in Insyra's `ml` package, and call `Predict` on new rows. Insyra's README says `ml` runs with no Python runtime and no cgo (Go's way of calling C code), and that every estimator is verified against scikit-learn, R or statsmodels.

Every model follows one small protocol: `Features()` names the columns it was trained on, and `Predict` takes a `DataTable` and binds columns by name, so a test table with the columns in a different order still works. For neural networks there's a separate package, `nn`.

## Which Golang machine learning library works like scikit-learn?

Insyra's `ml` maps almost one to one onto the scikit-learn calls you already know:

| scikit-learn | Insyra `ml` |
|---|---|
| `DecisionTreeClassifier` | `ml.FitDecisionTreeClassifier` |
| `RandomForestClassifier` | `ml.FitRandomForestClassifier` |
| `GradientBoostingClassifier` | `ml.FitGradientBoostingClassifier` (binary only) |
| `LinearRegression`, `Ridge`, `Lasso` | `ml.FitLinearRegression`, `ml.FitRidgeRegression`, `ml.FitLassoRegression` |
| `LogisticRegression` | `ml.FitLogisticRegression` |
| `KNeighborsClassifier`, `KMeans`, `PCA` | `ml.FitKNNClassifier`, `ml.FitKMeans`, `ml.FitPCA` |
| `cross_validate`, `GridSearchCV` | `ml.CrossValidate`, `ml.GridSearch` |
| `Pipeline`, `StandardScaler` | `ml.NewPipeline`, `preprocess.NewStandardScaler` |
| `model.score` | `ml.Score` with a metric you name |

One habit to unlearn: scikit-learn's `score` picks a metric for you, while `ml.Score` makes you pass one (`ml.AccuracyMetric{}`, `ml.F1Metric{}`, `ml.RMSEMetric{}`, `ml.R2Metric{}` and more), so the call site always says what the number means.

## How do you load and split a dataset for machine learning in Go?

Read the CSV with `insyra.ReadCSV_File`, hold some rows back for testing, and split each table into features and target. The examples use the classic [iris dataset](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv): 150 flowers, 50 each of three species (setosa, versicolor, virginica), with four measurements in centimeters. Every fifth flower goes to the test set, which gives 120 training rows and 30 test rows, 10 per species.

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

Every program below is the same file with this `loadIris` function pasted at the bottom.

## How do you train a decision tree classifier in Golang?

Call `ml.FitDecisionTreeClassifier` with the training features, the labels and a `DecisionTreeOptions`, then score it on the test rows with `ml.Score`. `ExactSplits: true` switches on scikit-learn's CART split search, which tries every midpoint between neighboring values. The default is a cheaper histogram search with at most 32 candidate cut points per column.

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

A three-level tree gets 27 of the 30 test flowers right (0.9000). The importances show it only ever splits on the petals: sepal length and width contribute nothing.

## How do you train a random forest in Golang?

Call `ml.FitRandomForestClassifier` with a `RandomForestOptions`. Each tree grows on a bootstrap sample of the rows and looks at a random subset of the columns at every split, and the forest averages the trees' class probabilities. Fix `Seed` and the same data always gives the same forest.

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

The forest gets 26 of 30 (0.8667), one flower fewer than the single tree. On 30 test rows one flower is worth 3.3 points, so a single split can't tell you which model is better. For a fairer comparison, use cross-validation, two sections down. The forest spreads its importance over all four measurements. `PredictProba` gives one column per species, and for that test flower the forest puts the whole probability on virginica.

For more than two classes, use the random forest: in v0.3.6 the gradient boosting classifier is binary only and refuses a three-species target.

## How do you run linear regression in Golang?

Call `ml.FitLinearRegression` with the feature table and a numeric target, for example iris petal width predicted from sepal length, sepal width and petal length. The fitted `*ml.LinearModel` keeps the full statistics result in `Result`, so you get coefficients, p-values and R² along with predictions.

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

Each extra centimeter of petal length adds about 0.52 cm of petal width when the sepals are held fixed. On the 30 test flowers the typical error (RMSE) is 0.22 cm, and the model explains 92% of the variance in petal width (test R² 0.9199). The same `Result` type comes from Insyra's `stats.LinearRegression` if you only need the statistics and not the `Model` interface.

## How do you cross-validate and grid search a model in Go?

`ml.CrossValidate` fits an `Estimator` once per fold and returns every fold's score plus the mean. `ml.GridSearch` runs that for a list of candidates on identical folds and refits the winner on all the rows. An `Estimator` is a name plus a `Fit` function, so each setting you want to try is a closure.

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

A one-level tree can only separate setosa from the rest (0.6667). From depth 2 on, the mean accuracy stays at 0.9750, and `GridSearch` keeps the earliest of tied candidates, so the simplest tree wins. Put the simplest setting first in the list and ties resolve toward it.

## How do you scale features in a Go machine learning pipeline?

Wrap the scaler in an `ml.Step` and pass it to `ml.NewPipeline` with the model. Scaling matters for k-nearest neighbors, which compares flowers by distance, so a column measured in bigger numbers would otherwise dominate. The pipeline refits the scaler on each training set, so a cross-validation fold never sees its held-out rows during scaling.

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

The fitted pipeline is an ordinary `Model`: `Predict`, `ml.Score` and `ml.CrossValidate` all take it.

## Do Go machine learning results match scikit-learn? Check with Python from Go

Yes, on this test: trained on the same 120 iris flowers with depth 3, scikit-learn's DecisionTreeClassifier and Insyra's ml.FitDecisionTreeClassifier with ExactSplits make the same prediction for all 30 test flowers, and both score 0.9000 accuracy.

Insyra's `py` package runs Python from Go and sets up the environment for you, with pandas (Python's table library) and scikit-learn included. The program below trains scikit-learn's `DecisionTreeClassifier(max_depth=3)` on the same split and compares every prediction with the Insyra tree from earlier:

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

The first `py` call creates a managed Python environment with `uv`, so it takes a while once.

The same bridge works the other way when a model you need only exists in Python: call it through `py` and keep the rest of the program in Go. For a wider look at the two languages, see [Golang vs Python for data analysis](/posts/go-vs-python-for-data-analysis/).

## How do you export a Go machine learning model to ONNX?

Call `ml.ExportONNX` with any `io.Writer` and the fitted model. ONNX is an open file format for machine learning models, so a random forest trained in Go can be loaded by onnxruntime (the ONNX runtime) from other languages. The exporter writes the file itself, with no C dependency.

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

Linear, ridge, lasso and logistic models, decision trees, random forests, gradient boosting and pipelines with Insyra's scalers and encoders (default settings) all export. KNN, KMeans, PCA and the polynomial, exponential and logarithmic regressions don't, and `ExportONNX` returns an error for them before writing anything.

## Missing a machine learning feature in Golang? Open an issue

If a model you rely on in scikit-learn isn't in `ml` yet, or a result doesn't match what scikit-learn gives you, open an issue at [https://github.com/HazelnutParadise/insyra/issues](https://github.com/HazelnutParadise/insyra/issues) with the data and settings you used. Bug reports, feature requests and "how do I do this in Go?" questions are all welcome.

[Insyra on GitHub](https://github.com/HazelnutParadise/insyra) · [Docs](https://hazelnutparadise.github.io/insyra/) ([DataList](https://hazelnutparadise.github.io/insyra/#/DataList), [DataTable](https://hazelnutparadise.github.io/insyra/#/DataTable), [ml](https://hazelnutparadise.github.io/insyra/#/ml), [preprocess](https://hazelnutparadise.github.io/insyra/#/preprocess), [py](https://hazelnutparadise.github.io/insyra/#/py)) · [Official site](https://insyra.hazelnut-paradise.com)

New here? Start with [your first data analysis in Go with Insyra](/posts/first-data-analysis-in-go-with-insyra/) or [Can you do data analysis in Go?](/posts/can-you-do-data-analysis-in-go/).
