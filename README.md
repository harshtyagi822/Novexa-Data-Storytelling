# Novexa Technologies – Data Storytelling & Business Insights Report

## Project Overview

This project performs a comprehensive **Data Storytelling & Business Insights** analysis on a multi-channel retail sales dataset covering two years (2023–2024). The analysis uses Python, Pandas, Matplotlib, and Seaborn to uncover sales and profit trends, identify top-performing products and categories, evaluate regional and segment performance, detect seasonal patterns and anomalies, and deliver actionable business recommendations.

## Business Problem

The company operates a multi-channel retail business selling office products, electronics, furniture, and technology across four regions (North, South, East, West) through three channels (Online, Retail, Wholesale). Management lacks a clear understanding of:

- Where revenue and profit are actually coming from
- Which products, categories, and regions drive performance
- When sales peak and trough throughout the year
- Why certain segments underperform
- What actions can improve profitability

## Objectives

- Analyze sales and profit trends across 2023–2024
- Identify top and bottom performing products and categories
- Evaluate regional, segment, and channel performance
- Detect seasonal patterns and important anomalies
- Calculate key business KPIs
- Generate at least 5 actionable business insights
- Provide strategic recommendations for business growth

## Dataset Description

The dataset (`dataset/sales_data.csv`) contains **5,050 order records** with **13 columns**:

| Column | Description |
|--------|-------------|
| Order_ID | Unique order identifier |
| Order_Date | Date of the order |
| Product | Product name |
| Category | Product category (Electronics, Furniture, Office Supplies, Technology) |
| Region | Geographic region (North, South, East, West) |
| Segment | Customer segment (Consumer, Corporate, Home Office) |
| Channel | Sales channel (Online, Retail, Wholesale) |
| Quantity | Number of units sold |
| Unit_Price | Price per unit after discount |
| Unit_Cost | Cost per unit |
| Discount | Discount applied |
| Sales | Total sales amount |
| Profit | Total profit amount |

## Data Cleaning

- Converted `Order_Date` to datetime format
- Handled **101 missing** `Unit_Cost` values by filling with median cost per product
- Handled **76 missing** `Discount` values by filling with 0 (no discount)
- Removed **50 duplicate** records
- Recalculated Sales and Profit for consistency
- Added derived columns: Year, Month, Quarter, Month_Name, Profit_Margin
- Final dataset: **5,000 unique orders** with 0 missing values and 0 duplicates

## Key KPIs

| KPI | Value |
|-----|-------|
| Total Sales | $2,701,203 |
| Total Profit | $918,036 |
| Total Orders | 5,000 |
| Total Units Sold | 21,809 |
| Average Order Value | $540.24 |
| Overall Profit Margin | 34.0% |
| Average Discount Applied | 5.2% |

## Analysis Performed

1. **Sales & Profit Trends**: Monthly and yearly trend analysis showing peak in August and December, lowest activity in June
2. **Category Analysis**: Electronics leads sales ($1,123,072), Office Supplies leads profit margin (41.4%)
3. **Product Analysis**: Top products include Laptop Pro 15 ($368,520), Smartphone X ($287,440), Projector HD ($237,240)
4. **Regional Analysis**: North leads sales ($801,286), East leads profit margin (34.3%)
5. **Segment Analysis**: Consumer leads sales ($1,076,875), Home Office leads profit margin (35.3%)
6. **Channel Analysis**: Online leads sales ($1,108,555), followed by Retail ($898,080) and Wholesale ($694,568)
7. **Seasonal Patterns**: August is peak month ($596.54 avg), June is lowest ($509.31 avg)
8. **Anomaly Detection**: 465 orders (9.3%) with discounts ≥15% show 24.8% margin vs 34.0% overall; 384 sales outliers identified via IQR method

## Key Business Insights

1. **Profitability Improved Despite Sales Decline**: Sales declined 1.4% from 2023 to 2024, but profit grew 0.1% with margin improving from 33.7% to 34.2%
2. **Electronics Dominates Revenue**: $1,123,072 in sales (41.6% of total), driven by Laptop Pro 15 and Smartphone X
3. **Seasonal Peak in August, Not Q4**: August is peak month; Q4 2024 dropped 25% from Q4 2023
4. **North Region Leads Sales, East Leads Margin**: North at $801,286 sales; East at 34.3% margin
5. **Home Office Segment is Most Profitable**: 35.3% margin vs Consumer at 34.1%
6. **Discounts Erode Profitability**: Orders with ≥15% discount show 24.8% margin vs 34.0% overall
7. **Online Channel is the Growth Engine**: $1,108,555 in sales, confirming digital commerce importance

## Recommendations

1. **Optimize Inventory for Peak Seasons**: Stock up on top-selling electronics ahead of August and December peaks
2. **Investigate Q4 2024 Decline**: Analyze the 25% drop in Q4 2024 sales to identify root causes
3. **Expand Home Office Segment**: Target home-based businesses and remote workers
4. **Target West Region Growth**: Run targeted marketing campaigns for the underperforming West region
5. **Review Discount Strategy**: Cap discounts at 10% and implement approval workflows for higher discounts
6. **Promote High-Margin Office Supplies**: Bundle with electronics purchases to improve overall margins
7. **Invest in Online Channel**: Enhance e-commerce platform and digital marketing
8. **Monitor Underperforming Products**: Evaluate low-sales products for discontinuation or repositioning

## Tools & Technologies

- **Python 3.12**
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Interactive analysis environment
- **ReportLab** – PDF report and presentation generation

## Project Structure

```text
Novexa-Task-9/
│
├── dataset/
│   └── sales_data.csv              # Raw sales dataset (5,050 records)
│
├── analysis/
│   └── data_storytelling_analysis.ipynb  # Complete analysis notebook
│
├── report/
│   └── Business_Insights_Report.pdf      # Detailed business report
│
├── presentation/
│   └── Business_Insights_Presentation.pdf # 9-slide presentation
│
├── images/
│   ├── monthly_trends.png          # Monthly sales & profit trends
│   ├── yearly_comparison.png       # Year-over-year comparison
│   ├── category_performance.png    # Category sales & margins
│   ├── top_products.png            # Top 10 products by sales
│   ├── bottom_products.png         # Bottom 10 products by sales
│   ├── region_performance.png      # Regional sales & margins
│   ├── segment_performance.png     # Segment sales & margins
│   ├── channel_performance.png     # Channel sales
│   ├── seasonal_patterns.png       # Seasonal patterns
│   ├── quarterly_trends.png        # Quarterly performance
│   ├── discount_profit_analysis.png # Discount vs profit relationship
│   └── correlation_matrix.png      # Correlation matrix
│
└── README.md                       # Project documentation
```

## How to Run the Notebook

1. **Install dependencies**:
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

2. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

3. **Open the notebook**:
   Navigate to `analysis/data_storytelling_analysis.ipynb` and run all cells (Kernel → Restart & Run All).

4. **Outputs**:
   - All charts are saved to the `images/` directory
   - All analysis results and insights are displayed inline in the notebook

## Deliverables

1. **`analysis/data_storytelling_analysis.ipynb`** – Complete Jupyter notebook with all analysis, charts, insights, and recommendations
2. **`report/Business_Insights_Report.pdf`** – Professional 12-section business report with actual calculated numbers
3. **`presentation/Business_Insights_Presentation.pdf`** – Concise 9-slide business presentation
4. **`README.md`** – Project documentation
5. **`dataset/sales_data.csv`** – Sales dataset used for analysis
6. **`images/`** – All charts used in the report and presentation

---

**Author**: Data Analyst Intern  
**Date**: August 2026  
**Organization**: Novexa Technologies