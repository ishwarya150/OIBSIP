# Iris Flower Classification

**Oasis Infobyte Internship (OIBSIP) | Track: Data Science | Task 1**

A machine learning project that predicts the species of an iris flower (*Setosa*, *Versicolor* or *Virginica*) from its sepal and petal measurements.

## Tech Stack
Python, scikit-learn, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook

## Dataset
The classic Iris dataset, loaded directly with `sklearn.datasets.load_iris()` (no download needed).
- 150 samples, 4 numeric features (sepal length, sepal width, petal length, petal width)
- 3 balanced classes, 50 samples each
- No missing values (1 duplicate row, kept as a genuine measurement)

## What the Notebook Covers
1. Load the dataset
2. Exploratory Data Analysis: shape, dtypes, null check, descriptive statistics, class balance
3. Visualisations: pairplot, box plots for each feature, correlation heatmap
4. Feature selection discussion (F-scores and Random Forest importance)
5. 80/20 stratified train/test split
6. Four classifiers trained: Logistic Regression, K-Nearest Neighbours, Decision Tree, Random Forest
7. Evaluation of each model: accuracy, confusion matrix, classification report (precision, recall, F1)
8. 5-fold cross-validation to compare models more reliably
9. Best model declared with justification

## Key Findings

**Most discriminative features:** petal length (F = 1180) and petal width (F = 960) by a wide margin. Sepal length (F = 119) and sepal width (F = 49) are much weaker. Setosa is perfectly separable using petal measurements alone.

**Model results** (random_state = 42):

| Model | Test accuracy (80/20) | 5-fold CV accuracy |
|---|---|---|
| K-Nearest Neighbours | 93.33% | **97.33%** (+/- 2.5%) |
| Decision Tree | **96.67%** | 96.00% (+/- 2.5%) |
| Random Forest | 90.00% | 96.00% (+/- 3.9%) |
| Logistic Regression | 93.33% | 95.33% (+/- 4.5%) |

**Best model: K-Nearest Neighbours (k = 5, with standard scaling).**
The test set holds only 30 flowers, so a single misclassification moves accuracy by 3.3 points. The Decision Tree scored highest on that one split, but K-Nearest Neighbours has the best 5-fold cross-validated accuracy, which uses all 150 samples and is the more reliable comparison. Every model's mistakes are Versicolor and Virginica being confused with each other; Setosa is never misclassified.

## Screenshots

| | |
|---|---|
| ![Pairplot](screenshots/01_pairplot.png) | ![Box plots](screenshots/02_boxplots.png) |
| ![Correlation heatmap](screenshots/03_correlation_heatmap.png) | ![Feature importance](screenshots/04_feature_importance.png) |
| ![Confusion matrices](screenshots/05_confusion_matrices.png) | ![Model comparison](screenshots/06_model_comparison.png) |

## Project Structure
```
DataScience-Task1-IrisFlowerClassification/
├── Iris_Flower_Classification.ipynb   # full commented notebook with outputs
├── README.md
└── screenshots/                       # saved plots
```

## How to Run
```bash
pip install scikit-learn pandas numpy matplotlib seaborn jupyter
jupyter notebook Iris_Flower_Classification.ipynb
```
Run all cells from top to bottom. The plots are saved to the `screenshots/` folder automatically.
