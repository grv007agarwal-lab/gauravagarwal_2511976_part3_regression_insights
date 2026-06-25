# Model Equations

## Overview

The purpose of this analysis was to identify the business factors that influence monthly sales performance across retail stores. Both simple and multiple regression models were developed and evaluated.

---

# Simple Regression Model

## Model 1: Footfall and Monthly Sales

### Equation

[
Monthly\ Sales = 446,410.58 + 35.678(Footfall)
]

### Business Interpretation

* The intercept (446,410.58) represents the estimated monthly sales when footfall is zero.
* The footfall coefficient (35.678) indicates that each additional customer visit is associated with approximately ₹35.68 in additional monthly sales.

### Business Meaning

Stores that attract more customers generally generate higher revenue. Customer traffic is therefore a key driver of sales performance.

---

# Multiple Regression Model

## Final Model Equation

[
Monthly\ Sales =
132,989.30

* 1.1756(Marketing\ Spend)
* 33.6539(Footfall)
* 2923.06(Inventory\ Availability%)
* 13174.61(Region_South)
  ]

### Variables Included

#### Dependent Variable

* Monthly Sales

#### Independent Variables

* Marketing Spend
* Footfall
* Inventory Availability Percentage
* Region_South (Dummy Variable)

---

# Explanation of Each Coefficient

## Intercept

### Coefficient

132,989.30

### Business Meaning

The intercept represents the estimated sales level when all predictors equal zero and the store belongs to the reference region.

Because stores cannot realistically operate with zero customers, zero inventory availability, and zero marketing spend, the intercept serves primarily as a starting point for the prediction equation.

---

## Marketing Spend

### Coefficient

1.1756

### Business Meaning

For every additional ₹1 invested in marketing, monthly sales are expected to increase by approximately ₹1.18, assuming all other factors remain constant.

This suggests that marketing activity contributes positively to revenue generation.

---

## Footfall

### Coefficient

33.6539

### Business Meaning

Each additional customer visit is associated with approximately ₹33.65 additional monthly sales.

This is the strongest predictor in the model, indicating that increasing store traffic can significantly improve sales performance.

---

## Inventory Availability Percentage

### Coefficient

2923.06

### Business Meaning

For every one-percentage-point increase in inventory availability, monthly sales increase by approximately ₹2,923.

Stores with higher product availability are more likely to satisfy customer demand and avoid lost sales opportunities.

---

## Region_South Dummy Variable

### Coefficient

13,174.61

### Business Meaning

Stores located in the South region generate approximately ₹13,175 more monthly sales than stores in the reference region, after accounting for marketing spend, footfall, and inventory availability.

This suggests that regional factors may influence store performance.

---

# Dummy Variable Explanation

## Why Dummy Variables Were Created

Regression models require numerical inputs. Since region is a categorical variable, dummy variables were created to allow the model to measure regional differences in sales performance.

---

## Dummy Variable Used

### Region_South

| Region        | Region_South |
| ------------- | ------------ |
| South         | 1            |
| Other Regions | 0            |

---

## Reference Category

The reference category is:

**Non-South Stores**

When Region_South = 0, the store belongs to the reference group.

The coefficient for Region_South therefore measures the difference in sales between South-region stores and the reference category.

---

# Final Model Selected

## Selected Model

Multiple Regression Model

[
Monthly\ Sales =
132,989.30

* 1.1756(Marketing\ Spend)
* 33.6539(Footfall)
* 2923.06(Inventory\ Availability%)
* 13174.61(Region_South)
  ]

---

# Reason for Selecting the Final Model

The multiple regression model was selected because it provides the strongest explanation of monthly sales performance.

### Comparison

| Model                        | R-Squared |
| ---------------------------- | --------: |
| Simple Regression (Footfall) |     0.736 |
| Multiple Regression          |     0.807 |

### Why the Multiple Regression Model Was Chosen

1. It explains approximately 80.7% of the variation in monthly sales.
2. It incorporates multiple business drivers rather than relying on a single factor.
3. All included variables are statistically significant at the 5% significance level.
4. The model provides actionable insights for marketing, inventory management, and regional planning.
5. It delivers more accurate sales predictions than the simple regression model.

---

# Key Business Insights

* Footfall is the strongest driver of sales performance.
* Marketing investment has a measurable positive impact on revenue.
* Maintaining high inventory availability improves store sales.
* Regional differences contribute to sales outcomes.
* A combination of customer traffic, marketing activity, and operational execution drives overall store performance.

The multiple regression model provides the most useful framework for forecasting sales and supporting business decision-making.
