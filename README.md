# Machine Learning Notebook Collection

Practical examples for learning classification, regression, and model evaluation with Python and scikit learn.

**[Open the interactive lab](https://abdurrahman04.github.io/Machine-Learning/)**

[![Animated preview of Iris prediction, polynomial fitting, and digit recognition](docs/ml-lab-preview.gif)](https://abdurrahman04.github.io/Machine-Learning/)

The lab lets you replay Iris predictions from three classifiers, compare polynomial degrees on the same data, and inspect handwritten digits the model misclassified.

## Notebook collection

| Notebook | What you’ll practice | Run |
| :--- | :--- | :--- |
| [Introduction to machine learning](What_Is_Machine_Learning.ipynb) | Supervised, unsupervised, and reinforcement learning | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/What_Is_Machine_Learning.ipynb) |
| [Simple linear regression](simple_linear_regressiom_salary_prediction%20.ipynb) | Fit one predictor and measure test error | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/simple_linear_regressiom_salary_prediction%20.ipynb) |
| [Multiple linear regression](Multiple_linear_regressiom_salary_prediction%20.ipynb) | Compare features and inspect model coefficients | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/Multiple_linear_regressiom_salary_prediction%20.ipynb) |
| [Polynomial regression](polynomial_regression.ipynb) | See how curve flexibility affects test error | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/polynomial_regression.ipynb) |
| [Gaussian Naive Bayes](Navie_bayes%20therom.ipynb) | Classify Iris flowers with class probabilities | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/Navie_bayes%20therom.ipynb) |
| [Iris decision tree](decision%20tree%20classfier_for%20_irisdata.ipynb) | Train a classifier and inspect its rules | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/decision%20tree%20classfier_for%20_irisdata.ipynb) |
| [Iris random forest](random_forest_classification_titanicdataset.ipynb) | Evaluate a tree ensemble and inspect feature importance | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/random_forest_classification_titanicdataset.ipynb) |
| [Decision tree with categorical inputs](decison_tree.ipynb) | Encode categorical features inside a training pipeline | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/decison_tree.ipynb) |
| [Handwritten digit recognition](image_analysis_for_dot_data%20.ipynb) | Classify images and inspect errors | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AbdurRahman04/Machine-Learning/blob/main/image_analysis_for_dot_data%20.ipynb) |

## Run the notebooks

In Colab, choose **Runtime → Run all**. The introductory notebook is a reading guide. The coding lessons also run locally with Python, NumPy, pandas, Matplotlib, and scikit learn.

Iris and digit recognition use the built in scikit learn datasets. The polynomial exercise uses the original notebook’s numeric examples, including its curved dataset of 18 points. Salary regression and the mixed feature decision tree use labeled synthetic examples by default. Upload `ml_data_salary.csv`, `mldatafram.csv`, or `position_salaries.csv` in the relevant lesson to use your own data.

The historical filenames are kept for notebook links. The random forest notebook now identifies its dataset as Iris, and the Iris decision tree evaluates the fitted decision tree on a held out split. The lab uses the same fixed splits and model settings as the notebooks.

[Scikit learn Iris dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html) · [Scikit learn digits dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html)
