# SollmaFin A/B Test: Onboarding Experiment Analysis

Analysis of an A/B test for **SollmaFin**, a mobile and web app for online trading of financial assets (stocks, currencies, crypto, ETFs and more). The project is part of the Yandex Practicum data analyst track. The task is to evaluate whether a new educational onboarding improves user investment activity without hurting conversion to the first deposit.

## Business context

SollmaFin targets beginner investors in four Latin American markets: Mexico, Brazil, Colombia and Argentina. The app gets roughly 700 new installs per day, but many users do not buy assets after their first deposit, and many who do never make a second deposit. Key product metrics have stopped growing.

The product team suspects low financial literacy: users buy high-risk assets without understanding the risks, lose money and churn. To address this, they redesigned onboarding to explain the differences between asset types and their risks. The concern was that a heavier onboarding could scare users away from depositing and from riskier investments, so an A/B test was run.

## Experiment design

- **Participants:** new users who registered between 2 and 15 June 2025.
- **Groups:** users were randomly split into two equal groups.
  - **Control:** standard onboarding with no mandatory education.
  - **Test:** updated onboarding with detailed information about assets and risks.
- **Observation window:** one week of activity after assignment.

### Hypotheses

1. **Growth:** educational onboarding helps users understand investing, so more of them will make a second deposit.
2. **Risk:** information about possible losses will discourage some beginners, lowering conversion to the first deposit.
3. **Additional:** users who choose high-risk assets after the new onboarding will return and make a second deposit more often than before.

### Metrics

| Role | Metric |
|---|---|
| Key | Average total deposit amount per user (including users who only installed or opened the app) |
| Guardrail | Conversion from registration to first deposit |
| Supporting 1 | Conversion from first deposit to second deposit |
| Supporting 2 | Average total deposit amount per user with at least one deposit |

The key and guardrail metrics were expected not to decline, and the supporting metrics were expected to grow.

## What this project does

1. **Historical data analysis** (users acquired 1 April – 1 June 2025)
   - New user acquisition dynamics and segmentation (country, platform)
   - Key steps of the user funnel
   - Deposit metrics, including average deposit amounts
2. **A/B test analysis**
   - Comparing control and test groups and checking the statistical significance of differences
   - Studying the effect of the new onboarding on paying users with a **bootstrap**, focusing on the lower and upper percentiles of the deposit distribution
3. **Conclusions and recommendations** on rolling out the feature and improving user experience and monetization

## Data

The notebook loads two CSV files directly from URLs, so it needs an internet connection. They are not included in this repository:

- `pa_sollmafin_hist.csv`: historical actions of new users acquired from 1 April to 1 June 2025, up to their second deposit.
- `pa_sollmafin_abt.csv`: all actions of users who registered from 2 to 15 June 2025, already assigned to A/B groups.

| Field | Description |
|---|---|
| `user_id` | Unique user identifier |
| `country_code` | ISO country code (BR, MX, AR, CO) |
| `platform` | `mobile` or `web` |
| `first_ts` / `first_dt` | Timestamp and date of the user's first appearance |
| `event_ts` | Event timestamp |
| `event_name` | Event name |
| `amount` | Deposit amount |
| `asset` | Type of asset purchased |
| `risk_level` | `low`, `medium` or `high` |
| `ab_test` | A/B experiment name (A/B dataset only) |
| `group` | Experiment group (A/B dataset only) |

## Repository structure

```
sollmafin-ab-test/
├── sollmafin_ab_test.ipynb   # full analysis
├── README.md
└── requirements.txt
```

## Running the notebook

```bash
pip install -r requirements.txt
jupyter notebook sollmafin_ab_test.ipynb
```

## Stack

Python, pandas, NumPy, matplotlib, SciPy / statsmodels (statistical tests and bootstrap).

## Results

**In short:** the new onboarding lost some users early but brought more of them back for a second deposit. Small deposits got smaller and large ones got larger, while average deposits per user did not change significantly.

9,415 new users: 4,847 in control and 4,568 in test.

| Metric | Control | Test | Change | p-value |
|---|---|---|---|---|
| **Key:** average deposit per user | 90.24 | 92.46 | +2.5% | 0.338 (not significant) |
| **Guardrail:** registration to first deposit | 71.5% | 70.0% | -1.5 pp | 0.121 (not significant) |
| **Supporting 1:** first to second deposit | 20.3% | 32.6% | +12.4 pp | < 0.001 |
| **Supporting 2:** average deposit per paying user | 135.50 | 141.40 | +4.4% | 0.040 |

**What happened along the funnel** (share of all new users):

- Onboarding completed: 83.8% in control, 75.8% in test
- Asset purchased: 36.6% in control, 43.3% in test
- Second deposit: 13.5% in control, 21.3% in test

**Deposit size per paying user** (bootstrap, 3,228 payers in control and 2,987 in test):

| Percentile | Test minus control | 95% CI |
|---|---|---|
| 25th | -46.93 | -50.00 to -44.00 |
| 50th (median) | -23.40 | -28.00 to -19.00 |
| 75th | +20.38 | +11.00 to +29.50 |

Smaller deposits became smaller and larger ones became larger. This fits the two effects the notebook set out to test: some users grew more cautious after learning about the risks, while more engaged users invested more. The two effects partly cancel out, which helps explain why the average barely moved.

**By risk level:** second-deposit conversion differed significantly for users whose first asset was high or low risk, but not for medium risk.

### Recommendation

Do not roll out the new onboarding as it is. Shorten it to win back the 8 points lost at completion, keep the content about asset risk, and test again for longer than one week to see whether the extra second deposits raise revenue.

### Limitations

- The groups are not quite equal (51.5% and 48.5%). With a planned 50/50 split, a gap this large is unlikely to be chance (chi-square p = 0.004), so the assignment should be checked before trusting the results fully.
- Each user was observed for only one week, so long-term effects are unknown.
- Metrics for paying users compare only those who deposited, so the two groups may differ in who they include.
