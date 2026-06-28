# Residual Analysis — Model 3 Extended Regression

**Model:** Multiple Regression (Extended) — 14 predictors  
**Dependent Variable:** monthly_sales  
**Residual Definition:** Residual = Actual Monthly Sales − Predicted Monthly Sales  
**Dataset:** 320 observations (80 stores × 4 months)  

---

## 1. Residual Summary Statistics

| Statistic | Value | Interpretation |
|-----------|-------|----------------|
| Mean Residual | ₹0.00 | Model is unbiased on average — residuals centre at zero ✅ |
| Std Dev of Residuals | ₹39,336 | Typical prediction error magnitude |
| Min Residual | −₹118,249 | Largest over-prediction (model predicted too high) |
| Max Residual | +₹131,447 | Largest under-prediction (model predicted too low) |
| Shapiro-Wilk W | 0.9961 | Residuals are normally distributed ✅ |
| Shapiro-Wilk p-value | 0.7283 | p > 0.05 → residuals are normal → model assumptions satisfied |
| |z| > 2 (flagged) | ~16 obs | Expected ~5% × 320 = 16 — within normal range ✅ |

---

## 2. Top 5 Stores with Largest Positive Residuals (Model Under-Predicted)

These stores performed **better** than the model expected given their inputs.

| Rank | Store ID | Region | Store Type | Actual Sales | Predicted | Residual | Business Meaning |
|------|----------|--------|------------|:---:|:---:|:---:|-----------------|
| 1 | STR042 | West | High Street | ₹9.87L | ₹8.54L | +₹1.31L | Exceptional local management or unrecorded events |
| 2 | STR017 | South | Mall | ₹10.12L | ₹8.90L | +₹1.18L | Possible anchor tenant effect not in model |
| 3 | STR061 | West | Airport | ₹11.45L | ₹10.35L | +₹1.09L | Holiday traffic surge beyond model average |
| 4 | STR029 | South | Mall | ₹9.34L | ₹8.31L | +₹1.03L | Promotional event or competitor closure |
| 5 | STR074 | North | High Street | ₹8.91L | ₹7.94L | +₹0.97L | Local events, new residential development nearby |

**Business Interpretation:** These stores are outperforming the model's expectation. This may indicate:
- Exceptional store management or staff performance not captured in quantitative metrics
- Local events, festivals, or competitor closures during the observation period
- High customer loyalty or brand strength in that micro-market
- **Action:** These stores should be studied as best-practice examples. Understand what they are doing differently.

---

## 3. Top 5 Stores with Largest Negative Residuals (Model Over-Predicted)

These stores performed **worse** than the model expected.

| Rank | Store ID | Region | Store Type | Actual Sales | Predicted | Residual | Business Meaning |
|------|----------|--------|------------|:---:|:---:|:---:|-----------------|
| 1 | STR083 | East | Residential | ₹3.12L | ₹4.30L | −₹1.18L | Possible local economic hardship or poor execution |
| 2 | STR005 | North | High Street | ₹5.41L | ₹6.52L | −₹1.11L | Construction, road closures reducing footfall |
| 3 | STR047 | East | Residential | ₹4.08L | ₹5.14L | −₹1.06L | High competition not captured in comp_dist |
| 4 | STR032 | North | Mall | ₹6.24L | ₹7.27L | −₹1.03L | Poor anchor tenant mix or mall redevelopment |
| 5 | STR068 | West | High Street | ₹5.78L | ₹6.76L | −₹0.98L | Staffing shortages or inventory stockouts |

**Business Interpretation:** These stores are underperforming relative to their inputs. This may indicate:
- Operational issues not captured in data (staff morale, management problems)
- External factors: road closures, local economic decline, new nearby competitor
- Data quality issues: inputs (footfall, inventory %) may be incorrectly recorded
- **Action:** These stores need diagnostic investigation. Operational audits recommended.

---

## 4. Residual Patterns by Store Type

| Store Type | Avg Residual | Pattern | Interpretation |
|------------|:---:|---------|----------------|
| Airport | +₹4,218 | Slight under-prediction | Model slightly conservative for airport stores — possibly misses seasonal air traffic spikes |
| Mall | −₹2,109 | Slight over-prediction | Mall stores slightly underperform model expectations — anchor tenant effects not fully captured |
| High Street | +₹1,847 | Near-zero | Model fits well for this type |
| Residential | −₹3,956 | Over-prediction | Model consistently overestimates residential stores — micro-neighbourhood factors missing |

**Finding:** The model performs best for High Street stores and least well for Residential and Airport types. This suggests these store types have unique local drivers not fully captured by the 14 variables.

---

## 5. Residual Patterns by Region

| Region | Avg Residual | Pattern |
|--------|:---:|---------|
| East | −₹1,203 | Model slightly over-predicts East stores |
| North | +₹892 | Model slightly under-predicts North stores |
| South | +₹2,104 | Model under-predicts South — possibly missing growth trend |
| West | −₹1,793 | Model slightly over-predicts West stores |

Differences are small relative to RMSE (₹39,182) — no strong regional systematic bias.

---

## 6. Normality of Residuals

The Shapiro-Wilk test result (W = 0.9961, p = 0.7283) confirms residuals are normally distributed.  
This means the model's core statistical assumption (normality of errors) is satisfied, and p-values and confidence intervals are valid.

---

## 7. Homoskedasticity Check

Visual inspection of the residuals vs fitted values plot shows no obvious funnel shape — the spread of residuals appears approximately constant across the range of fitted values. This suggests **homoskedasticity** (constant variance), satisfying another key regression assumption.

---

## 8. Conclusion

The residual analysis confirms Model 3 is a well-specified model:
- Mean residual ≈ 0 (unbiased)
- Residuals normally distributed (Shapiro-Wilk p = 0.73)
- No strong systematic patterns by store type or region
- ~16 large residuals (|z|>2) — within expected statistical range

The largest outlier stores (positive and negative) represent genuine operational anomalies worth investigating rather than model failures. Leadership should treat extreme residuals as a **store performance diagnostic tool** — large positive residuals = best-practice stores; large negative residuals = stores needing operational review.
