# How often did the 311 model flag a delay?

The test covered 136,083 New York City service requests from January through June 2026. A delay here means the request remained open for more than seven calendar days. The model could only use information available when the request came in.

## Reviewing the highest scores

Of the 13,609 requests with the highest scores, 10,602 took longer than a week. That is 77.9%, compared with 19.6% across the full test sample.

That group contained 39.7% of all 26,679 delays. A team reviewing only those requests would have missed 16,077 delays. The scores help prioritize human review. They cannot tell staff which cases to close or ignore.

## Where the estimates differed from the results

| Month | Requests | Average predicted delay rate | Actual delay rate |
| --- | ---: | ---: | ---: |
| 2026-01 | 27,422 | 16.27% | 19.26% |
| 2026-02 | 18,996 | 16.05% | 18.07% |
| 2026-03 | 24,498 | 16.45% | 19.71% |
| 2026-04 | 23,544 | 21.23% | 24.18% |
| 2026-05 | 21,536 | 16.07% | 17.72% |
| 2026-06 | 20,087 | 17.89% | 18.06% |

The model underestimated delays in every test month. March had the largest gap, about 3.3 percentage points. These figures describe a historical sample of three four-hour windows each week. They do not measure current service performance.

## Check the numbers

- [Test results](../reports/baseline_metrics.json) contains the overall totals under `models.logistic_no_geography.test`. Multiply the number reviewed by precision and round to the nearest request to recover the count of delays in the top group.
- [Monthly results](../reports/diagnostics.json) contains the monthly figures under `monthly_test_metrics`.
- [Model card](../MODEL_CARD.md) explains the training period, sampling limits and inputs.
- [NYC Open Data](https://data.cityofnewyork.us/d/erm2-nwe9) publishes the underlying 311 records.
