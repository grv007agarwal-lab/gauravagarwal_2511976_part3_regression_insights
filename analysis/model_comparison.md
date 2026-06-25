# Model Comparison

## Overview

The objective of the regression analysis was to identify factors associated with monthly sales performance across retail stores and determine which model provides the strongest business insights.

---

## Comparison of Regression Models

| Model                        | Dependent Variable | Independent Variables                                               | R-Squared | Significant Variables (p < 0.05)                                    | Business Usefulness                   |
| ---------------------------- | ------------------ | ------------------------------------------------------------------- | --------: | ------------------------------------------------------------------- | ------------------------------------- |
| Simple Regression – Footfall | monthly_sales      | footfall                                                            |     0.736 | footfall (p = 4.75E-94)                                             | Strong predictor of sales performance |
| Multiple Regression          | monthly_sales      | marketing_spend, footfall, inventory_availability_pct, region_South |     0.807 | marketing_spend, footfall, inventory_availability_pct, region_South | Strongest model for decision-making   |

---

## Model 1: Simple Regression (Footfall)

### Equation

[
Monthly\ Sales = 446,410.58 + 35.68(Footfall)
]

### Findings

* R² = 0.736
* Footfall is highly significant (p < 0.001).
* Footfall alone explains approximately 73.6% of sales variation.
* Positive relationship between customer traffic and sales.

### Business Usefulness

This model is easy to explain and demonstrates that increasing customer visits can significantly increase revenue.

### Limitations

* Ignores marketing activity.
* Does not account for inventory levels.
* Does not capture regional differences.
* May overstate the impact of footfall because other drivers are excluded.

---

## Model 2: Multiple Regression

### Equation

[
Monthly\ Sales =
132,989.30

* 1.176(Marketing\ Spend)
* 33.654(Footfall)
* 2923.06(Inventory\ Availability)
* 13174.61(Region_South)
  ]

### Findings

| Variable               | Coefficient |   P-Value | Interpretation                   |
| ---------------------- | ----------: | --------: | -------------------------------- |
| Marketing Spend        |       1.176 |  6.03E-17 | Positive and significant         |
| Footfall               |      33.654 | 2.80E-100 | Strongest positive driver        |
| Inventory Availability |     2923.06 |  3.28E-09 | Positive and significant         |
| Region_South           |    13174.61 |    0.0458 | Positive but weaker significance |

### Business Usefulness

This model provides a more realistic view of sales performance because it considers multiple business drivers simultaneously.

The model supports decisions regarding:

* Marketing budget allocation
* Traffic generation initiatives
* Inventory management
* Regional performance analysis

### Limitations

* Does not include competitor activity.
* Does not account for seasonal effects.
* Assumes linear relationships.
* Regional effects may be influenced by unmeasured factors.
* Correlation does not prove causation.

---

## R-Squared Comparison

| Model                        | R-Squared |
| ---------------------------- | --------: |
| Simple Regression (Footfall) |     0.736 |
| Multiple Regression          |     0.807 |

### Interpretation

The multiple regression model explains approximately 80.7% of sales variation compared with 73.6% for the simple regression model.

This improvement indicates that marketing spend, inventory availability, and regional effects provide additional explanatory power beyond footfall alone.

---

## Final Recommendation

The multiple regression model should be used for business planning and decision-making because:

1. It has the highest explanatory power (R² = 0.807).
2. It includes multiple controllable business drivers.
3. All included variables are statistically significant.
4. It provides actionable insights for marketing, operations, and inventory management.

Footfall remains the single strongest predictor of monthly sales, but the multiple regression model offers the most complete understanding of sales performance.
