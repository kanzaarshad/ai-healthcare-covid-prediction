# AI in Healthcare: COVID-19 Daily Cases Prediction

Predicting global daily COVID-19 cases using a Random Forest regressor.

## Dataset
`time_series_covid19_confirmed_global.csv` — JHU CSSE global confirmed cases.

## Method
- Aggregate global cumulative cases
- Compute daily differences
- Time-index feature (Days)
- RandomForestRegressor (100 trees)

## Results (test set)
- MAE: 410,336
- RMSE: 460,520
- R²: −1.75

## How to run
1. Open `AI_Healthcare_COVID_Prediction.ipynb` in Google Colab or Jupyter
2. Ensure the CSV is in the same directory
3. Run all cells

## Requirements
See `requirements.txt`.
