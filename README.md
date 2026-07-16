# Coffee Price Prediction

Predicts the daily closing price of Coffee "C" futures (`KC=F`) and compares several modeling approaches.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/coffee_price_prediction.ipynb
```

## What's inside

`notebooks/coffee_price_prediction.ipynb` covers:

- **Data**: daily OHLCV history for `KC=F` via `yfinance`. If no internet access is available, it automatically falls back to a synthetic price series so the notebook still runs end-to-end (clearly labeled in the output).
- **EDA**: price trend, rolling volatility, seasonal decomposition, ACF/PACF, return distribution.
- **Feature engineering**: lagged prices, moving averages (SMA/EMA), volatility, RSI, calendar features.
- **Models compared**: Linear Regression, Random Forest, XGBoost, ARIMA, Prophet, LSTM.
- **Evaluation**: RMSE, MAE, MAPE, R² on a time-based holdout split, plus comparison plots.
