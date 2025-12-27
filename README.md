


# ✈️ British Airways Customer Review Analysis
### Interactive Dashboard Suite with Statistical Insights

[![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![Plotly](https://img.shields.io/badge/Plotly-5.x-brightgreen.svg)](https://plotly.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Complete-success.svg)]()

---

## 📊 Project Overview

A comprehensive data science project analyzing **1,324 British Airways customer reviews** (2015-2023) across 15 countries, delivering **7 interactive Plotly dashboards** with dynamic parameter selection and rigorous statistical analysis [code_file:24].

### 🎯 Key Objectives
- Analyze 8+ years of customer satisfaction trends
- Identify critical performance gaps and opportunities
- Develop interactive visualization suite for stakeholder decision-making
- Provide data-driven recommendations for service improvement

---

## 🌟 Features

### 📈 **7 Interactive Dashboards**
1. **Executive Summary** - KPI cards with YoY trends and yearly visualizations
2. **Geographic Performance Map** - Interactive world map with 15 countries
3. **Time Series Analysis** - Monthly/yearly trends with metric selectors
4. **Operational Insights** - Aircraft, seat type, traveller breakdowns
5. **Recommendation Analysis** - Correlation heatmap and impact studies
6. **Master Dashboard** ⭐ - Comprehensive with range sliders and moving averages
7. **Multi-Metric Comparison** - All metrics overlaid comparison

### 🔧 **Dynamic Interactivity**
- ✅ Dropdown menus for instant metric switching (no page reload)
- ✅ Range sliders for custom time period selection
- ✅ Quick navigation buttons (6M, 1Y, 2Y, 3Y, All)
- ✅ Hover tooltips with detailed statistics
- ✅ Clickable legends for series toggling
- ✅ Zoom and pan capabilities
- ✅ Responsive visualizations

---

## 📉 Critical Findings

Based on comprehensive statistical analysis [code_file:26]:

### ⚠️ **Declining Satisfaction Trend**
- **-0.22 points/year** decline (statistically significant: p=0.0448)
- **2023 rating: 2.66/10** (down 24% from 2022)
- **R² = 0.52** - moderate trend fit explaining 51.6% variance

### 🔗 **Service Correlations**
- **Cabin Staff ↔ Food & Beverages: r=0.720** (strongest)
- **Food ↔ Value for Money: r=0.720**
- **Seat Comfort ↔ Value: r=0.690**

### 💼 **Business Traveller Risk**
- **Lowest recommendation rate: 25.3%** (critical for corporate accounts)
- High-value segment showing highest dissatisfaction

### 🌍 **Geographic Variance**
- **Best: Singapore (5.27)** | **Worst: Belgium (2.40)**
- **119% performance gap** across routes

---

## 🚀 Quick Start

### Prerequisites
```

Python 3.12+
pip install plotly pandas numpy scipy

```

### Installation
```


# Clone repository

git clone https://github.com/yourusername/ba-review-analysis.git
cd ba-review-analysis

# Install dependencies

pip install -r requirements.txt

# Open dashboards (no server needed - standalone HTML)

# Double-click any .html file in browser

```

### 📂 Project Structure
```

ba-review-analysis/
├── 1_executive_summary_dashboard.html
├── 2_geographic_performance_map.html
├── 3_time_series_dashboard.html
├── 4_operational_insights_dashboard.html
├── 5_recommendation_analysis_dashboard.html
├── 6_master_interactive_dashboard.html ⭐ (PRIMARY)
├── 7_multi_metric_comparison.html
├── data/
│   ├── ba_reviews.csv
│   ├── yearly_analysis.csv
│   ├── monthly_trends.csv
│   ├── seat_type_analysis.csv
│   ├── traveller_type_analysis.csv
│   ├── aircraft_analysis.csv
│   └── country_analysis.csv
├── british_airways_report.tex (LaTeX Report)
├── DASHBOARD_SUITE_README.txt
├── statistical_analysis_summary.txt
└── README.md

```

---

## 📊 Dataset Overview

| Dimension | Coverage |
|-----------|----------|
| **Total Reviews** | 1,324 verified reviews |
| **Time Period** | 2015-2023 (9 years, 88 months) |
| **Countries** | 15 across 5 continents |
| **Aircraft Types** | 10 models (Boeing, Airbus) |
| **Seat Classes** | First, Business, Premium Economy, Economy |
| **Traveller Types** | Solo, Couple, Family, Business |
| **Metrics** | 7 service dimensions + overall rating |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| **Python 3.12** | Core programming language |
| **Plotly 5.x** | Interactive visualizations |
| **Pandas** | Data manipulation & analysis |
| **NumPy** | Numerical computations |
| **SciPy** | Statistical analysis (regression, correlation) |
| **HTML/JavaScript** | Dashboard interactivity |

---

## 📖 Usage Guide

### Dashboard Navigation

**Start with:** `6_master_interactive_dashboard.html` (recommended)

**Interactive Controls:**
1. **Dropdown Menu** (top-left) - Select metric (Overall Rating, Seat Comfort, etc.)
2. **Range Slider** (bottom) - Drag to select custom time period
3. **Quick Buttons** - Click 6M, 1Y, 2Y, 3Y, or All for preset ranges
4. **Hover** - Mouse over data points for detailed tooltips
5. **Legend** - Click items to show/hide specific series
6. **Zoom** - Click and drag on chart area

### Metric Selection
Available metrics across dashboards:
- Overall Rating (1-10 scale)
- Seat Comfort (1-5)
- Cabin Staff Service (1-5)
- Food & Beverages (1-5)
- Ground Service (1-5)
- Value for Money (1-5)
- Entertainment (1-5)
- Recommendation Rate (%)

---

## 📈 Statistical Analysis Highlights

### Temporal Trend Analysis
- **Linear Regression:** y = -0.2188x + 444.78
- **Peak Year:** 2020 (4.88 rating) - COVID selective service
- **Lowest Year:** 2023 (2.66 rating) - 45% below peak

### Seat Class Performance
| Class | Avg Rating | Rec % | Reviews |
|-------|-----------|-------|---------|
| First Class | 4.39 | 43.7% | 87 |
| Economy | 4.36 | 41.2% | 604 |
| Premium Economy | 4.22 | 43.9% | 132 |
| Business | 3.93 | 45.3% | 501 |

**Finding:** Minimal differentiation between premium and economy (0.03 points)

### Top Aircraft Performance
1. **Boeing 747-400:** 4.69 (97 reviews, 40.2% rec)
2. **Boeing 747:** 4.43 (67 reviews, 26.9% rec)
3. **Boeing 787:** 4.40 (55 reviews, 45.5% rec) ⭐ Highest recommendation

---

## 💡 Key Recommendations

### Immediate Actions (0-3 months)
- ✅ Emergency service quality audit
- ✅ Business traveller task force
- ✅ Staff retraining program

### Short-Term (3-6 months)
- ✅ Premium class value proposition redesign
- ✅ Route-specific improvements (Belgium, UAE, Germany)
- ✅ Food service overhaul

### Long-Term (12+ months)
- ✅ Fleet modernization (prioritize Boeing 787)
- ✅ Digital transformation initiatives
- ✅ Real-time feedback system

---

## 📄 Documentation

- **LaTeX Report:** `british_airways_report.tex` (60+ pages academic report) [code_file:27]
- **Statistical Summary:** `statistical_analysis_summary.txt` [code_file:26]
- **Dashboard Guide:** `DASHBOARD_SUITE_README.txt`
- **Compilation Guide:** `LATEX_COMPILATION_GUIDE.txt` [code_file:28]

---

## 🎓 Academic Applications

This project demonstrates:
- **Data Science Pipeline:** CRISP-DM methodology
- **Statistical Rigor:** Hypothesis testing, regression, correlation
- **Visualization Design:** Interactive dashboard best practices
- **Business Intelligence:** Actionable insights from data

Suitable for:
- Data Science portfolios
- Academic coursework submissions
- Business analytics case studies
- Interview project presentations

---

## 🤝 Contributing

Contributions welcome! Areas for enhancement:
- Sentiment analysis of text reviews
- Predictive modeling (ARIMA, Prophet)
- Real-time data integration
- Mobile-responsive design
- Additional statistical tests


</div>
```




