# Residual Analysis

## Final Model Used

The selected final model was the multiple regression model:

[
Monthly\ Sales =
132,989.30

* 1.1756(Marketing\ Spend)
* 33.6539(Footfall)
* 2923.06(Inventory\ Availability%)
* 13174.61(Region_South)
  ]

Where:

* Region_South = 1 for South region stores
* Region_South = 0 otherwise

---

# Predicted Sales Calculation

Predicted sales were calculated using:

[
Predicted\ Sales = \hat{Y}
]

Example Excel formula:

```excel
=132989.2974
+(1.175550825*marketing_spend)
+(33.65386116*footfall)
+(2923.061968*inventory_availability_pct)
+(13174.61001*region_South)
```

---

# Residual Calculation

Residuals measure prediction error.

[
Residual = Actual\ Sales - Predicted\ Sales
]

Interpretation:

* Positive residual → Actual sales exceeded model prediction.
* Negative residual → Actual sales were lower than predicted.

---

# Largest Positive Residuals

These stores performed substantially better than predicted.

| Observation | Actual Sales | Predicted Sales |   Residual |
| ----------: | -----------: | --------------: | ---------: |
|         112 |   713,611.16 |      599,789.44 | 113,821.72 |
|         104 |   625,514.04 |      521,374.80 | 104,139.24 |
|         202 |   787,715.51 |      685,073.31 | 102,642.20 |
|          83 |   727,241.86 |      629,375.68 |  97,866.18 |
|         291 |   813,316.71 |      722,212.68 |  91,104.03 |

## Business Interpretation

Possible explanations:

* Exceptional local demand.
* Strong store management.
* Effective merchandising.
* Successful local promotions not captured in the model.
* Higher customer conversion rates.

These stores are outperforming expectations and may provide best-practice insights.

---

# Largest Negative Residuals

These stores performed substantially worse than predicted.

| Observation | Actual Sales | Predicted Sales |    Residual |
| ----------: | -----------: | --------------: | ----------: |
|          67 |   685,379.08 |      839,667.18 | -154,288.10 |
|          45 |   595,467.60 |      727,184.19 | -131,716.59 |
|          90 |   627,171.90 |      748,588.95 | -121,417.05 |
|          33 |   641,865.03 |      757,985.14 | -116,120.11 |
|           4 |   658,920.30 |      771,230.81 | -112,310.51 |

## Business Interpretation

Possible explanations:

* Poor store execution.
* Local competition not captured in the model.
* Product availability issues.
* Temporary operational problems.
* Lower conversion rates despite adequate traffic.

These stores may require further investigation.

---

# Under-Prediction vs Over-Prediction Analysis

## Under-Predicted Stores

Positive residuals indicate the model underestimated sales.

Characteristics may include:

* Strong local brand loyalty.
* Superior customer service.
* High-value transactions.
* Local market advantages not represented in the dataset.

## Over-Predicted Stores

Negative residuals indicate the model overestimated sales.

Characteristics may include:

* Operational inefficiencies.
* Local economic challenges.
* Strong competitor presence.
* Lower-than-average customer spending.

---

# Overall Residual Assessment

The model achieves:

* R² = 0.807
* Adjusted R² = 0.805

This indicates a strong fit overall.

However, several large residuals remain, suggesting that additional variables could further improve predictive accuracy.

Potential missing factors include:

* Store size
* Product mix
* Local demographics
* Competitor intensity
* Seasonal effects
* Promotional campaigns

---

# Conclusion

The model explains approximately 81% of sales variation and performs well overall. Residual analysis shows that some stores consistently outperform or underperform expectations, indicating that factors beyond marketing spend, footfall, inventory availability, and region continue to influence sales performance.

These residuals provide valuable opportunities for management to identify best-performing stores and investigate underperforming locations.
