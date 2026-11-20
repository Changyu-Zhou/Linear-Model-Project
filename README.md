# Predicting Alcohol Content of Red Wine

**Group [#]:** [member names]

A linear modeling project that predicts the alcohol content (% by volume) of red wine from its physicochemical properties.

## Problem and Data Set

We model the alcohol content of red wine from its physicochemical properties. Alcohol shapes a wine's body and taste and reflects how fully sugars fermented.

- **Data:** Red Wine Quality data of Cortez et al. (2009), obtained from Kaggle
- **Observations:** 1,599 Portuguese "Vinho Verde" red wines, no missing values
- **Response:** `alcohol` (% by volume)
- **Candidate predictors (10):**
  - fixed acidity
  - volatile acidity
  - citric acid
  - residual sugar
  - chlorides
  - free sulfur dioxide
  - total sulfur dioxide
  - density
  - pH
  - sulphates

## Relevant Published Work

Cortez et al. (2009, *Decision Support Systems* 47:547–553) used multiple regression, neural networks and support vector machines to predict expert quality scores, and found alcohol among the strongest predictors. Their quality score is ordinal, with only six observed levels (3–8), so it is unsuitable as a continuous response. We therefore model alcohol content itself, a question the original study did not address.

## Planned Statistical Analysis

1. **Initial data analysis** of alcohol and key predictors (Faraway, Ch. 1).
2. **Full model** with all ten predictors: R², overall F-test, coefficient significance and signs (e.g., density should be negative).
3. **Diagnostics:**
   - (a) Residual plots (constant variance)
   - (b) Q–Q plot and Shapiro–Wilk test (normality)
   - (c) Leverage
   - (d) Studentized residuals (outliers)
   - (e) Cook's distance (influence)
4. **Causal interpretation:** density partly results from alcohol rather than causing it, so coefficients are interpreted as associations, not effects.
5. **Box–Cox transformation** (all responses positive, no exclusions), rechecking items 3(a)–(b).
6. **Weighted least squares** if error variance grows with a predictor.
7. **Multicollinearity** via VIFs (density, acidity, pH; free vs. total SO₂).
8. **Variable selection:** backward and forward selection.
9. **Repeat item 3 diagnostics** on the selected model.

## Repository Contents

- `Main.R` — R script for the analysis
- `README.md` — project overview

## Reference

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). Modeling wine preferences by data mining from physicochemical properties. *Decision Support Systems*, 47(4), 547–553.
