# Predicting PGA Tour Earnings Using Multiple Linear Regression

## Project Overview

## Presentation Video

The narrated project presentation is available in the Releases section of this repository.

This project investigates which golfer performance metrics are most strongly associated with PGA Tour earnings. Multiple linear regression was used to identify significant predictors while addressing multicollinearity and improving model interpretability.

## Research Question

Which player performance metrics best predict PGA Tour earnings?

## Dataset

Source: PGA Tour statistics dataset from *Business Statistics: A First Course*.

- Original observations: 191 golfers
- Final observations after data cleaning: 154 golfers
- Response variable: Log-transformed PGA Tour earnings

## Methodology

1. Data cleaning and preparation
2. Log transformation of earnings
3. Initial 11-variable regression model
4. Variable reduction
5. Correlation analysis
6. Multicollinearity assessment
7. Model refinement and comparison
8. Final model selection

## Key Findings

- Tournament outcome variables were removed to improve model interpretability.
- Correlation analysis identified severe multicollinearity between Driving Total and Yards per Drive (r = -0.984).
- The final model retained only statistically significant predictors.
- The final model explained approximately 46% of the variation in PGA Tour earnings.

### Final Predictors

- Yards per Drive
- Driving Accuracy
- Greens in Regulation
- Putting Average

## Final Model Performance

| Metric | Value |
|----------|----------|
| Observations | 154 |
| Predictors | 4 |
| Adjusted R² | 0.458 |
| F Statistic | 33.06 |
| Significance F | 1.09E-19 |

## Repository Contents

- Golf Regression Analysis.xlsx
- Predicting PGA Tour Earnings.pptx
- Narrated Presentation Video (Available in Releases, v1.0)

## Author

Donald Pellerin

M.S. Data Analytics Candidate

LinkedIn: https://linkedin.com/in/donaldpellerin

GitHub: https://github.com/donaldpellerin96
