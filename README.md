# Predicting Microsoft Stock Prices

This project predicts the next trading day's Microsoft (MSFT) adjusted closing price from five years of daily data. It compares linear regression and a random forest with a simple baseline, which says that tomorrow's price will equal today's.

**Result:** neither model beat the baseline on the test period.

This is the code and data for Task A of the 6BUIS017W coursework, *Predictive Modelling and Change Management in Financial Technology*, University of Westminster.

## Results

All three methods were tested on the same 241 trading days, with feature dates from 15 January to 30 December 2025.

| Method | Inputs | MAE (USD) | RMSE (USD) | R² |
| --- | --- | --- | --- | --- |
| Baseline | Today's price | **4.48** | **6.52** | **0.9835** |
| Linear regression | MA20, MA50 | 11.47 | 15.23 | 0.9098 |
| Random forest | MA20, EMA20, MA50, RSI | 42.22 | 50.48 | 0.0087 |

- **A high R² can mislead.** Linear regression scores 0.9098, but its average error is more than twice the baseline's.
- **The random forest cannot predict above the prices it was trained on.** The highest training price was 458.57 USD, and the actual price was above that on 60% of test days.
- **The method, not the inputs, explains the weak forest result.** With all four inputs, linear regression's MAE falls to 5.94 USD, which is still behind the baseline.

The fitted linear regression equation is:

```
Predicted next price = 5.3850 + 1.2449 × MA20 − 0.2579 × MA50
```

## How to run

You need Python and an editor that opens Jupyter notebooks, such as VS Code. The saved results were produced with Python 3.14.5 and the package versions below.

1. Clone the repository and open its folder:

   ```
   git clone <repository-url>
   cd <repository-folder>
   ```

2. Install the packages:

   ```
   pip install yfinance==1.9.0 pandas==3.1.2 numpy==2.5.5 matplotlib==3.11.2 scikit-learn==1.10.0 ipykernel
   ```

3. Open `Pipeline.ipynb` and choose **Restart Kernel and Run All**.

The notebook reads the saved CSV file, so it does not download anything. To read the results without running the code, open [Pipeline.ipynb](Pipeline.ipynb) on GitHub, where the charts and outputs are already saved.

## Repository contents

| Path | Contents |
| --- | --- |
| [Pipeline.ipynb](Pipeline.ipynb) | All code, charts, results and explanations |
| [data/MSFT_2021_2025.csv](data/MSFT_2021_2025.csv) | Daily MSFT prices used by the notebook |
| [docs/2026_27_6BUIS017_CWK2.md](docs/2026_27_6BUIS017_CWK2.md) | Coursework brief |

The notebook follows the sections of the brief: price chart (A1), explanatory variables (A2), training and test split (A3), linear regression (A4), evaluation (A5), regression equation (A6) and random forest comparison (A7).

## Data

- **Source:** Yahoo Finance, through the `yfinance` package, downloaded on 26 December 2026.
- **Period:** 4 January 2021 to 31 December 2025, 1,255 trading days with no missing values.
- **Price used:** adjusted close, which accounts for dividends and stock splits.

Yahoo can revise adjusted prices after later dividends. Deleting the CSV file makes the notebook download the data again, and the results may then differ slightly.

## Method

1. **Variables.** The 20-day and 50-day simple moving averages (MA20, MA50), the 20-day exponential moving average (EMA20) and the 14-day relative strength index (RSI). Each uses only prices up to the prediction date.
2. **Target.** The adjusted close on the next trading day.
3. **Split.** The first 80% of rows are for training (964) and the last 20% for testing (241), in date order with no shuffling.
4. **Tuning.** The random forest settings were chosen by 5-fold time-series cross-validation on the training rows only. The chosen settings were `max_depth=10` and `min_samples_leaf=5`, with 300 trees.
5. **Reproducibility.** The random seed is 42.

## Limitations

The results cover one share and one test period of about a year. All inputs come from past prices, so the models have no outside information. The ranking of the methods may differ for other shares or periods.
