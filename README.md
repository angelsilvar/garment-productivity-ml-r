# Garment Productivity Prediction (R)

Final project for a statistics course at California State University, Long Beach (May 2022). The goal is to predict garment team productivity from team and production characteristics (idle time, incentive, number of workers, and similar).

## Approach
The response, `actual_productivity`, is a value between 0 and 1, so it is converted to a binary target (1 when it is 0.8 or higher). An 80/20 train/test split is used.

**Models compared**
- Logistic regression and lasso
- Tree, pruned tree, random forest, gradient boosting and out-of-bag error
- Support vector machines (linear, polynomial and radial kernels)

Predictions were then made at the average, average plus or minus one standard deviation, maximum and minimum values of the significant variables.

## Files
| File | Description |
|---|---|
| `Classification Models.Rmd` | R Markdown analysis |
| `Warehouse Dataset.pdf` | Final report with results |

## Running it
The data file is not included in this repository. Update the file path in the first data chunk of the `.Rmd` before knitting.

**Packages:** MASS, tidyverse, caret, glmnet, pROC, tree, randomForest, e1071, ROCR, ISLR

**Related:** [garment-productivity-powerbi](https://github.com/angelsilvar/garment-productivity-powerbi) visualizes the same data in Power BI.