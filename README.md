# Trader Performance vs Market Sentiment Analysis

## Objective
This project analyzes how Bitcoin market sentiment (Fear/Greed) relates to trader behavior and performance on Hyperliquid. The goal is to identify behavioral patterns and derive actionable trading strategies.

---

## Datasets Used
1. Bitcoin Market Sentiment Dataset (Fear/Greed classification)
2. Hyperliquid Historical Trader Data

---

## Methodology
- Data cleaning and preprocessing
- Timestamp conversion and daily alignment
- Creation of key metrics:
  - Daily PnL
  - Win rate
  - Trade frequency
  - Leverage distribution
- Sentiment-based performance comparison
- Segment-level behavioral analysis

---

## Key Insights
- Fear regimes show **26.4% higher trade activity** compared to Greed.
- PnL volatility is **3.46% higher** during Fear periods.
- Average PnL during Fear (₹5328.82) is **60.6% higher** than Greed (₹3318.10).
- Win rate increases by **5.9%** during Fear regimes.

---

## Strategy Recommendations
1. Implement volatility-adjusted position sizing during high-activity Fear regimes.
2. Introduce trade-frequency monitoring to control behavioral overexposure.
3. Use sentiment as a regime filter for capital allocation instead of directional prediction.

---

## How to Run
Install required packages and run the notebook:

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook
```
## Open the notebook file and run all cells sequentially to reproduce the analysis and results.
