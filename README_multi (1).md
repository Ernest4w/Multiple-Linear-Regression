# Multiple Linear Regression - Multi-Channel Marketing Analysis

**Course:** 3MTT AI and Machine Learning - NextGen Cohort
**Author:** Ekemini Ernest
**Date:** June 2026

---

## Project Overview

This project builds a Multiple Linear Regression model to predict Sales from multiple marketing channels simultaneously (TV, Radio, Social Media) plus Influencer type. It checks for multicollinearity using VIF, validates OLS assumptions, interprets each coefficient in business context (holding all other variables constant), and delivers a prioritised budget recommendation.

---

## Environment Setup

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook multiple_regression_analysis.ipynb
```

---

## Dataset Description

| Column | Type | Description |
|---|---|---|
| TV | Categorical (Low/Medium/High) | TV advertising budget category |
| Radio | Numeric (float) | Radio advertising spend |
| Social_Media | Numeric (float) | Social media advertising spend |
| Influencer | Categorical (Nano/Micro/Macro/Mega) | Influencer type used |
| Sales | Numeric (float) | Target variable - total sales |

- **Records:** 572 rows, 0 missing values
- **Encoding:** TV ordinal (Low=1, Medium=2, High=3); Influencer one-hot encoded (Macro = reference)

---

## OLS Regression Summary Table

> Dep. Variable: Sales | N=572 | R-squared=0.9041 | Adj R-squared=0.9031

| Variable | Coefficient | Std Error | t-Statistic | P-Value | CI Lower | CI Upper | Significant? |
|---|---|---|---|---|---|---|---|
| const | -13.9135 | 3.7601 | -3.7004 | 2.36e-04 | -21.2989 | -6.5281 | *** |
| TV | 77.4451 | 2.4629 | 31.4452 | **3.22e-126** | 72.6076 | 82.2826 | *** |
| Radio | 2.9640 | 0.2347 | 12.6311 | **2.17e-32** | 2.5031 | 3.4249 | *** |
| Social_Media | -0.1469 | 0.6757 | -0.2175 | 0.8279 | -1.4741 | 1.1802 | NOT significant |
| Inf_Mega | 2.6192 | 3.4557 | 0.7580 | 0.4488 | -4.1683 | 9.4068 | NOT significant |
| Inf_Micro | 2.9769 | 3.3757 | 0.8819 | 0.3782 | -3.6535 | 9.6074 | NOT significant |
| Inf_Nano | 0.7448 | 3.3431 | 0.2228 | 0.8238 | -5.8215 | 7.3112 | NOT significant |

| Metric | Value |
|---|---|
| R-Squared | 0.9041 |
| Adjusted R-Squared | 0.9031 |
| F-Statistic | 761.02 |
| F p-value | 7.16e-283 |

**Significance codes:** *** p<0.001 | ** p<0.01 | * p<0.05 | ns = not significant

---

## VIF Results (Multicollinearity Check)

| Variable | VIF | Assessment |
|---|---|---|
| TV | 2.83 | Low - OK |
| Radio | 3.47 | Low - OK |
| Social_Media | 1.67 | Low - OK |
| Inf_Mega | 1.59 | Low - OK |
| Inf_Micro | 1.62 | Low - OK |
| Inf_Nano | 1.63 | Low - OK |

**Conclusion: All VIF values are below 5. No significant multicollinearity detected.**

---

## Coefficient Interpretation (Business Language)

- **TV (coef=77.45, p<0.0001):** Holding Radio and Social Media spend constant, moving TV budget up one category (Low to Medium, or Medium to High) is associated with a 77.45-unit increase in Sales. **Strongest driver.**
- **Radio (coef=2.96, p<0.0001):** Holding TV and Social Media constant, each 1-unit increase in Radio spend is associated with a 2.96-unit increase in Sales. **Strong secondary driver.**
- **Social Media (coef=-0.15, p=0.828):** Holding TV and Radio constant, Social Media spend has NO statistically significant effect on Sales. **Recommend reallocation.**
- **Influencer type:** None of the influencer categories are statistically significant. Influencer type does not independently drive Sales once TV and Radio are accounted for.

---

## Visualizations

### Figure 1 - Distribution of All Variables
![alt text](<distribution of all variables 1.png>)
### Figure 2 - Categorical Predictors vs Sales (Boxplots)
![alt text](<categorical predictors vs sales.png>)
### Figure 3 - Numeric Predictors vs Sales (Scatter Plots)
![alt text](<numeric predictors vs sales.png>)
### Figure 4 - Correlation Matrix
![alt text](<correlation matrix numeric predictors.png>)

### Figure 5 - VIF Chart (Multicollinearity Check)
![alt text](<variance inflation factors VIF.png>)
### Figure 6 - Actual vs Predicted Sales
![alt text](<actual vs predicted sales.png>)

### Figure 7 - Diagnostic Plots (Assumption Checking)
![alt text](<regression diagnostic plots.png>)
### Figure 8 - Coefficient Plot with 95% Confidence Intervals
![alt text](<regression cofficients with 95% cl.png>)

---

## Assumption Validation

| Assumption | Plot | Result |
|---|---|---|
| Linearity | Residuals vs Fitted | PASSED - random scatter around 0 |
| Normality | Q-Q Plot | PASSED - follows diagonal line |
| Homoscedasticity | Scale-Location | PASSED - consistent spread |

---

## Business Recommendation

| Priority | Channel | Coefficient | P-Value | Action |
|---|---|---|---|---|
| 1 | TV | 77.4451 | < 0.0001 | Maximise budget |
| 2 | Radio | 2.9640 | < 0.0001 | Maintain and grow |
| 3 | Social Media | -0.1469 | 0.8279 | Reallocate to TV/Radio |
| - | Influencer | Not significant | > 0.05 | Review strategy |

**The model explains 90.3% of Sales variation (Adj R2=0.9031).
TV advertising is the dominant channel. Social Media and Influencer type
are not statistically significant predictors of Sales in this dataset.**

---

## Project Structure

```
multiple-regression-analysis/
|-- multiple_regression_analysis.ipynb
|-- marketign_sales_data.csv
|-- README.md
```
