![Notebook library — 14 experiments](./cover.svg)

Start with the [Iris decision tree](Iris%20DT%20Classifier.ipynb) for an offline example. To compare classifiers on the same data, run [Naive Bayes](Naive_Bayes.ipynb) and [the random forest](RF%20with%20titanic.ipynb) on the Titanic passenger list. Both use the same 80/20 split and random seed.

| Topic | Notebooks |
| :--- | :--- |
| Decision trees and ensembles | [Decision Tree Classifier](Decision_Tree_Classifier.ipynb) · [Iris DT Classifier](Iris%20DT%20Classifier.ipynb) · [RF with titanic](RF%20with%20titanic.ipynb) |
| Nearest neighbours | [KNN2](KNN2.ipynb) · [KNN finance](KNN_finance.ipynb) · [KNNdiabetes](KNNdiabetes.ipynb) · [Knn(Nearest Number)](Knn(Nearest_Number).ipynb) |
| Regression | [Diabetes Linear Regression](Diabetes%20Linear%20Regression.ipynb) · [Regression1](Regression1.ipynb) · [Regression2](Regression2.ipynb) · [Regression3](Regression3.ipynb) |
| Clustering | [K means](K_means.ipynb) |
| Probability | [Naive Bayes](Naive_Bayes.ipynb) |
| Apple dataset | [Apple](Apple.ipynb) |

## Opening these in Colab

Open [Google Colab](https://colab.research.google.com/), choose **File → Open notebook → GitHub** and search for `Mukilan029/GoogleColab`. Select a notebook and save a copy before editing.

The two Titanic exercises and the loan example fetch CSV files from GitHub. The other notebooks use built-in datasets or small examples defined in code.

## Run locally

Install the notebook dependencies with `python -m pip install jupyterlab pandas numpy matplotlib scikit-learn`. Run `jupyter lab`, open an exercise and choose **Restart Kernel and Run All Cells**. Each notebook starts with its own imports.
