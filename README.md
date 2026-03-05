📊 Marketing Promotion A/B Testing Analysis
🔎 Project Overview

This project analyzes the effectiveness of three marketing promotion strategies on store sales performance. Using statistical hypothesis testing (ANOVA and post-hoc analysis), the goal is to determine whether promotion type significantly impacts weekly sales and identify the most effective strategy.

🎯 Business Problem

The company implemented three different promotion strategies across multiple stores and markets.

Management wants to answer:

Do different promotions lead to significantly different sales?

Which promotion performs best?

Does promotion effectiveness vary by market size or store characteristics?

📁 Dataset Description

The dataset contains weekly sales data with the following columns:

Column	Description
MarketID	Market identifier
MarketSize	Size of market (Small, Medium, Large)
LocationID	Store location ID
AgeOfStore	Store age (years)
Promotion	Promotion type (1, 2, 3)
week	Week number
SalesInThousands	Weekly sales (in thousands)
🧪 Methodology
1️⃣ Exploratory Data Analysis (EDA)

Checked dataset structure (df.info())

Examined summary statistics (df.describe())

Compared mean sales per promotion

Visualized sales distribution using:

Boxplots

Mean + Confidence Interval plots

Weekly trend line charts

2️⃣ Assumption Testing (ANOVA Requirements)

Before performing ANOVA:

Normality Test → Shapiro-Wilk Test

Homogeneity of Variance → Levene’s Test

This ensures ANOVA assumptions are reasonably satisfied.

3️⃣ One-Way ANOVA

Performed one-way ANOVA to test:

H₀: All promotion means are equal
H₁: At least one promotion mean differs

Result:

Significant F-statistic

p-value < 0.05
→ Promotions are not all equal

4️⃣ Post-Hoc Analysis (Tukey’s HSD)

Since ANOVA only indicates that a difference exists, Tukey’s test was performed to identify:

Which specific promotion pairs differ significantly

Findings:

Promotion 2 significantly differs from Promotion 1

Promotion 2 significantly differs from Promotion 3

Promotion 1 and Promotion 3 show no significant difference

5️⃣ Effect Size (Eta Squared)

Calculated Eta Squared (η²) to measure magnitude of impact:

𝜂
2
=
𝑆
𝑆
𝑏
𝑒
𝑡
𝑤
𝑒
𝑒
𝑛
𝑆
𝑆
𝑡
𝑜
𝑡
𝑎
𝑙
η
2
=
SS
total
	​

SS
between
	​

	​


This quantifies how much variation in sales is explained by promotion type.

Interpretation:

Promotion type explains a meaningful portion of sales variability.

6️⃣ Market Size Analysis

Analyzed whether promotion effectiveness varies by market size:

Grouped by MarketSize and Promotion

Performed Two-Way ANOVA

Tested interaction effects

This provided insight into whether certain promotions perform better in specific markets.

7️⃣ Store Age Analysis

Examined relationship between store age and sales:

Correlation analysis

Scatter plots

Regression modeling

Determined whether older stores tend to generate higher revenue.

8️⃣ Weekly Trend Analysis

Analyzed sales trends over weeks:

Line plots by promotion

Stability comparison across time

This helps determine consistency of promotion performance.

9️⃣ Multiple Linear Regression

Built regression model:

SalesInThousands ~ Promotion + MarketSize + AgeOfStore

This allowed controlling for confounding variables and isolating the true impact of promotion.

📊 Key Findings

Promotion type has a statistically significant effect on sales.

Promotion 2 demonstrates superior performance.

Market size influences sales levels.

Store age shows positive correlation with sales.

Promotion effectiveness may vary by market characteristics.

💡 Business Recommendation

Based on statistical and practical analysis:

Promotion 2 should be prioritized for implementation.

Further analysis should consider cost-effectiveness of promotions.

Tailored promotion strategies may be beneficial depending on market size.

⚠️ Limitations

Dataset limited to specific time period.

External factors (seasonality, competition) not included.

Cost of promotions not considered.

🛠 Tools & Libraries Used

Python

Pandas

NumPy

SciPy

Statsmodels

Seaborn

Matplotlib

📌 Skills Demonstrated

Hypothesis Testing

ANOVA & Post-Hoc Analysis

Effect Size Calculation

Statistical Assumption Testing

Regression Modeling

Data Visualization

Business Insight Translation

