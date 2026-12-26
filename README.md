# Predicting Online Shopper Purchases

Which website visits end in a purchase? This project compares three machine learning models on 12,330 online shopping sessions, following the CRISP-DM methodology.

## Key findings

- **The three models performed almost equally.** Their F1 scores were between 0.646 and 0.654, so the simplest one, Logistic Regression, is a reasonable choice.
- **One feature does most of the work.** Predicting a purchase whenever Google Analytics' Page Values is above zero scores 0.647, about the same as the models. Without that feature, XGBoost's F1 score falls to 0.381.
- **November had the highest purchase rate,** at 25%, compared with 15% overall.
- **New visitors bought more often** than returning visitors (25% compared with 14%).

![Bar chart of purchase rate by month](purchase-rate-by-month.png)

## Results

Tested on 3,083 sessions, of which 486 ended in a purchase:

| Model | Accuracy | Precision | Recall | F1 score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.879 | 0.600 | 0.700 | 0.646 | 0.880 |
| Random Forest | 0.875 | 0.582 | 0.747 | 0.654 | 0.899 |
| XGBoost | 0.877 | 0.588 | 0.737 | 0.654 | 0.896 |

![Bar chart comparing the three models](model-comparison.png)

## What this means for marketing

The models work well once Page Values is known, but are much weaker early in a visit, when an offer could still change the outcome. The data supports focusing campaigns on the autumn months and on new visitors.

## Method

1. **Understand:** explore the data and the balance between buyers and non-buyers
2. **Prepare:** encode categories, remove highly correlated features and keep 25% of sessions aside for testing
3. **Model:** scale the features, balance the classes with SMOTE and tune each model with 5-fold cross-validation
4. **Evaluate:** compare the models on the test set, then check the effect of Page Values and month

## Limitations

- Page Values is linked to completed purchases, so it may not be available when a prediction is needed.
- The data covers one website and has no sessions for January or April.
- The findings show patterns, not causes. For example, November may be high because of seasonal sales.

## Files

- [`online-shopper-purchase-prediction.ipynb`](online-shopper-purchase-prediction.ipynb): code and results
- [`online_shoppers_intention.csv`](online_shoppers_intention.csv): the dataset

To run the notebook, keep both files in the same folder.

## Tools

Python, pandas, scikit-learn, imbalanced-learn, XGBoost, seaborn, Matplotlib

## Data source

Sakar, C. and Kastro, Y. (2018). [Online Shoppers Purchasing Intention Dataset](https://doi.org/10.24432/C5F88Q) [Dataset]. UCI Machine Learning Repository. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Author

Sumi Mandal
