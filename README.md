# Amazon BSR Forecasting: Heart Stones

Forecasting the Amazon Best Seller Rank (BSR) of a seasonal gift product 90 days ahead, and measuring how price moves rank. The project compares ARIMA, SARIMA, and SARIMAX on 693 days of daily data and uses the best model to test pricing scenarios.

*Michelle Adamson · MSA 8200 Time Series Analysis, Georgia State University (Spring 2026)*

**Built in Snowflake.** The data pipeline (stage, file format, `COPY INTO`, tables) and the full analysis ran in a Snowflake notebook using Snowpark, with forecasts written back to Snowflake tables.

## The problem

The product, a 10-pack of rose quartz heart stones, swings from a BSR of about 135,000 in the off-season to about 38,000 around Valentine's Day. Sellers need to know where rank is headed so they can set prices and order inventory 60–90 days in advance.

**Questions:**
1. Can BSR be forecast 90 days out?
2. How much does a $1 price change move rank?

![BSR seasonality by month and week](images/bsr_seasonality.png)

## Data

- **Source:** Helium 10 Product Tracker export, with daily BSR (Health & Household) and price
- **Period:** March 12, 2024 – February 28, 2026 (693 days after removing missing values)
- **Pipeline:** loaded into Snowflake (stage → `COPY INTO` → `RAW_HEART_STONES` table), then pulled into pandas for modeling

## Approach

- **Stationarity:** ADF and KPSS tests show BSR is stationary in levels, so the models use d = 0 and forecast actual BSR values instead of transformed ones.
- **Model orders:** ACF/PACF analysis points to an AR(2) structure, so all models use order (2, 0, 1).
- **Train/test split:** 603 training days and a 90-day test window (Nov 23, 2025 – Feb 28, 2026). The test window was chosen to cover the full Valentine's cycle: baseline, peak, and recovery.

| Model | Specification | Uses price? |
|---|---|---|
| ARIMA | (2,0,1) | No |
| SARIMA | (2,0,1)(1,0,1,7) | No |
| SARIMAX | (2,0,1)(1,0,1,7) | Yes |

## Results

| Model | MAE | RMSE | MAPE | AIC | Ljung-Box p |
|---|---|---|---|---|---|
| ARIMA | 18,468 | 22,962 | 29.1% | 12,999 | 0.31 |
| SARIMA | 18,904 | 23,608 | 31.0% | 13,009 | 0.00 |
| **SARIMAX** | **16,664** | **20,646** | **26.2%** | **12,782** | **0.40** |

![90-day forecast comparison](images/forecast_comparison.png)

**Key findings**
- **SARIMAX wins on every metric** and has white-noise residuals (Ljung-Box p = 0.40).
- **Price coefficient: 9,110 ranks per $1** (p < 0.001). Each $1 price increase is associated with BSR worsening by about 9,100 ranks.
- **SARIMA did worse than plain ARIMA.** The weekly seasonal term imposes a short repeating cycle on data whose real seasonality is a single annual event. Its residuals also fail the Ljung-Box test.
- **No model catches the Valentine's plunge.** SARIMAX tracks the November–January baseline best and picks up part of the February drop through the price cut, but the drop from about 90,000 to about 40,000 needs an explicit holiday variable.

## Price scenarios

SARIMAX was refit on all 693 days (with a 30-day seasonal term) to forecast March–May 2026 at three prices:

| Strategy | Price | Average forecast BSR |
|---|---|---|
| Aggressive | $7.99 | ~70,000 |
| Baseline | $8.99 | ~79,000 |
| Premium | $10.99 | ~97,000 |

![Price scenario forecasts](images/price_scenarios.png)

The lines stay about 9,000 ranks apart per dollar for the full 90 days. That gives sellers a simple rule of thumb for weighing visibility against margin.

## Recommendations

- Drop the price to about $8.99 by mid-January, hold it through Valentine's, and stock 3–5× normal inventory.
- Use SARIMAX for off-season planning, and adjust February forecasts manually for the Valentine's effect.
- Re-fit the model quarterly as new data comes in.

## Limitations and next steps

- BSR and price only. There's no unit-sales data to translate rank into revenue.
- Two years of data is too short for a 365-day seasonal term.
- Next steps: add a Valentine's indicator variable (such as days until Feb 14), link BSR to unit sales, and test on other seasonal products.

## Files

| File | Contents |
|---|---|
| `MSA8200_HEARTSTONE.ipynb` | Full analysis with outputs: Snowflake SQL, stationarity tests, ACF/PACF, models, forecasts, scenarios |
| `Heart_Stones_BSR_Forecasting_Report.pdf` | Written report |
| `Heart_Stones_Presentation.pdf` | Presentation slides |
| `Heart_Stones_Research_Poster.pptx` | Research poster |
| `images/` | Charts from the notebook |

**Note on the files:** Snowflake notebooks don't export their outputs, so the notebook here was re-run locally on the same data, with only the data-loading step changed (CSV instead of the Snowflake table). The model results match the report and the original Snowflake output exactly. The report also describes some exploratory runs, such as a 30-day seasonal period for the test models; the notebook reflects the final code.

## Data availability

The data was exported from Helium 10, a paid tool, and is not included. To re-run the notebook, place a CSV with `TIME, BSR, PRICE` columns at `data/heart_stones_daily.csv`.

## Tools

Python · statsmodels · pandas · NumPy · matplotlib · seaborn · Snowflake (SQL, Snowpark) · Helium 10
