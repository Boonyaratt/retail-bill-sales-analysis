# Retail bills and sales forecasting

What has to change before individual bill lines can support a daily sales forecast?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## From bill quantities to a daily series

The saved modelling source indexes bill rows by date and has no saved forecast or backtest. The preview groups quantities on a daily grid before fitting so multiple bills on the same day contribute to one total. This daily forecast is a reproduction step, separate from the archived EDA output. With a seasonal period of 12, the daily model assumes a 12-day cycle.

![Recorded EDA output. The second panel shows quantities after clipping extreme bill rows at the notebook’s thresholds.](figures/bill-quantities.png)

Recorded EDA output. The second panel shows quantities after clipping extreme bill rows at the notebook’s thresholds.

## How it works

I worked with a bill-line table and a province-to-region lookup. Item descriptions and quantities support the cleaning analysis, while bill dates provide the time axis for forecasting.

The EDA notebook standardizes item descriptions, inspects missing destinations and flags unusual quantities. It exports a cleaned bill table. The modelling notebook uses the QTY field, checks stationarity, chooses ARIMA orders and requests a twelve-step forecast.

```mermaid
flowchart TD
    n0["Bills and regions"]
    n1["Clean item descriptions"]
    n2["Inspect quantity outliers"]
    n3["Daily quantity series"]
    n4["SARIMAX forecast"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Run the project

Upload Data_withoutBillNo.csv and region.csv to /content and run bill preparation first. Set DATA_DIR there if the raw files are elsewhere. Run the main notebook with pmdarima and statsmodels installed. Its file_path defaults to /content/dsproject_cleaneditem.csv. The daily series treats missing days as zero recorded quantity.

[Main notebook](notebooks/main.ipynb) · [Bill preparation](notebooks/bill-preparation.ipynb)

Archived source: `DS_Modeling.ipynb`. Cell numbers refer to the saved notebook order.

## Data

The original project uses Data_withoutBillNo.csv and region.csv. The bill table is supplied separately by its owner. The preparation notebook documents the column names and transformations.
