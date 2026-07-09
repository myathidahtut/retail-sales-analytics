# Retail Sales Analytics

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge" alt="Seaborn" />
</p>

**MSc Data Science & AI coursework (AI Application module)**

Exploratory data analysis on retail transaction data, framed as a data-science-consultant engagement: answer five business questions from raw transaction records and translate the findings into recommendations.

## Business questions answered

1. What are the peak hours of purchasing?
2. What are the best-selling categories?
3. Which customers spend the most?
4. What are the most-used payment methods?
5. Are there seasonal trends in sales?

## Key findings

- **Peak hours**: 11am is the single busiest hour; 3–7pm is a stable secondary window.
- **Payment methods**: cash-on-delivery accounts for 95.3% of transactions vs. 1.8% credit — the business is overwhelmingly offline/cash-dependent.
- **Seasonal trend**: October sales roughly double the average month, coinciding with Thadingyut (the Festival of Lights) — a Myanmar-market retail calendar effect.
- Top-spender and best-selling-category breakdowns were also produced, with anomalous/anonymous customer entries filtered out of the leaderboard.

This analysis is also the source data/methodology behind [AuraIntelligenceSuite](https://github.com/myathidahtut/AuraIntelligenceSuite), an interactive client-side dashboard built to visualize the same questions.

## Tools

Python, pandas, NumPy, Seaborn, Matplotlib, Plotly

## Run it locally

```bash
pip install -r requirements.txt
jupyter notebook retail_sales_analytics.ipynb
```
