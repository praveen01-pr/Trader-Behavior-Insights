<div align="center">

# Trader Behavior Insights — Market Sentiment vs. Hyperliquid Performance

[![Python](https://img.shields.io/badge/Python-Data_Science-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)

</div>

## Problem & Solution

- **Problem:** Crypto traders often alter leverage and position sizing emotionally during extreme market regimes, yet the quantitative impact of Fear/Greed cycles on realized PnL is rarely measured systematically.
- **Solution:** This exploratory data science study merges **Hyperliquid** historical execution records (`hyperliquid_trades.csv`) with the **Bitcoin Fear & Greed Sentiment Index** (`fear_greed_index.csv`) to quantify how sentiment regimes correlate with trader PnL, trade frequency, and leverage exposure.

---

## Key Analytical Outputs

All generated charts and executive findings live inside `ds__PraveenPrakash_/`:
- **Sentiment vs. Profitability:** `outputs/avg_pnl_by_sentiment.png` and `outputs/pnl_vs_sentiment.png`
- **Risk & Distribution Analysis:** `outputs/leverage_vs_pnl.png`, `outputs/closed_pnl_distribution.png`, and `outputs/metrics_correlation_heatmap.png`
- **Temporal Activity & Executive Report:** `outputs/trades_over_time.png` and summarized findings in `ds__PraveenPrakash_/ds_report.pdf`

---

## Repository Structure

```text
Trader-Behavior-Insights/
├── ds__PraveenPrakash_/
│   ├── csv_files/
│   │   ├── fear_greed_index.csv
│   │   └── hyperliquid_trades.csv
│   ├── outputs/                  # Generated analytical charts (PNG)
│   ├── notebbok1.ipynb.ipynb     # Full EDA, correlation & visualization notebook
│   └── ds_report.pdf             # Executive data science report
└── README.md
```

---

## Local Setup & Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/praveen01-pr/Trader-Behavior-Insights.git
cd Trader-Behavior-Insights

# 2. Install Python analytics stack
pip install jupyter pandas numpy matplotlib seaborn

# 3. Launch Jupyter and run ds__PraveenPrakash_/notebbok1.ipynb.ipynb
jupyter notebook
```

---

## Author

- **R. Praveen Prakash** · [GitHub](https://github.com/praveen01-pr) · [Portfolio](https://praveenprakash.vercel.app) · [LinkedIn](https://www.linkedin.com/in/praveenprakash04)
