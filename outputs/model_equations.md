# Model Equations — Retail Sales Regression Analysis

**Business Context:** Retail chain identifying drivers of monthly store sales  
**Dependent Variable:** monthly_sales (₹ per store per month)  

---

## Simple Regression Equation — Model 1 (Footfall)

```
monthly_sales = 446,411 + 35.68 × footfall
```

| Component | Value | Explanation |
|-----------|-------|-------------|
| Intercept (446,411) | ₹446,411 | Theoretical baseline sales when footfall = 0. Not directly meaningful — no real store has zero visitors. Treated as a mathematical anchor. |
| footfall coefficient (35.68) | +₹35.68 | For every 1 additional visitor per month, monthly sales increase by ₹35.68. A store that attracts 1,000 more visitors per month is associated with ₹35,680 more in sales. |

**R² = 0.7362** — Footfall alone explains 73.6% of the variation in monthly sales.  
**Business use:** Best for quick sales estimates when only footfall data is available.

---

## Simple Regression Equation — Model 2 (Marketing Spend)

```
monthly_sales = 432,815 + 2.13 × marketing_spend
```

| Component | Value | Explanation |
|-----------|-------|-------------|
| Intercept (432,815) | ₹432,815 | Baseline sales with zero marketing spend (theoretical) |
| marketing_spend coefficient (2.13) | +₹2.13 | Each additional ₹1 in marketing is associated with ₹2.13 in sales. **Important:** This should NOT be read as ROI — it is a correlation, not a proven causal effect. |

**R² = 0.1672** — Marketing spend alone explains only 16.7% of variation. Weak standalone predictor.  
**Business use:** Confirms marketing matters, but insufficient for budget decisions alone.

---

## Multiple Regression Equation — Model 3 Extended (Selected Final Model)

```
monthly_sales = 86,319
  + 1.21   × marketing_spend
  + 27.34  × footfall
  − 41,243 × avg_discount_pct
  + 3,508  × staff_count
  + 3,062  × inventory_availability_pct
  − 3,438  × competitor_distance_km
  + 15,157 × holiday_flag
  + 12,509 × customer_rating
  + 9,949  × region_North              ← NOT significant (p=0.21)
  + 21,090 × region_South              ← significant (p=0.002)
  + 25,291 × region_West               ← significant (p=0.001)
  − 24,476 × type_High Street          ← significant (p<0.001)
  − 11,862 × type_Mall                 ← NOT significant (p=0.14)
  − 44,695 × type_Residential          ← significant (p<0.001)
```

**R² = 0.8569** — Model explains 85.7% of monthly sales variation.  
**Adjusted R² = 0.8496** — Confirmed even after penalising for 14 predictors.  
**RMSE = ₹39,182** — Average prediction error.

---

## Coefficient Explanations — Model 3

### Numeric Predictors

| Variable | Coefficient | Business Meaning | Significant? |
|----------|:-----------:|------------------|:---:|
| marketing_spend | +1.21 | Each ₹1 more in marketing → +₹1.21 in sales (after controlling for all other factors) | ✅ p<0.001 |
| footfall | +27.34 | Each additional visitor → +₹27.34 in sales | ✅ p<0.001 |
| avg_discount_pct | −41,243 | Each 1% more discount → −₹41,243 in sales. High discounting is associated with lower net sales revenue — possibly attracting low-margin or one-time buyers | ✅ p<0.05 |
| staff_count | +3,508 | Each additional staff member → +₹3,508 in sales. Adequate staffing improves service and capacity | ✅ p<0.001 |
| inventory_availability_pct | +3,062 | Each 1pp better availability → +₹3,062 in sales. Stockouts cost sales | ✅ p<0.001 |
| competitor_distance_km | −3,438 | Each 1 km further from a competitor → −₹3,438 in sales. Counter-intuitive: likely because stores near competitors are in high-traffic commercial areas with more potential customers | ✅ p<0.05 |
| holiday_flag | +15,157 | Months containing public holidays generate ₹15,157 more in sales | ✅ p<0.001 |
| customer_rating | +12,509 | Each 1-star improvement in customer rating → +₹12,509 in sales. Better service drives more repeat visits and higher spend | ✅ p<0.001 |

### Dummy Variables — Region

**Reference category: East region (the omitted/baseline group)**

When all other variables are held constant, the dummy coefficients show the expected difference in monthly sales compared to an East-region store.

| Dummy Variable | Coefficient | Interpretation | Significant? |
|----------------|:-----------:|----------------|:---:|
| region_North | +9,949 | North stores earn ₹9,949 more than East stores — but this difference is NOT statistically significant (p=0.21) | ❌ NS |
| region_South | +21,090 | South stores earn ₹21,090 more than East stores — statistically significant | ✅ p=0.002 |
| region_West | +25,291 | West stores earn ₹25,291 more than East stores — statistically significant | ✅ p=0.001 |

**Why East is the reference:** East has the most stores (104 observations) making it a stable baseline. North and South/West coefficients are interpreted as the difference from East performance, holding all other variables constant.

### Dummy Variables — Store Type

**Reference category: Airport stores (the omitted/baseline group)**

Airport stores have the highest average sales (₹715,944/month), making them a meaningful premium baseline.

| Dummy Variable | Coefficient | Interpretation | Significant? |
|----------------|:-----------:|----------------|:---:|
| type_High Street | −24,476 | High Street stores earn ₹24,476 less per month than Airport stores | ✅ p<0.001 |
| type_Mall | −11,862 | Mall stores earn ₹11,862 less than Airport — but NOT statistically significant (p=0.14) | ❌ NS |
| type_Residential | −44,695 | Residential stores earn ₹44,695 less than Airport — the largest performance gap | ✅ p<0.001 |

**Why Airport is the reference:** Airport stores are the highest-performing type and provide a meaningful commercial premium baseline. All other types are interpreted as performing below airport-level.

**Avoiding the Dummy Trap:** Only 3 of 4 region levels and 3 of 4 store type levels are included. Dropping one from each categorical variable prevents perfect multicollinearity (the "dummy variable trap"), where the dummies would sum exactly to 1 for every observation, making the matrix singular and regression impossible.

---

## Final Model Selected: Model 3 (Extended Multiple Regression)

**Reason for Selection:**

1. **Highest R² (85.7%)** — explains the most variation in sales
2. **Highest Adjusted R² (84.96%)** — penalty for extra predictors still leaves it far ahead of Models 1 and 2
3. **Lowest RMSE (₹39,182)** — smallest average prediction error
4. **Broadest business coverage** — addresses marketing, staffing, inventory, pricing, service quality, competition, seasonality, region, and store type in a single model
5. **12 of 14 predictors significant** — model is not over-fitted with irrelevant variables
6. **Residuals are normally distributed** (Shapiro-Wilk p=0.73) — model assumptions are satisfied

**Caution:** Model 3 shows associations, not guarantees. The coefficients represent the expected change in sales associated with each variable, holding all others constant. Real-world business interventions may produce different results due to factors not captured in the data.
