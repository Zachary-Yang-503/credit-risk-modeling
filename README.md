# Credit card default risk in Taiwan

How much does repayment history add to a model that already knows a customer's credit limit?

I revisited this question from my Applied Data Analytics coursework at NYU using Python. Adding six months of repayment history increased test ROC-AUC from **0.6067 to 0.7485**. I also looked at how many defaults the model missed when I changed the cutoff for flagging an account.

[Open the analysis notebook](credit_risk_analysis.ipynb)

## Data and approach

The [UCI dataset](https://doi.org/10.24432/C55S3H) contains 30,000 credit card clients in Taiwan. Of these, 6,636 (22.12%) defaulted the following month. I used repayment records from April through September 2005 and split the data into 21,000 training and 9,000 test records, preserving the default rate in both sets (random seed 42).

The default rate ranged from 13.83% among clients with no recorded delay in the latest month to 71.92% among those with delays of three months or more. These groups describe an association and do not establish causation.

[Default rates by credit limit](credit_limit_default.png) · [Default rates by repayment delay](repayment_default.png)

## Model comparison

| Model | Inputs | Test ROC-AUC |
| --- | --- | ---: |
| Logistic regression | Credit limit | 0.6067 |
| Logistic regression | Credit limit and six monthly repayment statuses | **0.7485** |
| Decision tree | Credit limit and six monthly repayment statuses | 0.6977 |

I treated the repayment codes as categories. The two logistic models isolate the contribution of repayment history. The tree uses the same inputs as the second logistic model, with a maximum depth of 4 and at least 150 training records per leaf.

![ROC curves for the three models on the test set](roc_curve.png)

## What changes when the cutoff moves?

The test set included 1,991 clients who defaulted. At a 50% cutoff, the logistic model with repayment history flagged only 675 of them despite an overall accuracy of 81.46%.

| Cutoff | Precision | Recall | False alarms | Missed defaults |
| ---: | ---: | ---: | ---: | ---: |
| 20% | 46.27% | 57.61% | 1,332 | 844 |
| 35% | 60.74% | 41.49% | 534 | 1,165 |
| 50% | 65.66% | 33.90% | 353 | 1,316 |

Lowering the cutoff from 50% to 20% caught **472 additional defaults** and raised **979 additional false alarms**. Whether that tradeoff is worthwhile depends on the cost of a missed default and the resources available to review flagged accounts.

![Precision and recall at different classification thresholds](threshold_tradeoff.png)

[View the confusion matrix at the 50% cutoff](confusion_matrix.png)

## Limitations

These results come from a single random split of one historical dataset. I used the test set to compare cutoffs, so the table is exploratory. A next step would be to choose a cutoff on validation data using explicit costs and evaluate it on a later, untouched cohort.

## Run the analysis

1. Download or clone the repository and open the project folder in VS Code with the Python and Jupyter extensions.
2. In a Python 3.13 environment, run `python -m pip install pandas numpy matplotlib seaborn scikit-learn ipykernel`.
3. Keep [credit_card_clients.csv](credit_card_clients.csv) beside the notebook. Open the notebook, select the same Python environment as the kernel, and choose **Run All** to regenerate the tables and figures.

## Data credit

Yeh, I.-C. (2009). [Default of Credit Card Clients](https://doi.org/10.24432/C55S3H). UCI Machine Learning Repository. The Excel data was converted to CSV and the target column was renamed to `DEFAULT`.

