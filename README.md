# AAL Sales Data Analysis - Q4 2020

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Comprehensive sales data analysis for **Australian Apparel Limited (AAL)** to identify high/low revenue states and support data-driven expansion decisions.

![Dashboard](q4_dashboard.png)

## 📊 Project Overview

AAL, established in 2000, is a well-known clothing brand in Australia with branches across various states. This analysis examines Q4 2020 sales data to:

- Identify states generating the highest revenues
- Develop sales programs for states with lower revenues
- Provide insights for data-driven decision making

## 🔑 Key Findings

| Metric | Result |
|--------|--------|
| **Total Q4 Revenue** | $340,302,500 |
| **Top State** | VIC ($105.6M) 🏆 |
| **Lowest State** | WA ($22.2M) |
| **Top Demographic** | Men ($85.8M) |
| **Peak Period** | Morning |
| **Revenue Gap** | $83.4M |

### State Performance Ranking
1. 🏆 VIC - $105,565,000
2. NSW - $74,970,000
3. SA - $58,857,500
4. QLD - $33,417,500
5. TAS - $22,760,000
6. ⚠️ NT - $22,580,000
7. ⚠️ WA - $22,152,500

## 📁 Project Structure

```
├── AAL_Sales_Analysis.ipynb    # Main Jupyter Notebook (for submission)
├── AAL_Sales_Analysis.py       # Python script version
├── AusApparalSales4thQrt2020.csv # Source data (7,560 records)
├── README.md                   # This file
├── REPORT.md                   # Detailed analysis report
└── *.png                       # Generated visualizations
```

## 🛠️ Technologies Used

- **Python 3.8+**
- **Pandas** - Data manipulation
- **NumPy** - Numerical operations
- **SciPy** - Statistical analysis
- **Matplotlib** - Visualizations
- **Seaborn** - Statistical plotting

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
```

### Run the Analysis
```bash
# Option 1: Jupyter Notebook (Recommended)
jupyter lab
# Open AAL_Sales_Analysis.ipynb

# Option 2: Python Script
python AAL_Sales_Analysis.py
```

## 📈 Analysis Components

1. **Data Wrangling**
   - Missing value analysis using `isna()` and `notna()`
   - Min-Max normalization
   - GroupBy operations for aggregation

2. **Statistical Analysis**
   - Descriptive statistics (mean, median, mode, std dev)
   - State and demographic performance analysis
   - Weekly, monthly, quarterly reports

3. **Data Visualization**
   - Box plots for descriptive statistics
   - Seaborn distribution plots
   - State-wise and group-wise analysis charts
   - Time-of-day heatmaps
   - Interactive dashboard

## 📊 Visualizations

| Chart | Description |
|-------|-------------|
| `boxplot_sales_units.png` | Sales & Units distribution |
| `distribution_sales.png` | Sales distribution by demographic |
| `statewise_demographic_sales.png` | State-wise sales by group |
| `time_of_day_analysis.png` | Peak/off-peak analysis |
| `q4_dashboard.png` | Comprehensive Q4 dashboard |

## 💡 Recommendations

### For Low Revenue States (WA, NT, TAS)
- Launch targeted promotional campaigns
- Increase brand awareness through local advertising
- Consider region-specific pricing strategies
- Partner with local influencers

### For High Revenue States (VIC, NSW, SA)
- Continue current marketing strategies
- Focus on customer retention programs
- Consider premium product line expansion

## 📝 License

This project is for educational purposes.

## 👤 Author

Created as part of data analytics coursework.
