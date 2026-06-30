# CAPM / Jensen's Alpha on ETFs

Estimating the CAPM (Jensen's alpha) for European ETFs and running a full suite
of econometric diagnostics on the regression residuals. Aligned with a
quantitative-finance focus.

## Highlights

- **Jensen's equation (CAPM)** estimation for ETFs (e.g. `IUSK.DE`, `WCOA.MI`)
  against a market benchmark.
- **Distributional analysis**: skewness, kurtosis, Jarque-Bera normality test,
  QQ-plots.
- **Residual diagnostics & stability**: autocorrelation (ACF), CUSUM of squares,
  recursive OLS / stability tests.

## Data

| | |
|---|---|
| **Source** | Yahoo Finance via [`yfinance`](https://pypi.org/project/yfinance/) |
| **Instruments** | ETFs `IUSK.DE`, `WCOA.MI` (and benchmark) |
| **Local files** | `donnees_etf.xlsx`, `returns_etf.xlsx` (intermediate, gitignored) |

```python
import yfinance as yf
prices = yf.download(["IUSK.DE", "WCOA.MI"], start="2019-01-01")["Close"]
```

> Market data is pulled live from Yahoo Finance; values will refresh on each run.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Author

Gildas Edenakpo — M2 Econometrics & Data Science, Aix-Marseille School of Economics.
