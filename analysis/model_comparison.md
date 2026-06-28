# Model Comparison — Retail Sales Regression Analysis

**Business Context:** Retail chain leadership wants to understand which factors drive monthly store sales.  
**Dependent Variable:** monthly_sales  
**Dataset:** 320 observations (80 stores × 4 months, Jan–Apr 2025)  
**Significance Level:** α = 0.05  

---

## Model 1: Simple Regression — Footfall

**Variables Used:**
- Dependent: monthly_sales
- Independent: footfall (monthly visitor count)

**Equation:** monthly_sales = 446,411 + 35.68 × footfall

| Metric | Value |
|--------|-------|
| R² | 0.7362 (73.6%) |
| Adjusted R² | 0.7354 |
| RMSE | ₹53,207 |
| F-Statistic | 887.85 |
| p-value (overall) | < 0.0001 |

**Significant Variables:** footfall (p < 0.001 ✅)

**Business Usefulness:** Strong for forecasting — footfall alone explains 73.6% of sales variation. However, it is not directly actionable because leadership cannot increase footfall by pressing a button. Footfall is an outcome, not a root cause lever. This model is best used for: (a) validating footfall data quality and (b) quick sales projection when only footfall data is available.

**Limitations:** Ignores marketing spend, staffing, inventory, discounting, competition, and store/region differences. Provides no guidance on where to invest to improve performance.

---

## Model 2: Simple Regression — Marketing Spend

**Variables Used:**
- Dependent: monthly_sales
- Independent: marketing_spend

**Equation:** monthly_sales = 432,815 + 2.13 × marketing_spend

| Metric | Value |
|--------|-------|
| R² | 0.1672 (16.7%) |
| Adjusted R² | 0.1645 |
| RMSE | ₹94,312 |
| F-Statistic | 63.42 |
| p-value (overall) | < 0.0001 |

**Significant Variables:** marketing_spend (p < 0.001 ✅)

**Business Usefulness:** Confirms marketing is significantly associated with sales, but the weak R² (16.7%) shows many other factors matter more. The coefficient (₹2.13 per ₹1 spent) appears to suggest positive ROI but cannot be interpreted as causal — store size and quality confound both variables. Useful for demonstrating that marketing investment matters; not sufficient for budget decisions alone.

**Limitations:** Very low explanatory power. Large prediction error (RMSE ₹94,312 vs ₹53,207 for Model 1). Major confounding risk. Standalone model inadequate for decision-making.

---

## Model 3: Multiple Regression — Extended (Selected Model)

**Variables Used:**
- Dependent: monthly_sales
- Numeric Predictors (8): marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating
- Dummy Variables (6): region_North, region_South, region_West (vs East), type_High Street, type_Mall, type_Residential (vs Airport)
- Total Predictors: 14

**Equation:**
```
monthly_sales = 86,319
  + 1.21 × marketing_spend
  + 27.34 × footfall
  − 41,243 × avg_discount_pct
  + 3,508 × staff_count
  + 3,062 × inventory_availability_pct
  − 3,438 × competitor_distance_km
  + 15,157 × holiday_flag
  + 12,509 × customer_rating
  + 9,949 × region_North     [NS]
  + 21,090 × region_South
  + 25,291 × region_West
  − 24,476 × type_High Street
  − 11,862 × type_Mall        [NS]
  − 44,695 × type_Residential
```

| Metric | Value |
|--------|-------|
| R² | 0.8569 (85.7%) |
| Adjusted R² | 0.8496 |
| RMSE | ₹39,182 |
| F-Statistic | 130.72 |
| p-value (overall) | < 0.0001 |

**Significant Variables (p < 0.05):** marketing_spend ✅, footfall ✅, avg_discount_pct ✅, staff_count ✅, inventory_availability_pct ✅, competitor_distance_km ✅, holiday_flag ✅, customer_rating ✅, region_South ✅, region_West ✅, type_High Street ✅, type_Residential ✅

**Not Significant:** region_North (NS), type_Mall (NS)

**Business Usefulness:** The richest model — supports all 5 leadership decisions (marketing budget, staffing, inventory, store type mix, regional allocation). Explains 85.7% of sales variation. RMSE of ₹39,182 represents strong predictive accuracy for store-level monthly forecasting. This model allows leadership to simulate the expected sales impact of specific business interventions.

**Limitations:** 14 variables increase multicollinearity risk. Correlation ≠ causation — coefficients show associations, not guaranteed outcomes. Some variables (discount, competitor distance) may have counterintuitive signs due to confounding. External factors (economy, local events, weather) are not captured.

---

## Side-by-Side Summary

| Item | Model 1 | Model 2 | Model 3 |
|------|:-------:|:-------:|:-------:|
| R² | 73.6% | 16.7% | **85.7%** |
| Adjusted R² | 73.5% | 16.5% | **85.0%** |
| RMSE | ₹53,207 | ₹94,312 | **₹39,182** |
| Predictors | 1 | 1 | 14 |
| Significant vars | 1/1 | 1/1 | 12/14 |
| Business decisions supported | 1 of 5 | 1 of 5 | **5 of 5** |
| Recommended for strategy | ❌ | ❌ | **✅** |

**Selected Model: Model 3 (Extended Multiple Regression)**

Model 3 wins on every statistical criterion (R², Adjusted R², RMSE) and provides the broadest business insight. The 12.1 percentage point improvement in Adjusted R² over Model 1 — while adding 13 more variables — is justified because the F-test confirms the model as a whole is significant, and the incremental variables all have clear business interpretations.

---

## Key Takeaway for Leadership

Models 1 and 2 confirm that footfall and marketing both matter. Model 3 reveals the full picture: footfall, marketing, staffing, inventory, ratings, holidays, and store/region type all contribute to sales — and the model quantifies each contribution, enabling data-driven prioritisation of business investments.
