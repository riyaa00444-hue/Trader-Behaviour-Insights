# Trader Behavior vs Market Sentiment Analysis

## Overview
This project analyzes the relationship between trader behavior and Bitcoin market sentiment using historical trading data and the Bitcoin Fear & Greed Index. The objective is to understand how market sentiment influences profitability, risk-taking, and trading activity.

## Datasets
- **Historical Trader Data (Hyperliquid)**  
  Contains individual trade-level data including execution price, position size, trade direction, and closed PnL.

- **Bitcoin Fear & Greed Index**  
  Provides daily market sentiment classifications such as Fear, Greed, Extreme Fear, and Extreme Greed.

## Methodology
1. Loaded and cleaned both datasets.
2. Parsed mixed-format timestamps and normalized them to daily granularity.
3. Merged trader data with daily market sentiment.
4. Analyzed:
   - Average Closed PnL by sentiment
   - Risk exposure using position size (USD)
   - Trade frequency by sentiment
   - Buy vs Sell behavior across sentiment regimes

## Key Findings
- Extreme Greed phases show the highest average profitability despite smaller position sizes.
- Fear periods exhibit the highest trading activity and larger position sizes, indicating reactive trading behavior.
- Extreme Fear leads to reduced participation and lower profitability.
- Market sentiment significantly influences both risk appetite and trade direction.

## Trading Insights
- Profitability is driven more by market conditions than by aggressive position sizing.
- Overtrading during Fear does not necessarily result in better returns.
- Sentiment-aware risk management can improve trading outcomes.

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## How to Run
1. Place datasets inside the `data/` folder.
2. Open the notebook from the `notebooks/` folder.
3. Run all cells sequentially.

