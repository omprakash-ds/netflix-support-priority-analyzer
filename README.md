# Netflix India subscription support priority analyzer

A Python and pandas coursework project that ranks subscription cases for support review. This is a student simulation with synthetic data, independent of Netflix.

[Open the analysis notebook](Netflix_India_Subscription_Support_Priority_Analyzer_omprakash_Colab_Problem_Statement.ipynb)

## Which cases need attention first?

The case dataset produced **4,990 unique subscriptions**. A support lead could start with the 948 critical cases and then review the 601 high-priority cases. The rules identify cases for investigation. They do not measure customer churn or actual recoveries.

| Priority | Subscriptions |
| --- | ---: |
| Critical | 948 |
| High | 601 |
| Medium | 1,646 |
| Low | 1,795 |

## Why the original join overcounted subscriptions

The input contained 5,000 subscription rows, including 10 exact repeats. The subscriber lookup separately contained 8 repeated rows. Joining the original tables produced 5,024 rows because some subscriptions matched multiple copies of the same subscriber.

The notebook keeps raw files intact, removes exact repeats and stops if different records still share a key. It aggregates payment attempts, feedback and tickets before joining. Each lookup must pass a many-to-one check. The exported CSV must match the accepted subscription IDs exactly, once per ID, and agree with the in-memory report.

## Scoring and limitations

- The score combines subscription payment status, failed attempts, negative feedback, refunds, escalations and ticket volume. The failed-attempt count uses the Failed status, ignoring case.
- A score of 8 or more triggers critical review. Selected combinations, such as a refund request plus an escalation, also trigger critical review.
- The exercise uses a 48-hour resolution threshold and treats open, pending, unresolved or escalated tickets as risk signals. This is a screening rule, not an observed contractual breach rate.
- 25 subscriptions lack a matching subscriber and 20 lack a matching plan. They remain in the queue for investigation. These groups may overlap.

## Reproduce the report

1. Open the notebook in Google Colab. Dependencies include pandas, NumPy, openpyxl, IPython and ipywidgets.
2. Supply an authorized copy of `netflix_india_subscription_support_dataset.zip` when prompted. The course dataset is separate from this repository.
3. Run the cells in order. Section 13 shows the join audit. Section 17 provides filters for city, priority and ID.
4. Check the validation output and inspect `netflix_subscription_support_priority_report.csv`. The prompt previews are local text templates. No external AI service is required.
