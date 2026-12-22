# EUR/USD Value at Risk: GARCH + Monte Carlo

This project estimates the market risk of a portfolio exposed to the EUR/USD exchange rate. A GARCH(1,1) model with Student-t innovations captures volatility clustering and fat tails in FX returns, then drives a 100,000-path Monte Carlo simulation to produce 1-day and 10-day 99% Value at Risk (VaR) and Expected Shortfall (ES).

It was built as a team project following the first two lines of defense in model risk management, with development and validation kept separate.

## Results

| Horizon | 99% VaR | 99% ES | VaR on USD 100,000 | ES on USD 100,000 |
|---|---:|---:|---:|---:|
| 1-day | 0.8206% | 1.0262% | USD 821 | USD 1,026 |
| 10-day | 2.5560% | 3.0573% | USD 2,556 | USD 3,057 |

**Reading the table:** under the model, there is a 1% chance of losing more than about USD 821 in one day on a USD 100,000 position. When losses do exceed that level, they average about USD 1,026.

## Data

- **Series:** EUR/USD exchange rate, about five years of prices
- **Transformation:** prices converted to returns before modeling
- **Split:** chronological train and test sets, with parameters estimated on the training set only

<!-- TODO: add data source, exact date range and split ratio -->

## Methodology

1. **Eligibility tests:** check that the return series is stationary and shows the volatility clustering that GARCH requires.
2. **Exploratory analysis:** examine the return distribution, tails and autocorrelation against the GARCH assumptions.
3. **Volatility model:** fit a GARCH(1,1) with Student-t innovations on the training set.
4. **Out-of-sample evaluation:** compare volatility forecasts with the test set using error metrics such as RMSE.
5. **Simulation:** generate 100,000 EUR/USD paths from the fitted model.
6. **Risk measures:** revalue the portfolio on each path, then read VaR and ES from the simulated loss distribution.

### Model

```text
r_t  = μ + ε_t,   ε_t = σ_t · z_t,   z_t ~ Student-t(ν), unit variance
σ²_t = ω + α · ε²_(t-1) + β · σ²_(t-1)
```

Here, ```z_t``` follows a Student-t distribution standardized to unit variance.

### Fitted parameters

| Parameter | Estimate | Interpretation |
|---|---:|---|
| α | 0.0296 | Small immediate reaction to new shocks |
| β | 0.9654 | Volatility depends strongly on its own past |
| α + β | 0.9950 | Highly persistent but stationary; shocks have a half-life of about 138 trading days |
| ν | 6.49 | Fatter tails than a normal distribution |

## Model risk framework

| Line of defense | Responsibility | Scope |
|---|---|---|
| **1LOD** | Model development | Data preparation, eligibility testing, GARCH estimation, simulation, VaR and ES |
| **2LOD** | Independent validation | Review of data, assumptions, implementation, performance and limitations |

**My role:** Developed VaR model and Independently validated a Probability of Default Model. My Validator - Joshua Sanchez (MFM student @ NC State)

<!-- TODO: add teammates' names, plus the validation tests you ran and their findings -->

## Limitations

- **Single risk factor:** only EUR/USD is modeled, so correlations with other currencies or asset classes are not captured.
- **Symmetric volatility:** GARCH(1,1) responds equally to positive and negative shocks of the same size.
- **Parameter uncertainty:** the simulation treats fitted parameters as known. With persistence near 1, multi-day VaR is sensitive to small estimation errors.
- **Regime changes:** five years of history may not represent future crises, policy shifts or structural breaks.

## Getting started

```bash
pip install numpy pandas scipy matplotlib statsmodels arch jupyter
jupyter notebook GARCH.ipynb
```

Run the cells from top to bottom. Results may differ slightly between runs unless the random seed is fixed.

```

## Disclaimer

This is an academic project and is not investment advice.
