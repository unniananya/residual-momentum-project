# Cost-Aware Residual Momentum with Factor Controls and Turnover Reduction

This project researches a monthly long-short equity residual momentum strategy on S&P 500 stocks. The strategy aims to isolate stock-specific momentum by removing common factor exposures using rolling CAPM, Fama-French 3-factor, and Fama-French 5-factor regressions. It then evaluates whether the residual signal remains robust after adding realistic portfolio constraints, transaction costs, and turnover-reduction techniques.

## Project Overview

Traditional momentum strategies rank stocks based on past returns, but these returns may be driven by broad market, size, value, profitability, or investment factor exposures. This project instead constructs residual momentum signals by first regressing individual stock returns on common risk factors and then ranking stocks based on the residual component of returns.

The goal is to test whether residual momentum captures more stock-specific alpha than traditional momentum and whether the strategy can be made more realistic through risk controls and cost-aware implementation.

## Key Features

- Built a monthly long-short momentum strategy using S&P 500 constituents.
- Constructed traditional 12-1 momentum signals as a baseline.
- Estimated residual returns using rolling CAPM, Fama-French 3-factor, and Fama-French 5-factor regressions.
- Compared equal-weight, beta-neutral, sector-neutral, and sector-plus-beta-neutral portfolios.
- Added transaction cost assumptions to evaluate net performance.
- Implemented buffered rebalancing to reduce excessive turnover.
- Tested volatility scaling and regime-aware allocation methods.
- Evaluated strategy robustness across different market periods.
- Ran factor alpha regressions to test whether residual momentum captured returns beyond standard factor and momentum exposure.

## Data

The project uses:

- S&P 500 constituent tickers
- Daily adjusted stock prices from Yahoo Finance
- Monthly Fama-French factor data from Kenneth French’s data library
- Sector classifications for portfolio neutrality constraints

The final dataset is transformed into monthly returns for signal construction, portfolio formation, and performance evaluation.

## Methodology

### 1. Traditional Momentum Baseline

A standard 12-1 momentum signal is constructed by ranking stocks based on cumulative returns over the past 12 months while skipping the most recent month.

### 2. Residual Momentum Signal

For each stock, rolling regressions are run using factor models such as:

- CAPM
- Fama-French 3-factor model
- Fama-French 5-factor model

The residuals from these regressions represent the portion of stock returns not explained by common factors. Residual momentum is then calculated using cumulative residual returns over the lookback window.

### 3. Portfolio Construction

Stocks are sorted into long and short portfolios based on their momentum or residual momentum scores. The strategy goes long high-ranking stocks and short low-ranking stocks.

The project tests several portfolio construction methods:

- Equal-weight long-short
- Beta-neutral
- Sector-neutral
- Sector and beta-neutral
- Volatility-scaled portfolios
- Buffered rebalancing portfolios

### 4. Transaction Costs and Turnover Control

Transaction costs are incorporated to make the backtest more realistic. Buffered rebalancing is used to reduce excessive trading by only replacing positions when signal rankings change meaningfully.

### 5. Performance Evaluation

The strategy is evaluated using:

- Annualized return
- Annualized volatility
- Sharpe ratio
- Maximum drawdown
- Monthly turnover
- Hit rate
- Factor exposure
- Sector exposure
- Regression alpha

## Results Summary

The residual momentum strategy showed improved drawdown control relative to the traditional momentum baseline after adding factor controls and buffered rebalancing. Buffered rebalancing helped reduce turnover significantly while preserving most of the signal exposure.

The project also found that the residual momentum signal was more distinct from standard momentum after controlling for Fama-French factors and momentum exposure.

## Technologies Used

- Python
- pandas
- NumPy
- statsmodels
- scikit-learn
- yfinance
- matplotlib

## Project Structure

```text
.
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_traditional_momentum.ipynb
│   ├── 03_residual_momentum.ipynb
│   ├── 04_constraints_and_costs.ipynb
│   ├── 05_period_analysis.ipynb
│   └── 06_regime_allocation.ipynb
├── src/
│   ├── data_utils.py
│   ├── factor_models.py
│   ├── signals.py
│   ├── portfolio.py
│   └── performance.py
├── results/
│   ├── tables/
│   └── figures/
├── README.md
└── requirements.txt
```

## How to Run

Clone the repository:

```bash
git clone <repo-url>
cd <repo-name>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebooks in order:

```text
01_data_cleaning.ipynb
02_traditional_momentum.ipynb
03_residual_momentum.ipynb
04_constraints_and_costs.ipynb
05_period_analysis.ipynb
06_regime_allocation.ipynb
```

## Limitations

This project uses current S&P 500 constituents, so the backtest may contain survivorship bias. The analysis is intended as a research framework rather than a production trading strategy. Future improvements could include using point-in-time index membership data, CRSP/Compustat data, more realistic borrow costs, and more robust transaction cost modeling.

## Future Improvements

- Add point-in-time S&P 500 membership data.
- Incorporate delisted stocks to reduce survivorship bias.
- Test alternative residualization windows.
- Add additional risk models and macro regime features.
- Improve transaction cost and slippage assumptions.
- Explore machine learning models for regime-aware allocation.
- Test performance on broader equity universes beyond the S&P 500.
