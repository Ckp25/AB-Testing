# Analysis of a Segmented Ad Campaign A/B Test

## Abstract

This report presents a comprehensive analysis of an A/B test for a new advertising campaign. The primary objective was to determine if a new ad creative (ad group) could generate a statistically and practically significant lift in user conversions compared to the existing public service announcement (psa group). The experiment was conducted on a dataset of 588,101 users, characterized by a highly imbalanced 96/4 traffic split between the treatment and control groups.

The analysis followed a rigorous methodology, beginning with gated sanity checks to validate the experiment's integrity, including tests for Sample Ratio Mismatch (SRM) and user uniqueness. A deep segmentation analysis based on user engagement (total ads seen) was performed, revealing that the ad's impact was not uniform across the user base.

The overall result showed a **statistically significant 43.1% relative lift** in conversions (p < 0.001). However, segmentation revealed this lift was driven entirely by the "High Engagement" user segment, which saw a **55.8% lift** (p < 0.001). The ad had no significant impact on "Low" or "Medium" engagement users. A financial analysis, assuming a $50 value per conversion and a $2.00 CPM, projects an expected incremental net profit of **$1.50 per user** for the high-engagement segment. The final recommendation is to launch the new ad campaign, targeted exclusively at this profitable user segment.

## 1. Introduction

In digital advertising, continuous optimization of creative assets is essential for maximizing return on investment. A/B testing provides a robust framework for quantifying the impact of changes, but a top-level analysis can often hide crucial nuances in user behavior. A successful campaign may not resonate with all users equally, and understanding these differences is key to developing efficient, targeted strategies.

This analysis examines data from an A/B test designed to evaluate a new advertisement. The dataset comprises 588,101 users assigned to either a treatment group (ad) that saw the new creative or a control group (psa) that saw a public service announcement. A notable feature of this experiment is the highly imbalanced traffic allocation, with approximately 96% of users in the treatment group and 4% in the control.

### Primary Goals

1. To determine if the new ad provides a statistically significant lift in the overall conversion rate
2. To investigate whether the ad's effectiveness varies across different user engagement levels, thereby identifying the most receptive audience segment

This report details the full analytical workflow, from initial data validation and exploratory analysis to segmented statistical testing and a final financial impact assessment. The findings provide a clear, data-driven recommendation for the strategic rollout of the new campaign.

## 2. Methodology

The analysis was conducted using a structured, multi-step approach to ensure the validity of the results and to extract deep, actionable insights. The entire workflow was encapsulated in a master function in Python, ensuring reproducibility.

### 2.1 Data Overview & Preprocessing

- **Total Records:** 588,101
- **Treatment Group (ad):** 564,577 users (~96%)
- **Control Group (psa):** 23,524 users (~4%)
- **Key Metrics:** 
  - `converted` (bool)
  - `total_ads` (int)
  - `most_ads_day` (str)

No missing values were present, and no significant data cleaning was required.

### 2.2 Gated Sanity Checks

Before proceeding with the main analysis, a series of automated checks were performed to validate the integrity of the experiment. The analysis would only proceed if all checks were passed.

#### Sample Ratio Mismatch (SRM)
A Chi-Squared Goodness of Fit test was performed to verify that the observed 96/4 traffic split was statistically consistent with the expected allocation.

#### User Uniqueness
The dataset was checked to ensure no user id was assigned to more than one test group.

#### Statistical Power
A power analysis was conducted to determine the Minimum Detectable Effect (MDE) of the experiment. This check ensures the test was sensitive enough to detect a practically significant lift, given the small size of the control group.

### 2.3 User Segmentation

To understand the ad's impact on different user types, users were segmented into three tiers based on their engagement, measured by total ads seen:

- **Low Engagement:** Users in the bottom 25th percentile of ad viewership
- **Medium Engagement:** Users between the 25th and 75th percentiles
- **High Engagement:** Users in the top 25th percentile

This segmentation was achieved using `pandas.cut` on the quantiles of the total ads distribution.

### 2.4 Statistical Testing

The primary statistical method used was the **two-proportion Z-test**, which is appropriate for comparing conversion rates (a binomial metric) between two independent groups. The validity of the Z-test was confirmed by checking the Success-Failure condition, which was easily met due to the large sample size.

Tests were performed with a significance level (α) of 0.05 on:
- The entire dataset to determine the overall average treatment effect
- Each of the three engagement segments individually

For each test, the p-value, relative lift, and a 95% confidence interval for the lift were calculated.

## 3. Results and Analysis

The analysis revealed a strong overall performance for the new ad, with segmentation uncovering the specific user group responsible for the success.

### 3.1 Overall Performance

The new ad demonstrated a strong and statistically significant positive impact on the overall user base.

| Metric | Value |
|--------|-------|
| Treatment Conversion Rate | 2.55% |
| Control Conversion Rate | 1.79% |
| **Relative Lift** | **+43.1%** |
| P-value | < 0.0001 |
| 95% Confidence Interval for Lift | [31.3%, 54.9%] |

The extremely low p-value and the entirely positive confidence interval confirm that the new ad is, on average, significantly more effective than the control.

### 3.2 Segmented Performance Analysis

The segmentation analysis provided a much clearer picture of the ad's impact. The overall lift was driven exclusively by the "High Engagement" segment.

| Engagement Level | Relative Lift | P-value | 95% CI for Lift | Result |
|------------------|---------------|---------|-----------------|--------|
| **High** | **+55.8%** | **< 0.0001** | **[42.1%, 69.4%]** | **Significant Lift** |
| Medium | -8.7% | 0.8190 | [-31.5%, 14.1%] | No Significant Effect |
| Low | +19.5% | 0.2638 | [-47.6%, 86.6%] | No Significant Effect |

As shown in the table, the ad had no statistically significant impact on users in the Low and Medium engagement tiers. For the High engagement group, however, the effect was massive and unambiguous.

## 4. Financial Impact Assessment

To translate these statistical findings into a business case, a financial analysis was performed on the winning "High Engagement" segment. This model calculates the incremental net profit per user generated by the new ad.

### Assumptions
- **Value per Conversion:** $50.00
- **Cost per Ad Impression (CPM):** $2.00 ($0.002 per ad)

### Calculation

The analysis computes the expected net value per user for both the treatment and control paths and finds the difference.

| Metric | Value |
|--------|-------|
| Net Value per User (Control) | $2.54 |
| Net Value per User (Treatment) | $4.04 |
| **Expected Incremental Value per User** | **+$1.50** |
| 95% Confidence Interval for Incremental Value | [+$1.14, +$1.87] |

The results indicate that for every high-engagement user shown the new ad, the business can expect to make an additional **$1.50 in profit**, after accounting for all ad costs. The entirely positive confidence interval suggests this is a low-risk, high-reward opportunity.

## 5. Conclusion and Recommendation

The A/B test for the new ad campaign was a clear success, but its effectiveness is highly concentrated within a specific user segment.

### Conclusion
The new ad is significantly more effective than the control, but **only for highly-engaged users**. For the majority of the user base, it provides no statistical benefit.

### Recommendation
**Launch the new ad campaign, but target it exclusively to the "High Engagement" user segment** (users who have historically seen more than 27 ads).

This targeted approach will allow the business to:
- Capture the full ~56% lift and ~$1.50 incremental profit per user from the receptive audience
- Avoid unnecessary ad spend on segments where the ad is ineffective
- Maximize ROI through data-driven targeting

This strategy represents a data-driven path to a successful and profitable campaign launch.



