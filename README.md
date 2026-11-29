# Invoice Approval Delays in Accounts Payable

A capstone project by **Sharla Allen**, Franklin University, Analytics and Applied Data Science.

## Business question
Can information available when an invoice is created identify invoices likely to take more than two calendar days to approve and help AP prioritize review?

I work in Accounts Payable and wanted to connect analytics with the approval follow-up process. The AP Manager established the two-calendar-day expectation, including weekends. My initial EDA did not support using approval delay to explain late payment, so I narrowed the project to approval review.

## Main finding
Adding creation weekday helped logistic regression identify slightly more delays than a simple department rule. Both approaches performed better than random selection. The small model advantage still needs confirmation before recommending wider use.

### Test comparison at the same selection volume
The test set contained **1,028 invoices**, including **369 delayed invoices**. Each approach selected **468 invoices**.

| Approach | Delays identified | False alarms | Precision | Recall |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression with weekday | 264 | 204 | 56.41% | 71.54% |
| Department rule | 258 | 210 | 55.13% | 69.92% |
| Original logistic regression | 242 | 226 | 51.71% | 65.58% |
| Original decision tree, depth 5 | 226 | 242 | 48.29% | 61.25% |
| Random selection, expected | About 168 | About 300 | 35.89% expected | 45.53% expected |

The random benchmark is calculated as `468 × (369 / 1,028)`, rather than an observed random sample. Individual random samples would vary.

![Model comparison](https://raw.githubusercontent.com/sharla123/invoice-approval-delay-capstone/main/invoice-approval-delay-capstone/invoice-approval-delay-capstone/images/model_comparison.png)
## Data and preparation
- Source: de-identified internal Tipalti Bill Details and Bill Line Details reports, exported October 2, 2026.
- Creation dates: September 1, 2025–August 31, 2026.
- Original reports: 5,208 invoice records and 5,650 accounting-line records.
- Eligible analysis: **5,088 invoices**, with one row per invoice after combining department information.
- Vendor credits, disputed bills, and unresolved approval outcomes were excluded.
- Overall, **32.84%** exceeded two calendar days; median approval time was one day.

The company source files are **not included**, including de-identified row-level workbooks. The public notebook has no saved cell outputs. The charts and results here are aggregate findings.

## Approach
I compared logistic regression, decision trees with maximum depths of 3, 5, and 7, an always-on-time baseline, and a department rule.

The department rule uses training invoices only: flag a department when its delay rate exceeds the overall training rate of **31.27%**. Apply those same department rates to later invoices.

| Split | Invoices | Creation dates |
| --- | ---: | --- |
| Training | 3,233 | September 1, 2025–April 19, 2026 |
| Validation | 827 | April 20–June 14, 2026 |
| Test | 1,028 | June 15–August 31, 2026 |

I kept dates together, fitted numeric scaling on training data only, aligned category columns to training, and excluded approval and payment outcomes from the predictors. Original predictors were department, entity, currency, payment method, days until due, and payment terms. The refinement added creation weekday. Amount remained excluded because different currencies had not been converted to a common unit.

Evaluation included precision, recall, F1, average precision, confusion matrices, and delays identified at equal selected invoice volume.

## Why weekday mattered
In training, **51.84%** of Friday invoices were delayed compared with **19.91%** of Monday invoices. An invoice created Friday and approved Monday can span three calendar days. This suggests the calendar should be considered when interpreting delays; it does not prove weekends caused the entire difference.

![Weekday delay rates](https://raw.githubusercontent.com/sharla123/invoice-approval-delay-capstone/main/invoice-approval-delay-capstone/invoice-approval-delay-capstone/images/weekday_delay_rates.png)

Department differences also informed the simple benchmark. The following chart uses the full eligible dataset for descriptive EDA, not the training-only rule rates.

![Department delay rates](https://raw.githubusercontent.com/sharla123/invoice-approval-delay-capstone/main/invoice-approval-delay-capstone/invoice-approval-delay-capstone/images/department_delay_rates.png)
## Recommendation and limitations
Compare the weekday model and unchanged department rule on newer invoices before a limited pilot. The six additional delays identified by the model do not yet justify replacing the rule.

- Weekday was added after instructor feedback informed by the original test period. The updated evaluation is follow-up analysis and needs independent confirmation.
- Results cover one organization and one year, with some small groups and excluded invoice types.
- Anonymous IDs consistently order tied scores but add no risk information.
- Equal invoice selection volume does not prove equal effort. One mass email can cover several invoices and approvers.
- Reminder counts, review time, and prevention of delays were not measured.
- Results should support human review, not employee or department blame.

## Repository contents
- `notebooks/invoice_approval_delays.ipynb`: public notebook copy, including the weekday refinement and random benchmark.
- `images/`: author-created aggregate charts.
- `requirements.txt`: direct analysis dependencies; versions are not pinned.
- `.gitignore`: excludes common private data and credential files.

## Viewing and running
GitHub can display the notebook. To run it, download it and open it in Google Colab. Run cells in order and upload authorized private Excel reports when prompted. The loading cell expects specific report columns and sheet names. A Colab upload cell is used, so the notebook is not directly configured for local execution.

**The full analysis cannot be rerun from public files alone.** No synthetic substitute data is presented as the original business data. Recorded results are historical findings; this portfolio packaging step did not rerun model training.

## Skills demonstrated
Python, pandas, data cleaning, EDA, feature engineering, logistic regression, decision trees, time-based validation, baseline comparisons, data privacy, and communicating recommendations for AP.

## Sources
- Tipalti. (2026). *Bill Details and Bill Line Details* [De-identified internal reports exported October 2, 2026; not publicly distributed].

All charts were created for this project.
