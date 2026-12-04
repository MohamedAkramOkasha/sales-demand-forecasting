# Sales & Demand Forecasting

Forecasting daily sales for a grocery chain in Ecuador (Corporación Favorita), using the Kaggle dataset [Store Sales – Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting).

The goal: predict how much each store will sell of each product group over the next 16 days, then use those predictions to work out how much stock to keep. That covers 54 stores and 33 product groups, so 1,782 sales histories in total.

![Actual vs forecast](images/14a_total_actual_vs_forecast.png)

## Results

I compared four models against three simple rules (like "same as last week"). All of them were tested on the last 16 days of data, which the models never saw during training.

| Model | Error (RMSLE, lower is better) |
|---|---|
| XGBoost | **0.410** |
| Random Forest | 0.431 |
| Linear Regression | 0.511 |
| Best simple rule (4-week average) | 0.522 |

XGBoost came out about 21% better than the best simple rule. To make sure that wasn't luck, I repeated the test on two earlier 16-day periods. It won every time, by 10–22%.

I also tried ARIMA on six large products. It did about as well as Random Forest there, but building a separate model for each of the 1,782 products would be too slow.

## What the data showed

- Sales roughly doubled between 2013 and 2016.
- Weekends sell clearly more than weekdays. This is the strongest pattern in the data.
- Sales go up after paydays (the 15th and the end of the month) and on national holidays (about 22% above a normal day).
- Five product groups (groceries, drinks, produce, cleaning, dairy) make up about 81% of sales.
- Around 100 store/product pairs had no sales at all for two months.

![Seasonality](images/04b_seasonality_weekday_payday_month.png)

## Stock levels

Using a 3-day delivery time and a 95% target (enough stock 95% of the time), better forecasts needed about 37–45% less safety stock than the simple 4-week average.

One honest caveat: when I checked it on the last test period, the stock was enough about 90% of the time, not 95%. The safety stock needs to be set using more history before anyone relies on it. There's also no price or cost data, so these numbers are in units, not money.

## Things I was careful about

- **No looking into the future.** Every input uses data that's at least 16 days old, because that's all you'd really have when forecasting 16 days ahead.
- **Missing oil prices.** These are filled with the last known price, not with values from later dates.
- **No tuning on the test period.** Model settings were never chosen using the test days.
- **No customer-visit counts in the models.** They track sales closely, but you don't know them in advance.

## Running it

1. Download the CSV files from the [Kaggle competition page](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data) and put them in this folder. They aren't included here because `train.csv` is too big.
2. Install the packages:
   ```
   pip install -r requirements.txt
   ```
3. Open `Sales_Demand_Forecasting.ipynb` and run all cells. It takes about 8 minutes.

The notebook also writes `outputs/submission.csv` for Kaggle.

## Files

```
Sales_Demand_Forecasting.ipynb   the full project
requirements.txt                 Python packages
images/                          charts from the notebook
outputs/submission.csv           Kaggle submission
```

## What I'd do next

- Get real delivery times and product costs, so savings can be shown in money.
- Set safety stock using more history and check that it actually reaches 95%.
- Try handling product groups and cities as categories in XGBoost instead of numbers.
