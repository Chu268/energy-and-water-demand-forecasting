# Energy and Water Demand Forecasting

Forecast monthly electricity, gas and water demand and compare which model generalises best for each series.

## Approach

Used chronological train, validation and test periods. Compared Holt–Winters exponential smoothing with SARIMAX and selected models using their saved evaluation results.

## Findings

- **Electricity** — SARIMAX achieved **3.47% test MAPE**.
- **Gas** — ETS achieved **11.64% test MAPE**, compared with **14.48%** for the tuned SARIMAX model. SARIMAX’s lower validation error did not carry through to test.
- **Water** — SARIMAX achieved **22.19% test MAPE**, compared with **23.34%** for ETS. Water remained the hardest series to forecast.

## Explore the notebook

Open [energy-and-water-demand-forecasting.ipynb](./energy-and-water-demand-forecasting.ipynb) to read the analysis and see the saved results.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

The included `CA2-Energy-Consumption-Data.csv` contains monthly coursework totals. The notebook builds a separate forecast for each series.

## Saved visual results

![Output from the project notebook](./result-54.webp)
