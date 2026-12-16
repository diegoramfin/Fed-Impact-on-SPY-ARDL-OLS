# Does the Fed Move the Market? ARDL and ECM Analysis of SPY

Autoregressive distributed lag (ARDL) and error-correction models of weekly S&P 500 returns against the Fed Funds rate, CPI and unemployment.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Fed-Impact-on-SPY-ARDL-OLS/blob/main/Fed_Impact_on_SPY.ipynb)

## Data

Weekly SPY log returns from Yahoo Finance and monthly FRED series (`FEDFUNDS`, `CPIAUCSL`, `UNRATE`) forward-filled to weekly, January 2022 to December 2024. A free FRED API key is needed; in Colab store it as the secret `fred_api`.

## What is inside

- Augmented Dickey-Fuller tests on every series
- ARDL lag selection by AIC with `statsmodels.tsa.ardl.ardl_select_order`
- Long-run effects from the summed lag coefficients
- An error-correction model estimated by OLS
- Diagnostics: actual vs fitted, residual plots and histogram, rolling R²

## Results from the saved run

- SPY returns and the Fed Funds rate test stationary; CPI (p = 0.33) and unemployment (p = 0.68) do not.
- AIC selects ARDL(0, 3, 2) on 152 weekly observations. Several Fed Funds lags are significant at 5%, with alternating signs.
- The ECM's error-correction term is −1.03 (t = −12.6) with R² = 0.54.

## Running it

Open the notebook in Colab, add the `fred_api` secret, and run all cells. It needs `yfinance`, `fredapi`, `statsmodels`, `pandas`, `matplotlib` and `seaborn`.

## Known limitations

- Returns are regressed on the levels of CPI and unemployment, which are non-stationary, so the ARDL coefficients on those levels are hard to interpret.
- The long-run effect is the plain sum of lag coefficients; the dependent variable has no lags here, so that is correct for this fit but not in general.
- The ECM hard-codes the long-run coefficients (0.0011 and −0.0002) instead of reading them from the ARDL fit.
- The ECM's dependent variable is the change in weekly returns, so its high R² mostly reflects mean reversion in returns, not a Fed effect.
- Monthly macro data forward-filled to weekly does not account for release dates.

## License

MIT
