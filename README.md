# Maximizing Revenue for Taxi Drivers Through Payment Type Analysis

## Project Overview
This project focuses on identifying opportunities to maximize taxi drivers' revenue by analysing customer payment behaviour. The primary objective is to investigate whether the payment method (Card or Cash) has a statistically significant impact on fare amounts.

Using statistical analysis and hypothesis testing, the project explores fare distributions across different payment types to generate meaningful business insights that can help drivers make data-driven decisions.

## Business Problem
**Can taxi drivers maximize their revenue by encouraging customers to use a particular payment method?**

The project investigates whether card payments generate higher average fare amounts compared to cash payments and whether the observed difference is statistically significant.

## 🛠️ Tools & Technologies
- **Python:** Data analysis and statistical computing.
- **Pandas:** Data cleaning, manipulation and transformation.
- **NumPy:** Numerical computations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical data visualization.
- **SciPy:** Statistical hypothesis testing.
- **Statsmodels:** Statistical analysis and Q-Q plots.

## Analysis Performed

### 1. Data Cleaning and Preprocessing
- Loaded and explored the taxi trip dataset.
- Checked missing values and duplicate records.
- Handled missing data and prepared the dataset for analysis.
- Selected relevant columns, including fare amount and payment type.

### 2. Exploratory Data Analysis (EDA)
- Analysed the distribution of fare amounts.
- Compared fare distributions for card and cash transactions.
- Used histograms and other visualizations to understand data patterns.
- Examined descriptive statistics such as mean, median and standard deviation.
- Used Q-Q plots to assess the distribution of fare amounts.

### 3. Hypothesis Testing (Independent Two-Sample T-Test)

Applied an independent two-sample t-test to determine whether there is a statistically significant difference in average fare amounts between card and cash payments.

**Hypotheses:**

- **Null Hypothesis (H₀):** There is no significant difference in the average fare amount between card and cash payments.
- **Alternative Hypothesis (H₁):** There is a significant difference in the average fare amount between card and cash payments.

Used Welch's Two-Sample T-Test (`equal_var=False`) because the two groups may have unequal variances.

**Decision Criteria:**
- If p-value < 0.05: Reject the null hypothesis.
- If p-value ≥ 0.05: Fail to reject the null hypothesis.

## Expected Business Insights
- Identify differences in average fare amounts across
