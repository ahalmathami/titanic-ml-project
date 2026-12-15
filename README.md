<div align="center">

# 🚢 Titanic Survival Prediction

**From raw passenger data to a tested machine learning model.**

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

<img src="images/survival_by_sex_and_class.png" alt="74% of women and 19% of men survived; survival was 63% in first class, 47% in second and 24% in third" width="800">

</div>

## Overview

This project predicts which Titanic passengers survived, using the [Kaggle Titanic dataset](https://www.kaggle.com/c/titanic). It covers data checks, exploration, feature creation, model comparison and evaluation in one notebook: **[titanic_survival.ipynb](titanic_survival.ipynb)**.

## Results

The final model is a Logistic Regression, tested on 179 passengers it had never seen:

| | Accuracy |
| --- | :---: |
| **Logistic Regression** | **82.1%** |
| Simple rule: every woman survives, every man dies | 77.7% |
| Always predicting "died" | 61.5% |

Random Forest, Gradient Boosting and SVM reached almost the same cross-validated accuracy (82–83%), so the simplest model was chosen.

| Predictions | What the model relies on |
| :---: | :---: |
| <img src="images/confusion_matrix.png" alt="Confusion matrix: 97 of 110 deaths and 50 of 69 survivors predicted correctly"> | <img src="images/feature_importance.png" alt="Title and sex are the most important features, followed by family size and age"> |

## Key findings

- **Women survived far more often than men:** 74% compared with 19%.
- **Class mattered:** 63% survived in first class and 24% in third.
- **Small families did better** than people travelling alone or in large groups.
- **Outliers were kept on purpose.** The usual IQR rule would remove 116 passengers with expensive tickets, including almost half of first class, and distort the data.

## Run it yourself

You need Python 3.11 or later. Run these commands in the project folder:

```bash
python -m venv .venv

.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux

pip install -r requirements.txt
jupyter notebook titanic_survival.ipynb
```

Choose **Run → Run All Cells**. The notebook also creates `submission.csv`, ready to upload to Kaggle.

## Project structure

```text
├── titanic_survival.ipynb   The full analysis
├── data/                    Kaggle data files
├── images/                  Charts used in this page
└── requirements.txt
```

## Possible next steps

- Tune the model settings
- Add features such as shared tickets and cabin deck
- Submit to Kaggle and record the score
