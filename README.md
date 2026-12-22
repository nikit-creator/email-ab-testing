# Email Campaign A/B Test

Does a personalised email subject line get more purchases than a generic one?

> The data is **simulated** for learning purposes. The results show the method, not a real business outcome.

## Steps
1. Calculated the sample size (3,835 users per group needed).
2. Simulated 8,000 users, randomly split into A (generic) and B (personalised).
3. Checked for missing values, duplicates and sample ratio mismatch.
4. Compared conversion rates with a two-proportion z-test and 95% confidence interval.
5. Explored results by device.
6. Estimated revenue impact.

## Results
| Metric | Value |
|---|---|
| Conversion, A | 10.12% (411 of 4,063) |
| Conversion, B | 13.28% (523 of 3,937) |
| Difference | 3.17 points (31.3% relative lift) |
| 95% confidence interval | 1.76 to 4.58 points |
| p-value | below 0.0001 |

B also did better on both desktop and mobile (exploratory).

**Recommendation (for this simulation):** roll out B. At an assumed ₹500 per purchase, that is about ₹15.8 lakh extra per 100,000 emails (range ₹8.8 to 22.9 lakh).

## Limitations
Simulated data, one metric, and no check of unsubscribes or long-term effects.

## Tools
Python, pandas, NumPy, SciPy, statsmodels, Matplotlib

## How to run
```
pip install pandas numpy scipy statsmodels matplotlib notebook
jupyter notebook email_ab_test.ipynb
```
