# Telecom Customer Churn and Retention Strategy

This project analyzes customer data from "Company A", an anonymized telecom provider, to rank customers by churn risk and propose how to test a retention campaign. A HistGradientBoosting model reached a hold-out ROC-AUC of 0.688, against 0.624 for a logistic regression baseline. In the 20% of test customers it ranked as riskiest, 72.95% churned, compared with 49.56% across the data. Built as the final assignment for GCI World 2026.

## The problem

Retention budgets are limited, so the question is which customers to contact first. The target, `churn`, marks customers who cancel 31 to 60 days after the observation date.

## The data

Two tables joined on `Customer_ID`, 100,000 customers in total:

| File | Columns | Contents |
|---|---|---|
| `Client.csv` | 50 | Account, demographic and equipment attributes |
| `Record.csv` | 51 | Usage, billing and call-quality measures, plus `churn` |

The observed churn rate is 49.56% (49,562 churned, 50,438 stayed). This is far above a normal monthly telecom rate, which points to a balanced analytical sample.

This is the version of the data provided for the assignment. It is included in [data/](data/) as `Client.csv.zip` and `Record.csv.zip`, which pandas reads directly.

## Approach

1. Merged the two tables with a many-to-one validation.
2. Explored missing values, churn balance, usage change, equipment age and overage charges.
3. Excluded the customer ID and most demographic and household fields to reduce privacy and fairness risks.
4. Added ratio features, such as 3-month to 6-month usage and equipment age to tenure, for 87 features in total.
5. Split 80/20 with stratification. Imputation, encoding and scaling were fitted on training data only.
6. Compared logistic regression with HistGradientBoosting (5-fold cross-validation, test predictions averaged over the fold models).

## Results

| Model | Test ROC-AUC | Test average precision |
|---|---|---|
| Logistic regression | 0.6236 | 0.5997 |
| HistGradientBoosting | 0.6876 | 0.6768 |

HistGradientBoosting's out-of-fold ROC-AUC on the training set was 0.6859. At a 0.50 threshold on the test set, precision was 0.6231 and recall 0.6466.

![ROC curve](screenshots/roc_curve.png)

**Targeting the top 20% (4,000 of 20,000 test customers)**

- 2,918 of them churned (72.95%)
- They account for 29.44% of all test churners
- Lift over random selection is 1.47, or 936 more churners reached

![Top 20% targeting against random](screenshots/top20_vs_random.png)

**Most influential features** by permutation importance are `months`, `change_mou` and `eqpdays`, measured on a single model fitted on the full training set, using a 5,000-row test sample.

![Permutation feature importance](screenshots/feature_importance.png)

**Illustrative revenue scenarios** (assumptions, not measured results): if half of the high-risk group receives an offer and 10% to 30% of the churners among them stay, scaled to 100,000 customers, retained monthly revenue would be about 39,977 to 119,931. The data states no currency, and offer costs are not included.

## Limitations

- Discrimination is moderate: useful for ranking, not for certain predictions about individuals.
- Scores are not calibrated probabilities.
- The model was chosen using test ROC-AUC, and there is no out-of-time validation.
- The associations shown here do not prove cause.

## Next steps

- Check data quality, including negative equipment age and extreme usage changes.
- Validate on a later time period and calibrate to the real churn rate.
- Run a randomized pilot on the high-risk group and measure incremental retention and net profit.

## Presentation

[15-slide business proposal (PDF)](GCI_CompanyA_Churn_Presentation.pdf)
