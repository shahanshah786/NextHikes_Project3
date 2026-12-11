# 🛒 Retail Transaction Analysis — Exploratory Data Analysis (EDA)

**NextHikes IT Solutions | **PERSENTED BY  | **MD SHAHNSHAH

Exploratory Data Analysis of **100,000 retail transactions** (18 variables) using Python. The project covers data cleaning, feature engineering, univariate, bivariate and multivariate analysis, outlier detection, correlation analysis and statistical hypothesis testing.

---

## 📌 Objectives

- Perform univariate, bivariate and multivariate analysis
- Detect and interpret outliers (Boxplot and IQR method)
- Measure correlation between numerical variables
- Analyze skewness and kurtosis
- Run statistical hypothesis tests (T-Test, ANOVA, Chi-Square, Pearson)
- Extract business insights and recommendations

---

## 🗃️ Dataset Overview

| Item | Detail |
|---|---|
| Rows | 100,000 |
| Columns | 18 |
| Period | 2023 – 2025 |

**Columns:** `customer_id`, `age`, `gender`, `city`, `state`, `customer_segment`, `order_id`, `order_date`, `product_category`, `product_subcategory`, `product_price`, `quantity`, `discount_percentage`, `final_price`, `payment_method`, `shipping_type`, `delivery_days`, `return_status`

---

## 🔍 Analysis Workflow

1. **Setup and Data Load**
2. **Data Quality Check** — missing values, duplicates, date continuity
3. **Data Cleaning** — date conversion, text cleanup, city-state consistency
4. **Feature Engineering** — `year`, `month`, `day_name`, `return_flag`, `age_group`, `discount_bin`
5. **Time-Series Analysis** — yearly, monthly, MoM, YoY, day-wise and seasonal trends
6. **KPI Analysis**
7. **Univariate Analysis** — numerical and categorical variables
8. **Outlier Detection** — Boxplots, IQR method
9. **Bivariate Analysis** — correlation, scatter plots, comparison tables
10. **Product Performance Analysis** — category and subcategory revenue
11. **Correlation Heatmap and Multicollinearity Check**
12. **Statistical Hypothesis Testing**
13. **Multivariate Analysis**
14. **Deep Discount and Return Analysis**
15. **Skewness and Kurtosis Interpretation**
16. **Key Findings and Recommendations**

---

## 📊 Key Findings

- Total revenue is approximately **6.42 billion** (dataset currency units).
- The **top 10% of orders contribute about 26.4%** of total revenue.
- Overall **return rate is 14.81%**.
- Mean order value (**64,166**) is higher than the median (**49,752**), so the revenue distribution is **right-skewed** (skewness ≈ 0.94).
- `product_price` and `final_price` have a strong positive correlation (**r = 0.7308**).
- Higher discount levels are generally associated with lower average transaction values.
- No multicollinearity found among the independent features (no pair above 0.8).
- Outliers exist only in `final_price` and were **retained**, since they represent valid high-value orders.

### Hypothesis Test Results (α = 0.05)

| Test | Question | p-value | Result |
|---|---|---|---|
| ANOVA | Does spending differ across customer segments? | 0.1904 | Not significant |
| Independent T-Test | Does delivery time differ for Express vs Standard? | 0.3702 | Not significant |
| Chi-Square | Is product category related to return status? | 0.7906 | Not significant |
| Pearson | Are product price and final price correlated? | — | Significant (r = 0.7308) |

---

## 💡 Recommendations

- **Revenue Optimization:** Study high-value orders closely.
- **Discount Strategy:** Judge discounts by revenue, margin and volume, not by volume alone.
- **Return Management:** Track return patterns and collect customer feedback.
- **Regional Analysis:** Study high-revenue states for expansion opportunities.
- **Future Work:** Use Machine Learning to forecast sales and predict returns.

---

## ⚠️ Note

The dataset shows patterns consistent with **synthetic data** (near-uniform distributions, no significant differences across segments). Findings should be validated on real-world retail data before business decisions.

---

## 🛠️ Tech Stack

- **Python**
- **Pandas**, **NumPy** — data manipulation
- **Matplotlib**, **Seaborn** — visualization
- **SciPy** — statistical tests
- **Jupyter Notebook**

---

## 👤 Author

**Md Shahnshah**
BCA Student

🔗 GitHub: [your-username](https://github.com/your-username)
🔗 LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)
