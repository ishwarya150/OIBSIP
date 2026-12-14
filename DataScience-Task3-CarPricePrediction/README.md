# Car Price Prediction with Machine Learning

**Oasis Infobyte Internship (OIBSIP) | Track: Data Science | Task 3**

Regression models that predict the selling price (in Indian rupees) of a used car from its brand, age, kilometres driven, fuel type, transmission, seller type and number of previous owners.

## Tech Stack
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Dataset
*Vehicle dataset from CarDekho* (`CAR_DETAILS_FROM_CAR_DEKHO.csv`, from Kaggle), stored in `data/`.
4,340 listings with: name, year, selling price, km driven, fuel, seller type, transmission, owner.

## What the Notebook Covers
1. **Data cleaning:** no null values; **763 exact duplicates removed** (4,340 -> 3,577 rows); categorical values standardised (the categories were already consistent in this file, so nothing needed changing)
2. **Feature engineering:** `age = 2020 - year` (2020 is the newest year in the data); `brand` extracted from the car name (with `Land` -> Land Rover and `OpelCorsa` -> Opel fixed); 12 very rare brands (fewer than 20 cars each) grouped as "Other"
3. **EDA:** price distribution, price vs fuel type box plots, price vs car age scatter plot, price by transmission / seller type / brand
4. **Encoding:** One-Hot Encoding for all categorical columns
5. **Correlation heatmap**
6. **80/20 train/test split**, with the target modelled as **log(price)** because prices are heavily skewed (skewness 5.45); predictions are converted back to rupees before scoring
7. **Three regression models:** Linear Regression, Random Forest, Gradient Boosting, plus a "predict the average price" baseline
8. **Evaluation:** MAE, RMSE and R² on the test set, plus 5-fold cross-validation
9. **Feature importance** for the best model (built-in importance and permutation importance on the test set)

## Results

Test set (716 cars), metrics in rupees:

| Model | MAE (Rs) | RMSE (Rs) | R² | R² on log price |
|---|---|---|---|---|
| Baseline (average price) | 302,131 | 567,671 | 0.00 | - |
| Linear Regression | 150,776 | **309,834** | **0.70** | 0.77 |
| Random Forest | 152,700 | 364,352 | 0.59 | 0.75 |
| **Gradient Boosting** | **150,261** | 366,188 | 0.58 | **0.78** |

5-fold cross-validation (all data, metrics in rupees):

| Model | CV MAE (Rs) | CV RMSE (Rs) | CV R² (mean +/- std) |
|---|---|---|---|
| Linear Regression | 146,322 | 302,844 | 0.64 +/- 0.07 |
| Random Forest | 145,543 | 305,905 | 0.64 +/- 0.07 |
| **Gradient Boosting** | **141,651** | 309,170 | 0.63 +/- 0.08 |

**Best model: Gradient Boosting**, chosen for the lowest cross-validated MAE. This is a modest win, not a decisive one: all three models roughly halve the baseline error (about Rs 1.5 lakh vs Rs 3.0 lakh), and on RMSE and R² they are effectively tied in cross-validation. Linear Regression looks better on rupee R² in the single test split only because the 10 most expensive test cars account for 56% (Linear Regression) to 69% (Gradient Boosting) of the squared error; without those cars the RMSE is almost identical for all three.

## Key Findings
- **Car age is the biggest driver of price.** The median price roughly halves every five years (Rs 6.0 lakh at age 3, Rs 3.0 lakh at age 8). It is by far the top feature in both importance charts.
- **Diesel cars are pricier:** median Rs 4.75 lakh vs Rs 2.6 lakh for petrol. **Automatic cars** have a median about 2.6 times that of manual cars (Rs 8.55 lakh vs Rs 3.25 lakh).
- **Brand:** BMW, Audi and Mercedes-Benz have median prices of Rs 14.5-21.5 lakh; no other brand with 20+ cars is above Rs 6.5 lakh.
- **Most important features (Gradient Boosting):** car age, Diesel fuel, Manual transmission, then the brands Tata and Toyota. Kilometres driven matters little once age is known (the two are correlated at about 0.42).
- **Accuracy:** a typical prediction is off by about Rs 1.5 lakh (the median car costs Rs 3.5 lakh). The model explains about 78% of the variation in log price. It **under-predicts the most expensive cars** (above about Rs 30 lakh).

## Screenshots

| | |
|---|---|
| ![Price distribution](screenshots/01_price_distribution.png) | ![Price by fuel](screenshots/02_price_by_fuel.png) |
| ![Price vs age](screenshots/03_price_vs_age.png) | ![Price by brand](screenshots/04_price_by_brand.png) |
| ![Correlation heatmap](screenshots/05_correlation_heatmap.png) | ![Model comparison](screenshots/06_model_comparison.png) |
| ![Actual vs predicted](screenshots/07_actual_vs_predicted.png) | ![Feature importance](screenshots/08_feature_importance.png) |
| ![Permutation importance](screenshots/09_permutation_importance.png) | |

## Limitations
- The model only knows the **brand**, not the specific model, variant, engine or condition, so (for example) a BMW 3 Series and a BMW X5 look the same to it.
- Electric (1 car), LPG (22) and CNG (37) have too few examples for firm conclusions.
- The prices are 2020 listings, and car age is measured against 2020. The model would need retraining on current data.
- Possible next steps (not done here): add the car model/variant name or engine and power details (the larger `Car_details_v3` Kaggle dataset has some of these) and tune the hyperparameters.

## Project Structure
```
DataScience-Task3-CarPricePrediction/
├── Car_Price_Prediction.ipynb         # full commented notebook with outputs
├── README.md
├── data/
│   └── CAR_DETAILS_FROM_CAR_DEKHO.csv
└── screenshots/                       # saved plots
```

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Car_Price_Prediction.ipynb
```
Run all cells from top to bottom. Keep the `data/` folder next to the notebook. Exact numbers can differ slightly with a different scikit-learn version.
