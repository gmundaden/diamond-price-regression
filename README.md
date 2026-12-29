
# Predicting Diamond Prices with Linear Regression

Final project for PSTAT 126 (Regression Analysis) at UC Santa Barbara, completed with Ana Tujkovic in spring 2026.

**[Read the full report](https://gmundaden.github.io/diamond-price-regression/)**

## Overview

We built a regression model to predict diamond prices from their characteristics. Starting from a random sample of 500 diamonds (out of 53,943), we explored the data, fit a simple model, checked its assumptions, improved it with transformations, and used model selection to arrive at a final model.

## Main findings

- **Carat is the strongest predictor of price.** Price and carat have a correlation of about 0.92, while depth has almost no linear relationship with price.
- **A simple model leaves problems.** Price on carat alone explains about 84% of the variation, but the residuals are skewed and their spread grows with the fitted values.
- **A log-log model fixes most of this.** Taking the log of both price and carat raised the adjusted R-squared from 0.84 to 0.94 and gave much better diagnostic plots. In this model, a 1% increase in carat goes with roughly a 1.7% increase in price.
- **Multicollinearity mattered.** After stepwise AIC selection, carat and the diamond's length (x) were highly correlated (VIF of about 10). We kept carat, which gave the better fit, and dropped x.
- **Final model:** `log(price) ~ log(carat) + cut + clarity + color`, with an adjusted R-squared of about 0.985. Depth was dropped because it was not statistically significant once the other variables were included.
- **Prediction example:** for a 0.8 carat, VS2 clarity, H color, Very Good cut diamond, the model predicts a price of about $3,150, with a 95% prediction interval of roughly $2,460 to $4,050.

## Methods

- Random sampling and exploratory data analysis
- Simple and multiple linear regression
- Residual diagnostics (residuals vs fitted, Q-Q, scale-location, leverage)
- Log transformations to correct non-normality and unequal variance
- Variable selection with adjusted R-squared and stepwise AIC
- Multicollinearity check with variance inflation factors (VIF)
- Confidence and prediction intervals

## Files

| File | Description |
|---|---|
| `index.html` | Rendered report with code, charts and output |
| `PSTAT126FinalProject.Rmd` | R Markdown source |

The data set is not included in this repository, so the Rmd will not run on its own. The rendered report contains all the output.

## Tools

R, R Markdown, ggplot2, GGally, MASS, car
