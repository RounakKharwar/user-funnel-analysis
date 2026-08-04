# User Signup & Purchase Funnel Analysis

A product analytics case study evaluating event-level tracking data across a 5-step user onboarding and checkout funnel. This project analyzes stage-to-stage conversion rates, identifies friction bottlenecks, evaluates data quality tracking anomalies, and proposes actionable product recommendations.

---

## Executive Summary

- **Baseline Site Visitors**: 200 unique users
- **Completed Purchases**: 44 unique users
- **Overall Funnel Conversion Rate**: 22.0%
- **Primary Percentage Bottleneck**: Details Filled -> Email Verified (45.8% drop)
- **Primary Volume Loss**: Signup Started -> Details Filled (54 users lost)

---

## Funnel Performance Metrics

| Stage # | Funnel Stage | Unique Users | Stage Conversion Rate | Drop-Off Rate | Users Lost |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 1 | `visited_site` | 200 | 100.0% (Baseline) | 0.0% | 0 |
| 2 | `signup_started` | 150 | 75.0% | 25.0% | 50 |
| 3 | `details_filled` | 96 | 64.0% | 36.0% | 54 |
| 4 | `email_verified` | 52 | 54.2% | 45.8% | 44 |
| 5 | `purchase_completed` | 44 | 84.6% | 15.4% | 8 |

---

## Key Findings & Bottleneck Analysis

### 1. Relative Percent Bottleneck
The transition from **`details_filled` to `email_verified`** suffered the steepest relative drop-off at **45.8%** (only 54.2% of users who filled details went on to verify their email). This represents the primary friction point in the user flow.

### 2. Absolute Volume Loss
The step from **`signup_started` to `details_filled`** had the largest raw drop in user volume, losing **54 unique users** (36.0% drop).

### 3. Data Quality & Tracking Anomalies
Analyzing individual user journeys revealed non-sequential tracking patterns:
- **44 users** completed a purchase directly after starting signup, skipping `details_filled` and `email_verified`.
- This behavior points to express payment methods (such as Apple Pay, Google Pay, or 1-click checkout) or unlogged telemetry events in intermediate stages.

---

## Additional Insights

### Time-to-Convert
- **`visited_site` -> `signup_started`**: Average 19.8 minutes
- **`signup_started` -> `details_filled`**: Average 23.5 minutes

### Segment Comparison (Even vs. Odd User IDs)
- **Even User IDs**: 100 initial visitors -> 22 completed purchases (22.0% conversion)
- **Odd User IDs**: 100 initial visitors -> 22 completed purchases (22.0% conversion)
- Funnel drop-offs were identical across both user segments, confirming that friction is driven by product UX rather than cohort-specific behavior.

---

## Product Recommendations

1. **Reduce Email Verification Friction**: Replace mandatory inline code entry with standard OTP auto-fill or one-click magic links to prevent losing 45.8% of users at verification.
2. **Allow Post-Purchase Verification**: Permit users to complete their order first and verify their email on the order confirmation screen or via follow-up email.
3. **Streamline Details Collection**: Reduce required input fields on the details form to minimize the initial loss of 54 users post-signup.

---

## Tools & Methodology

- **Python**: `pandas` for data manipulation, `matplotlib` / `seaborn` for visualization.
- **SQL**: `duckdb` using CTEs, window functions (`LAG`), and aggregation queries.
- **Environment**: Google Colab
