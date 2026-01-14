# AAL Q4 2020 Sales Analysis Report

**Company:** Australian Apparel Limited (AAL)  
**Period:** Q4 2020 (October - December)  
**Analyst:** Data Science Team  
**Date:** January 2026

---

## Executive Summary

This report presents a comprehensive analysis of AAL's fourth quarter 2020 sales data across all Australian states. The analysis identifies **Victoria (VIC)** as the highest revenue-generating state with **$105.6M** in sales, while **Western Australia (WA)** shows the lowest performance at **$22.2M**, representing an **$83.4M revenue gap**.

---

## 1. Data Wrangling

### 1.1 Dataset Overview
- **Total Records:** 7,560 transactions
- **Columns:** Date, Time, State, Group, Unit, Sales
- **Period:** October 1 - December 31, 2020

### 1.2 Missing Value Analysis

Using `isna()` and `notna()` functions:

| Column | Missing Count | Missing % |
|--------|--------------|-----------|
| Date | 0 | 0.0% |
| Time | 0 | 0.0% |
| State | 0 | 0.0% |
| Group | 0 | 0.0% |
| Unit | 0 | 0.0% |
| Sales | 0 | 0.0% |

**Finding:** Dataset is clean with no missing values.

### 1.3 Recommendations for Missing Data

| Scenario | Recommended Action |
|----------|-------------------|
| Missing Sales/Unit | Median imputation (robust to outliers) |
| Missing Date/Time | Drop rows (critical for time-series) |
| Missing State/Group | Drop rows (essential for segmentation) |
| < 5% missing | Safe to drop rows |
| > 5% missing | Consider imputation strategies |

### 1.4 Data Normalization

**Method:** Min-Max Normalization (preferred for this analysis)

**Formula:** `X_normalized = (X - X_min) / (X_max - X_min)`

**Verification:**
- Unit_Normalized: Min = 0.0000, Max = 1.0000 ✅
- Sales_Normalized: Min = 0.0000, Max = 1.0000 ✅

### 1.5 GroupBy Operations

**Recommendation:** Use GroupBy for creating aggregated views across:
- State-wise analysis
- Demographic group analysis
- Time-of-day analysis

---

## 2. Data Analysis

### 2.1 Descriptive Statistics

| Statistic | Sales ($) | Units |
|-----------|-----------|-------|
| Mean | 45,013.56 | 18.01 |
| Median | 42,500.00 | 16.00 |
| Mode | 25,000.00 | 10.00 |
| Std Dev | 32,254.72 | 12.90 |
| Min | 5,000 | 2 |
| Max | 162,500 | 65 |

### 2.2 State Performance

| Rank | State | Total Sales | Status |
|------|-------|-------------|--------|
| 1 | VIC | $105,565,000 | 🏆 Top |
| 2 | NSW | $74,970,000 | Strong |
| 3 | SA | $58,857,500 | Moderate |
| 4 | QLD | $33,417,500 | Below Avg |
| 5 | TAS | $22,760,000 | ⚠️ Low |
| 6 | NT | $22,580,000 | ⚠️ Low |
| 7 | WA | $22,152,500 | ⚠️ Lowest |

### 2.3 Demographic Performance

| Group | Total Sales |
|-------|-------------|
| Men | $85,750,000 |
| Women | $85,442,500 |
| Kids | $85,072,500 |
| Seniors | $84,037,500 |

### 2.4 Monthly Report

| Month | Total Sales | Avg Sales | Transactions |
|-------|-------------|-----------|--------------|
| October | $114,290,000 | $45,353 | 2,520 |
| November | $90,682,500 | $35,985 | 2,520 |
| December | $135,330,000 | $53,702 | 2,520 |

### 2.5 Quarterly Summary

- **Total Revenue:** $340,302,500
- **Total Units Sold:** 136,121
- **Total Transactions:** 7,560
- **Best Performing State:** VIC
- **Best Performing Group:** Men
- **Peak Sales Day:** December 14, 2020

---

## 3. Data Visualization

### 3.1 Visualization Library Recommendation

**Primary Choice: Seaborn**

| Reason | Benefit |
|--------|---------|
| Statistical Focus | Built-in distribution and statistical plots |
| Pandas Integration | Direct DataFrame support |
| Professional Aesthetics | Publication-ready defaults |
| Distribution Plots | Excellent for sales pattern analysis |

### 3.2 Charts Generated

1. **Box Plots** - Descriptive statistics visualization
2. **Distribution Plots** - Sales distribution by demographics
3. **State-wise Charts** - Sales by state and demographic
4. **Time Analysis** - Peak/off-peak identification
5. **Heatmaps** - Multi-dimensional analysis
6. **Dashboard** - Comprehensive Q4 overview

---

## 4. Key Insights & Recommendations

### 4.1 High Revenue States (VIC, NSW, SA)
- Continue current marketing strategies
- Focus on customer retention programs
- Consider premium product line expansion
- Invest in loyalty programs

### 4.2 Low Revenue States (NT, TAS, WA)
- Launch targeted promotional campaigns
- Increase brand awareness through local advertising
- Consider region-specific pricing strategies
- Partner with local influencers
- Evaluate store locations and accessibility

### 4.3 Time-of-Day Strategies
- **Peak Period (Morning):** Maximize staff and inventory
- **Off-Peak (Evening):** Flash sales and limited-time offers
- Implement Next Best Offer programs

### 4.4 Hyper-Personalization Opportunities
- State-specific product recommendations
- Time-based promotional notifications
- Cross-selling based on demographic patterns

---

## 5. Conclusion

The analysis reveals significant revenue disparities across Australian states, with Victoria leading at $105.6M and Western Australia trailing at $22.2M. Strategic focus on underperforming states through targeted campaigns, local partnerships, and pricing adjustments can help bridge this $83.4M gap and support AAL's expansion objectives.

---

*Report generated using Python, Pandas, NumPy, SciPy, Matplotlib, and Seaborn*
