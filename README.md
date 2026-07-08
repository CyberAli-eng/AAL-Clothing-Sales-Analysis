# AAL Clothing Sales Analysis (Q4 2020)

An end-to-end data science sales analysis for **AAL**, a well-known clothing brand in Australia. The goal of this project is to analyze transactional sales data from the fourth quarter of 2020 to provide actionable, data-driven insights for the CEO and the Head of Sales & Marketing (S&M). The findings help identify high-revenue states and design targeted sales programs for underperforming regions.

---

## Project Structure

```
├── data/
│   └── AusApparalSales4thQrt2020.csv     # Raw sales dataset (7,560 rows)
├── notebook/
│   └── solution.ipynb                   # Jupyter Notebook with full step-by-step analysis
├── README.md                            # Project documentation (this file)
└── requirements.txt                     # Package dependencies
```

---

## Technical Stack & Libraries

The analysis is implemented in Python using the following industry-standard libraries:
- **Pandas**: Data manipulation, cleaning, formatting, and aggregations.
- **NumPy**: Numerical operations.
- **SciPy**: Statistical testing (One-Way ANOVA).
- **Matplotlib & Seaborn**: Data visualizations and premium-grade dashboards.
- **Scikit-Learn**: Min-Max scaling for normalization.

---

## Step-by-Step Analysis Workflow

The analysis is broken down into four core phases inside [notebook/solution.ipynb](notebook/solution.ipynb):

### Phase 1: Data Wrangling
1. **Missing Data Inspection**: Evaluated columns using `.isna()` and `.notna()` to ensure data integrity (found 0 nulls). Provided standard recommendations for handling missing or incorrect data (dropping vs. imputation).
2. **Whitespace Cleaning**: Stripped leading/trailing whitespaces in categorical columns (`State`, `Group`, `Time`) discovered during manual inspection.
3. **Date Processing**: Parsed raw date strings into standard Python `datetime` objects.
4. **Data Normalization**: Normalized continuous columns (`Unit` and `Sales`) to the range $[0, 1]$ using Min-Max scaling.
5. **GroupBy Insights**: Discussed the architectural utility of the `groupby()` function for memory-efficient data chunking (splitting) and merging.

### Phase 2: Data Analysis
1. **Descriptive Statistics**: Calculated mean, median, mode, and standard deviation for the `Sales` and `Unit` columns.
2. **Performance Identification**: Identified the highest and lowest revenue-generating demographic groups and states.
3. **Statistical Significance Testing**: Executed a One-Way ANOVA test (`scipy.stats.f_oneway`) to verify if the differences in sales volumes across states and demographics are statistically significant.
4. **Timeframe Reporting**: Generated aggregated tables for weekly, monthly, and quarterly performance.

### Phase 3: Data Visualization
Constructed a premium visualization suite using Seaborn including:

- **Box plots & Distribution plots (with KDE)** for descriptive statistics.

![box plot](scratch_plots/box_plots.png)  ![distribution plot](scratch_plots/dist_plots.png)

- **State-wise and Group-wise bar plots** to analyze product performance by geography and demographics.

![state-wise plot](scratch_plots/state_wise_demographics.png)  ![group-wise plot](scratch_plots/group_wise_states.png)

- **Time-of-the-day analysis** to find peak and off-peak periods.

![time plot](scratch_plots/time_of_day.png)

- **C-Suite Dashboard** combining:
  - Daily Sales Trend (Line Plot)
  - Weekly Sales Volume (Bar Plot)
  - Monthly Sales Volume (Bar Plot)
  - Quarterly State Share (Pie Chart)

![c-suite dashboard](scratch_plots/dashboard.png)

### Phase 4: Strategic S&M Recommendations
Formulated C-suite recommendations including:
- Targeted regional geofenced campaigns for underperforming states (WA, NT, TAS).
- Family-oriented marketing messaging (justified by ANOVA statistical uniformity across demographics).
- Timing promotional pushes (newsletter drops, app push notifications) at peak hours (Morning/Afternoon).
- Holiday stocking adjustments to support the December surge.

---

## Core Findings Summary

- **Total Q4 Sales**: **$340,302,500 AUD** across **136,121 units**.
- **Pricing**: AAL has a uniform pricing model where every unit sold is priced at exactly **$2,500 AUD** (`Sales / Unit = 2500` for all 7,560 rows).
- **Location Variance (ANOVA)**: Differences in sales across states are **highly statistically significant** ($p \approx 0.0$). **Victoria (VIC)** leads with **$105,565,000 AUD** (31.0% share), while **Western Australia (WA)** lags at **$22,152,500 AUD** (6.5% share).
- **Demographics (ANOVA)**: Sales volumes across demographics are **not statistically significant** ($p \approx 0.838$). Products perform nearly equally across Men ($85.75M), Women ($85.44M), Kids ($85.07M), and Seniors ($84.04M).
- **Temporal Volume**: Peak sales occur in the Morning and Afternoon. December is the peak month ($135.3M), showing a **49% increase** over November ($90.6M).

---

## How to Set Up and Run

1. **Install Dependencies**:
   Ensure you have Python 3.10+ installed. Open a terminal/command prompt in this project folder and run:
   ```bash
   pip install -r requirements.txt
   ```

2. **Open the Notebook**:
   Launch JupyterLab or Jupyter Notebook:
   ```bash
   jupyter lab
   ```
   Or open the workspace in **VS Code** with the Jupyter extension enabled.

3. **Execute Cells**:
   Open `notebook/solution.ipynb` and run the code cells one by one to see the results and plots.
