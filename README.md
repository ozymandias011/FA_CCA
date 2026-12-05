# Financial Analytics (FA_CCA) by Harsh Kumar (1BY23CB021)

Market data cleaning, return analysis, portfolio risk metrics, anomaly detection, and visualizations built with Snowflake SQL and Python.

## Instruments & Coverage
- **Equities:** `BAJAJ-AUTO`, `GAIL`, `ITC`, `ONGC`, `TATACONSUM`
- **Benchmark & Crypto:** `NSEI` (NIFTY 50), `ETH_USD`
- **Date Range:** `2022-11-01` to `2025-10-31` (742 shared trading sessions; 741 daily log-return observations)

## Repository Structure
```text
FA_CCA/
├── FA_Snowflake.sql          # Snowflake DDL, views (CLEAN_PRICES, COMMON_RETURNS, STOCK_ANOMALIES), and analytical queries
├── FA_CCA_21.ipynb           # Python analysis and visualization notebook
├── all_prices.csv            # Raw OHLCV dataset across all 7 instruments (5,548 rows)
└── Outputs/
    ├── Graph/                # Generated charts (correlation heatmap, base-100 performance, portfolio simulation, ONGC rolling volatility)
    └── Tabels/               # 19 exported CSV tables from the SQL views and queries
```

## Key Analyses Included
- **Data Cleaning & Audit:** Deduplication, forward-filling (`CLEAN_PRICES`), and shared-date log-return alignment (`COMMON_RETURNS`).
- **Descriptive & Relative Performance:** Summary statistics (mean, median, volatility, skewness, excess kurtosis), Base-100 indexing, and `ONGC` October 2025 OHLC data.
- **Portfolio & Market Risk:** Correlation/covariance matrices, annualized return & volatility, CAPM betas vs. `NSEI`, and `ONGC` 30-session rolling volatility.
- **Risk & Anomaly Detection:** `BAJAJ-AUTO` 1-day/8-day Historical and Normal VaR, baseline vs. stressed credit expected loss, Z-score return anomalies (`|Z| > 3`), and `ETH_USD` volatility comparison.
