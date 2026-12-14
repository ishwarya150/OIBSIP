# Unemployment Analysis in India - Impact of COVID-19

**Oasis Infobyte Internship (OIBSIP) | Track: Data Science | Task 2**

Exploratory data analysis of unemployment data for Indian states, looking at regional differences, month-by-month trends, and how the COVID-19 lockdown (announced 25 March 2020) changed unemployment.

## Tech Stack
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook

## Datasets
Both files are from the Kaggle "Unemployment in India" dataset and are stored in `data/`.

| File | Coverage | Used for |
|---|---|---|
| `Unemployment_in_India.csv` | May 2019 - Jun 2020, state-wise, Rural and Urban rows | Main analysis (has both pre-COVID and COVID months) |
| `Unemployment_Rate_upto_11_2020.csv` | Jan - Oct 2020, state-wise, with a geographic zone | State-to-zone mapping and the post-lockdown recovery chart |

The two files are aggregated differently, so they are never plotted on the same axis.

**Cleaning done:** removed 28 fully blank rows (768 -> 740 rows), stripped stray whitespace and a hidden BOM character, renamed columns, converted day-first date strings to datetime. After cleaning: 28 states / union territories, no nulls, no duplicates.

## What the Notebook Covers
1. Data loading, shape inspection, null check and type conversion
2. EDA: descriptive statistics, region-wise (zone) averages, month-wise trend
3. Time-series line chart for 5 states (Tamil Nadu, Maharashtra, Delhi, Bihar, Kerala)
4. Bar chart: top 10 states by average unemployment rate
5. Correlation heatmap: unemployment rate, employed count and labour participation rate
6. Pre-COVID vs post-COVID comparison (overall, rural vs urban, by state, by zone)
7. Recovery view through October 2020
8. A written observation after every chart, and a conclusions section

## Key Findings

- **Before vs after the lockdown:** the average unemployment rate rose from **9.5%** (May 2019 - Feb 2020) to **17.8%** (Mar - Jun 2020), about 1.9 times higher. Labour participation fell from 43.9% to 39.3%.
- **Peak:** the monthly average hit about **23.6% in April** and **24.9% in May 2020**, versus about 9-10% in the months before.
- **Regional pattern:** over the whole period the North had the highest average (about 15.4%) and the West and South the lowest (about 8%). After the lockdown began, the **East (22.8%) and South (20.3%) overtook the North (18.4%)**.
- **Top 10 states by average rate:** Tripura (28.4%), Haryana (26.3%), Jharkhand (20.6%), Bihar (18.9%), Himachal Pradesh (18.5%), Delhi, Jammu & Kashmir, Chandigarh, Rajasthan, Uttar Pradesh.
- **Biggest lockdown rises:** Puducherry (+37.4 points), Tamil Nadu (+22.6), Jharkhand (+22.1), Bihar (+17.8). States with *low* unemployment before COVID were often hit hardest.
- **Rural vs urban:** urban unemployment was higher in both periods, but both rose by a similar amount (+8.1 points rural, +8.4 urban).
- **Recovery:** in the supporting dataset the average was back near pre-lockdown levels by July 2020 (9.8%) and about 8.0% by October 2020. Delhi and Kerala were still close to 20% in June.
- **Correlation:** all three correlations are weak (unemployment rate vs employed count -0.22, the others about 0).

## Screenshots

| | |
|---|---|
| ![Monthly trend](screenshots/02_monthly_trend.png) | ![State time series](screenshots/03_state_timeseries.png) |
| ![Top 10 states](screenshots/04_top10_states.png) | ![Correlation heatmap](screenshots/05_correlation_heatmap.png) |
| ![Pre vs post COVID](screenshots/06_pre_vs_post.png) | ![Biggest state changes](screenshots/08_biggest_state_changes.png) |
| ![Zone averages](screenshots/01_zone_average.png) | ![Rural vs urban](screenshots/07_rural_urban.png) |
| ![Recovery](screenshots/09_recovery.png) | |

## Limitations
- Averages are simple (unweighted) means across state x area x month rows, not official population-weighted statistics.
- The post-COVID window in the main dataset is only 4 months (Mar - Jun 2020), so it captures the initial shock rather than the long-run effect.
- Chandigarh (12 rows), Sikkim (17), Jammu & Kashmir (21) and Goa (24) have incomplete month coverage.
- The dataset has the employed *count* but no employment *rate*, so the count is used in the heatmap.
- Chandigarh had no zone in the supporting file and was added to the North zone manually.

## Project Structure
```
DataScience-Task2-UnemploymentAnalysis/
├── Unemployment_Analysis.ipynb        # full commented notebook with outputs
├── README.md
├── data/
│   ├── Unemployment_in_India.csv
│   └── Unemployment_Rate_upto_11_2020.csv
└── screenshots/                       # saved plots
```

## How to Run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Unemployment_Analysis.ipynb
```
Run all cells from top to bottom. Keep the `data/` folder next to the notebook.
