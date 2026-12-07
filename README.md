# Backtested Asia Global Macro Strategy

A long/short momentum strategy across Southeast and broader Asian equity ETFs, built and backtested in Python for an MBA Hedge Funds final project.

The notebook walks through the whole development process step by step. It starts with a simple long-only Southeast Asia momentum model and refines it into a regime-aware, leveraged long/short strategy. Each step records the change made, the reasoning behind it and the resulting performance.

## Results

Final strategy, backtested from January 2019 through early 2025 on $1M of starting capital:

| Metric | Value |
| --- | --- |
| Annualized return | 13.41% |
| Annualized volatility | 9.08% |
| Sharpe ratio (4% risk-free rate) | 1.04 |
| Sortino ratio | 1.11 |
| Maximum drawdown | -14.28% |
| Total return | 121.70% |
| Final portfolio value | $2.22M |

## Strategy

**Universe.** Country ETFs for Singapore (EWS), Malaysia (EWM), Thailand (THD), Indonesia (EIDO), Vietnam (VNM), China (MCHI), Japan (EWJ), South Korea (EWY) and India (INDA), plus PLDT (PHI) as a Philippines proxy, the S&P 500 (SPY) and gold (GLD).

**Signal.**
- Blended momentum: 20% 1-month, 50% 3-month and 30% 6-month price change.
- Risk adjustment: momentum divided by 21-day realized volatility.
- Market-neutral component: each ETF's momentum net of its beta to SPY, combined 50/50 with the risk-adjusted signal.

**Positions.** Rebalanced monthly. Long the top 4 and short the bottom 4 ranked assets, equally weighted, at 6x gross position sizing.

**Risk overlays.**
- Volatility regime: exposure is cut to 30% in high-volatility months and raised to 150% in low-volatility months.
- Market state: fast, medium and slow momentum classify each month as strong bull, weak bull, early correction, deep correction, early rebound or confirmed rebound. Exposure is scaled up in bull and rebound states and weakening longs are trimmed in corrections.
- Global trend filter: exposure is reduced by 30% when SPY's 6-month trend is negative.

## How the strategy evolved

| Step | Change | Outcome |
| --- | --- | --- |
| 1 | USD/SGD currency sub-fund | Returns too small to justify; dropped |
| 2 | Long-only, top 2 of 6 SEA ETFs, 1/6/12-month lookbacks | Longer lookbacks peaked higher but finished lower |
| 3 | 3-month lookback from 2008 | Negative returns; a realistic baseline |
| 4 | Volatility-adjusted momentum, then long/short | Lower drawdown, still negative |
| 5 | Global market regime filter | Large drawdown reduction |
| 6 | Blended lookbacks and fast/slow market states | Drawdown near zero, but returns too low |
| 7 | Higher leverage, 4 long / 4 short, rebound sizing | Returns rise steadily, Sharpe approaches zero |
| 8 | Medium-momentum market states, wider universe, market-neutral signal | Sharpe above 1 |

## Repository contents

| File | Description |
| --- | --- |
| [`AsiaGlobalMacro.ipynb`](AsiaGlobalMacro.ipynb) | Full notebook with code, commentary and outputs |
| [`AsiaGlobalMacroPDF_NO CODE.pdf`](AsiaGlobalMacroPDF_NO%20CODE.pdf) | Notebook export with code hidden, for reading the narrative only |
| [`QuantTradingFinalProject.pdf`](QuantTradingFinalProject.pdf) | Notebook export with code |

## Running the notebook

1. Install the dependencies (some are imported but not used by the final strategy):

   ```bash
   pip install pandas numpy matplotlib alpha_vantage scikit-learn backtrader backtesting yfinance
   ```

2. Get a free API key from [Alpha Vantage](https://www.alphavantage.co/support/#api-key) and define it before running the data cells:

   ```python
   api_key = "YOUR_ALPHA_VANTAGE_KEY"
   ```

3. Run the cells in order. Later cells reuse variables from earlier ones. The free Alpha Vantage tier is rate limited, so you may need to uncomment the `time.sleep` calls.

## Caveats

This is a class project, not investment advice. The parameters were tuned on the same period they were tested on, so the results are in-sample and likely overstate live performance. The backtest does not model transaction costs, slippage or ETF liquidity, and prices come from Alpha Vantage daily closes.

## Author

Prashanth Panicker
