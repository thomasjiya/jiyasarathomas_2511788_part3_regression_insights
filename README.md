# jiyasarathomas_2511788_part3_regression_insights

# Part 3: Regression-Based Business Insights & Model Interpretation

## Business Problem Summary

A retail chain leadership team wants to understand what factors drive monthly sales across their stores. They are considering five specific business actions: increasing marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritising certain store types or regions. Regression analysis was used to quantify the association between each factor and monthly sales, and provide a data-driven recommendation.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Observations:** 320 rows (80 stores × 4 months: Jan–Apr 2025)  
**Source:** Retail chain internal operations data

| Column | Type | Description |
|--------|------|-------------|
| store_id | Identifier | Unique store code — not used in regression |
| month | Date | Observation month |
| region | Categorical | East / North / South / West |
| store_type | Categorical | Airport / High Street / Mall / Residential |
| marketing_spend | Numeric | Monthly marketing budget (₹) |
| footfall | Numeric | Monthly visitor count |
| avg_discount_pct | Numeric | Average discount percentage applied |
| staff_count | Numeric | Number of staff deployed |
| inventory_availability_pct | Numeric | % of SKUs in stock |
| competitor_distance_km | Numeric | Distance to nearest competitor (km) — 6 missing, filled with median |
| holiday_flag | Binary | 1 = month contains public holiday |
| customer_rating | Numeric | Average customer satisfaction score 1–5 — 8 missing, filled with median |
| **monthly_sales** | **Numeric** | **DEPENDENT VARIABLE — monthly revenue (₹)** |
| monthly_profit | Numeric | EXCLUDED — data leakage (derived from sales) |

---

## Dependent and Independent Variables

**Dependent Variable:** monthly_sales

**Independent Variables Used in Final Model (14 total):**
- 8 numeric: marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating
- 3 region dummies: region_North, region_South, region_West (reference: East)
- 3 store type dummies: type_High Street, type_Mall, type_Residential (reference: Airport)

**Excluded:** store_id (identifier), month (used implicitly via holiday_flag), monthly_profit (data leakage)

---

## Regression Approach

Three regression models were built and compared:

| Model | Type | Predictor(s) | R² | Adj R² | RMSE |
|-------|------|-------------|:---:|:---:|:---:|
| Model 1 | Simple | footfall only | 73.6% | 73.5% | ₹53,207 |
| Model 2 | Simple | marketing_spend only | 16.7% | 16.5% | ₹94,312 |
| **Model 3** | **Multiple + Dummies** | **All 14 predictors** | **85.7%** | **85.0%** | **₹39,182** |

**Selected Model: Model 3** — highest R², lowest RMSE, broadest business coverage.

All models use OLS (Ordinary Least Squares) estimation. Statistical tests use α = 0.05.

---

## Dummy Variable Approach

Two categorical variables were dummy-encoded:

**region** (4 levels → 3 dummies):
- Reference category: **East** (most stores — 104 observations)
- Dummies created: region_North, region_South, region_West
- Each coefficient = difference in expected sales vs an East store, holding all else constant

**store_type** (4 levels → 3 dummies):
- Reference category: **Airport** (highest avg sales — ₹715,944/month)
- Dummies created: type_High Street, type_Mall, type_Residential
- Each coefficient = difference vs an Airport store

Dropping one level from each variable avoids the **dummy trap** (perfect multicollinearity).

Full explanation in `outputs/model_equations.md`.

---

## Model Comparison Summary

| Item | Model 1 | Model 2 | **Model 3** |
|------|:-------:|:-------:|:-----------:|
| R² | 73.6% | 16.7% | **85.7%** |
| Adjusted R² | 73.5% | 16.5% | **85.0%** |
| RMSE | ₹53,207 | ₹94,312 | **₹39,182** |
| Significant vars | 1/1 | 1/1 | **12/14** |
| Business decisions covered | 1 of 5 | 1 of 5 | **5 of 5** |

Full comparison in `analysis/model_comparison.md`.

---

## Final Model Selected

**Model 3 — Extended Multiple Regression**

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
  + 21,090 × region_South
  + 25,291 × region_West
  − 24,476 × type_High Street
  − 44,695 × type_Residential
```

Not significant: region_North (p=0.21), type_Mall (p=0.14)

---

## Business Recommendation

**Top priority actions supported by regression evidence:**

1. **Inventory Availability** — +₹3,062 per 1pp → biggest operational return
2. **Staffing** — +₹3,508 per staff member → ensure adequate coverage
3. **Customer Experience** — +₹12,509 per 1-star rating improvement
4. **Marketing Spend** — +₹1.21 per ₹1 spent (after controls) — positive signal
5. **Holiday Planning** — +₹15,157 in holiday months — plan inventory/staffing
6. **Reduce Discounting** — each 1pp more discount costs ₹41,243 in net sales
7. **Region/Store priorities** — West and South outperform; Residential stores underperform

Full recommendation in `outputs/final_recommendation.md`.

---

## Assumptions and Limitations

**Assumptions:**
- Linear relationship between predictors and monthly_sales
- Residuals are normally distributed (confirmed: Shapiro-Wilk p=0.73)
- Independence of observations (stores are independent units)
- Homoskedasticity (constant variance of residuals) — visually confirmed
- No severe multicollinearity among predictors

**Limitations:**
- Only 4 months of data — seasonality not fully captured
- Regression shows association, not causation — controlled pilots needed before acting
- competitor_distance coefficient is counterintuitive (proxy for commercial area, not pure competition)
- Omitted variables: store size, lease terms, manager quality, local demographics
- 14% unexplained variance remains — other factors at play

---

## Screenshots Included

| File | Contents |
|------|---------|
| `screenshots/simple_regression_output.png` | Both simple models: scatter plots, residuals, Q-Q plots, R² comparison |
| `screenshots/multiple_regression_output.png` | Model 3: actual vs predicted, coefficient plots, residuals, R² progression |
| `screenshots/residuals_preview.png` | Residual histogram, Q-Q plot, top +/− outlier tables, store type breakdown |
| `screenshots/model_comparison_preview.png` | R² and RMSE comparison, significant variable counts, business decision coverage |

---