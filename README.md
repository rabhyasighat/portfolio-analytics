# Portfolio Analytics 

A professional multi-asset portfolio analytics framework built in Python,
covering the full investment management workflow — from performance
attribution to factor exposure analysis and portfolio optimisation.


---

## Overview

This project replicates the core quantitative tools used by portfolio
analysts and risk managers at asset management firms. It covers the
complete workflow from raw market data to optimised portfolio construction
with active investor views.

**Portfolio:** 11-asset multi-class portfolio — US equities, UK/European
equities, fixed income ETFs, commodities, real estate, and emerging
markets — with £10 million AUM.

**Data:** Daily price data (2019–2026) sourced via `yfinance`.  
**Benchmark:** S&P 500 (^GSPC)

---

## Methods Implemented

### Performance Analytics
| Metric | Description |
|---|---|
| CAGR | Compound annual growth rate |
| Sharpe Ratio | Excess return per unit of total risk |
| Sortino Ratio | Excess return per unit of downside risk |
| Calmar Ratio | CAGR divided by maximum drawdown |
| Alpha & Beta | Benchmark-relative return and sensitivity |
| Information Ratio | Active return per unit of tracking error |
| Max Drawdown | Peak to trough decline with duration |

### Risk Decomposition
- Marginal, component and percentage contribution to portfolio volatility
- Correlation matrix and diversification ratio
- VaR & CVaR contribution by asset (99% confidence)
- Correlation breakdown analysis — normal vs crisis period (COVID 2020)

### Factor Exposure Analysis
- Fama-French 3-factor regression (Market, SMB, HML)
- Rolling 1-year factor loadings — alpha, beta, size, value
- Full return attribution — how much came from each factor vs skill

### Portfolio Optimisation
- Efficient frontier via mean-variance optimisation
- Global minimum variance portfolio
- Maximum Sharpe (tangency) portfolio
- Monte Carlo simulation — 10,000 random portfolios
- **Black-Litterman model** — market equilibrium blended with active views

---

## Black-Litterman Active Views

The project extends standard mean-variance optimisation with the
Black-Litterman model to address the error maximisation problem.

Starting from market equilibrium implied returns (reverse optimisation),
three active views were incorporated:

| View | Type | Expectation |
|---|---|---|
| AAPL vs MSFT | Relative | AAPL outperforms MSFT by +3%/year |
| Gold (GC=F) | Absolute | Gold returns +8%/year |
| EEM vs TLT | Relative | EEM underperforms TLT by 2%/year |

The BL posterior returns produced a more stable, diversified portfolio
than pure mean-variance optimisation.

---

## Results
### Performance Summary

| Metric | Portfolio | S&P 500 |
|---|---|---|
| Total Return | 126.3%% | 174.1% |
| CAGR | 12.11% | 15.16% |
| Sharpe Ratio | 0.527 | 0.564 |
| Sortino Ratio | 0.545 | 0.689 |
| Max Drawdown | -31.11% | -33.92% |
| Alpha (ann.) | 2.23% | — |
| Beta | 0.648 | 1.0 |

### Optimisation Results

| Portfolio | Return (%) | Volatility (%) | Sharpe |
|---|---|---|---|
| Current | 12.6480 | 15.3840 | 0.5620 |
| Min Variance | 7.6760 | 8.9630 | 0.4100 |
| Max Sharpe | 24.4200 | 14.8100 | 1.3790 |
| Black-Litterman |  9.9400 | 31.3790 | 0.1890 |

---

## Project Structure
```
portfolio-analytics-dashboard/
│
├── portfolio_analytics_dashboard.ipynb   # Full analysis notebook
├── README.md                             # This file
└── requirements.txt                      # Python dependencies
```

---

## Setup & Usage

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/portfolio-analytics.git
cd portfolio-analytics
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
Open `portfolio-analytics.ipynb` in Jupyter and run all
cells top to bottom. All data is fetched automatically via `yfinance`.

---

## Requirements
```
yfinance>=0.2.0
pandas>=1.5.0
numpy>=1.23.0
scipy>=1.9.0
matplotlib>=3.6.0
plotly>=5.10.0
statsmodels>=0.13.0
jupyterlab>=3.5.0
```

---

## Key Concepts

**Sharpe Ratio:** Excess return per unit of total volatility. Above 1
is considered good. Limitation: penalises upside volatility equally
to downside volatility.

**Fama-French 3-Factor Model:** Decomposes portfolio returns into
market exposure (beta), size factor (SMB), and value factor (HML).
The intercept (alpha) represents return unexplained by systematic
factors — genuine active management skill.

**Efficient Frontier:** The set of portfolios offering the highest
return for each level of risk. Any portfolio below the frontier is
suboptimal. Limitation: highly sensitive to expected return inputs
(error maximisation).

**Black-Litterman:** Addresses mean-variance error maximisation by
blending market equilibrium implied returns with active investor
views, weighted by confidence. Produces more stable, diversified
portfolios than pure mean-variance optimisation.

**Correlation Breakdown:** During market stress, asset correlations
spike toward +1 — diversification fails exactly when needed most.
Demonstrated using COVID crash (Feb–Apr 2020) as a case study.

---

## Limitations & Extensions

**Known limitations:**
- Fama-French factors are synthetic — real data available from
  Kenneth French's data library
- Mean-variance assumes normally distributed returns
- Black-Litterman views are illustrative — real views require
  fundamental research
- No transaction costs or liquidity constraints in optimisation

**Natural extensions:**
- Carhart 4-factor model (adds momentum factor)
- CVaR optimisation as alternative to mean-variance
- Rebalancing simulation with transaction costs
- Risk parity portfolio construction

---

## Background

Built as part of a portfolio targeting asset management and portfolio
risk roles in London. Methodology follows industry practice as
described in:

- Black, F. & Litterman, R. — *Global Portfolio Optimization* (1992)
- Fama, E. & French, K. — *The Cross-Section of Expected Stock Returns* (1992)
- Markowitz, H. — *Portfolio Selection* (1952)

---

## Author

**Rabhya Sighat**  
MSc Risk Management & Financial Engineering — Imperial College London  
[LinkedIn](https://www.linkedin.com/in/rabhya-sharabjit-sighat/) |
[GitHub](https://github.com/rabhyasighat)
