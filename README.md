# The Impossibility of Shared Density Forecasts and Their Repair by Error Feedback

Data specification for the manuscript submitted to *Expert Systems with Applications*.

## Sources

The 100 equities are split- and dividend-adjusted daily closes from Yahoo Finance, obtained
through the yfinance interface. The two cryptocurrency pairs, BTC-USD and ETH-USD, are daily
candles from the Coinbase Exchange public market-data API. Both were retrieved on
29 April 2026.

## Why the price series are not included

The providers' terms of use prohibit redistribution. Yahoo also revises adjusted closes
retroactively when splits, dividends, or restatements are processed late, so a panel rebuilt
from the same sources at a later date need not reproduce the one used in the paper.

## Files

`asset_universe.csv` — the 102 assets and their sector assignments.

`evaluation_dates.csv` — the 339 NYSE trading days of the evaluation window, 2024-11-15 to
2026-03-26.
