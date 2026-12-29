---
title: "Search Discoverability: Predicting Content Opportunity for Review"
---

# Search Discoverability: Predicting Content Opportunity for Review

**Machine Learning Capstone — FlyRank AI Internship**

**Author:** Harshal Barhate

## Abstract

This study investigates whether historical Google Search Console performance signals can help prioritize webpages for content review and potential refresh. Using the FlyRank ML Internship warehouse, I constructed monthly page-level datasets and defined a decline label as a reduction of at least 20% in monthly search impressions. A Logistic Regression model using historical impressions, clicks, and average search position was evaluated with a chronological train-test split and compared against a majority-class baseline. The model achieved an F1 score of 0.3947 on the test periods, outperforming the baseline F1 score of 0.0000, although its recall remained limited. The resulting model scores were used to rank 97,109 eligible webpages into three human-review priority groups, providing an experimental decision-support approach rather than an automated content-refresh decision.

## 1. Introduction and Problem Statement

Content teams often manage large numbers of webpages and have limited time to review each page. Identifying which pages may need attention can help allocate review resources more effectively.

This project explores the following research question:

**Can historical search-performance signals be used to prioritize webpages for content review and potential refresh?**

The objective is to develop a repeatable machine learning workflow that:

- Uses historical search-performance data.
- Identifies webpages that may experience a future decline in search impressions.
- Evaluates model performance using time-aware validation.
- Produces a ranked list of webpages for human review.

The project does not attempt to prove that refreshing a webpage will improve its rankings or traffic. It provides a preliminary prioritization signal for content teams.

## 2. Data and Preparation

### 2.1 Dataset

The analysis uses the FlyRank ML Internship warehouse hosted on Hugging Face.

The primary source was the `fact_content_daily_performance` table, which contains daily page-level performance records.

The warehouse contains data from January 2025 through June 2026. This analysis used monthly partitions from November 2025 through May 2026 for feature construction, label development, and recommendation scoring.

The following historical Google Search Console signals were used:

- Search impressions.
- Search clicks.
- Average search position.

Page records were matched using anonymized client and content identifiers. These identifiers were used for data joins and were excluded from model features.

### 2.2 Data Quality and Eligibility

To improve consistency, a page was eligible for a monthly dataset only when Google Search Console data was available for at least 90% of the calendar days in that month.

Pages with zero previous-month impressions were excluded from decline-label construction because a percentage decline could not be meaningfully calculated from a zero baseline.

The monthly datasets were constructed using DuckDB and Python. Data preparation and eligibility checks were performed before model training.

### 2.3 Target Label

The target variable was `is_declining_label`.

A page was assigned:

- **1 — Declining:** Next-month impressions decreased by at least 20% compared with previous-month impressions.
- **0 — Not declining:** Next-month impressions did not decrease by at least 20%.

This is a proxy label based on observed monthly impression changes. It does not establish why a decline occurred.

The combined monthly modelling dataset contained 339,820 page-period records:

- No decline: 227,823 records.
- Decline: 111,997 records.

## 3. Methodology

### 3.1 Feature Engineering

Three historical features were selected:

| Feature | Description |
|---|---|
| `impressions` | Previous-month search impressions |
| `clicks_previous_month` | Previous-month search clicks |
| `avg_position_previous_month` | Average of available daily average-position values for the previous month |

The features were constructed from the previous month, while the target was calculated from the following month's impressions.

The target label and future-month performance values were excluded from model inputs.

### 3.2 Model

A Logistic Regression classifier was used as the initial machine learning model.

The pipeline included:

- StandardScaler for feature standardization.
- Logistic Regression with balanced class weights.
- A maximum of 1,000 iterations.
- A fixed random state for reproducibility.

A majority-class Dummy Classifier was used as the baseline.

### 3.3 Validation Design

A chronological split was used to evaluate performance on later prediction periods.

**Training periods:** November 2025 to February 2026.

**Testing periods:** March 2026 and April 2026.

The training dataset contained 187,004 records, while the test dataset contained 152,816 records.

This design evaluates the model on later time periods rather than randomly mixing observations from different months.

However, the same webpages and clients may appear across different periods. The evaluation is therefore time-aware but not a strict client-group holdout.

### 3.4 Leakage Prevention

The target label, future-month impressions, and target-derived trend fields were not included as model features.

The model used only historical impressions, clicks, and average position from the previous month.

The final recommendation dataset was also checked for duplicate content IDs, missing values, and forbidden target or future-performance columns. All integrity checks passed.

## 4. Results

### 4.1 Time-Aware Model Performance

The Logistic Regression model was evaluated on the March and April 2026 prediction periods.

| Metric | Logistic Regression | Majority-Class Baseline |
|---|---:|---:|
| Accuracy | 0.5179 | 0.4986 |
| Precision | 0.5327 | 0.0000 |
| Recall | 0.3135 | 0.0000 |
| F1 Score | 0.3947 | 0.0000 |

The Logistic Regression model performed better than the majority-class baseline on the reported metrics.

However, its recall of 0.3135 indicates that it missed many pages that experienced the defined impression decline. Its predictive performance is therefore modest.

### 4.2 Performance by Test Period

| Prediction period | Records | Decline rate | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| March 2026 | 72,750 | 49.68% | 0.5043 | 0.5017 | 0.3115 | 0.3844 |
| April 2026 | 80,066 | 50.57% | 0.5302 | 0.5633 | 0.3153 | 0.4043 |

Performance was relatively similar across the two test periods, although the model's ability to identify declining pages remained limited.

### 4.3 Feature Interpretation

The standardized Logistic Regression coefficients were:

| Feature | Coefficient |
|---|---:|
| Previous-month impressions | 0.4018 |
| Previous-month clicks | -0.1871 |
| Previous-month average position | 0.0111 |

Impressions had the largest coefficient magnitude among the three features.

These coefficients describe model associations and should not be interpreted as causal effects.

## 5. Ranked Content Recommendations

After model evaluation, the trained model was applied to eligible May 2026 page records to generate a ranked recommendation queue.

The scoring dataset contained **97,109 eligible webpages**.

Pages were ranked by their model-generated decline scores and divided into three percentile-based review groups.

| Priority | Pages | Share | Recommended action |
|---|---:|---:|---|
| Priority 1 — Review First | 9,710 | 10% | Manual content review |
| Priority 2 — Review Next | 19,422 | 20% | Schedule content review |
| Monitor | 67,977 | 70% | Continue monitoring |

### Recommendation Interpretation

The Priority 1 group had an average historical impression count of 15,516.43 and an average model score of 0.6392.

The Priority 2 group had an average historical impression count of 2,881.91 and an average model score of 0.5026.

The Monitor group had an average historical impression count of 646.67 and an average model score of 0.4725.

These are relative ranking groups. The model scores have not been established as calibrated probabilities of future decline.

The recommended workflow is:

1. Begin with the Priority 1 group.
2. Review content quality, relevance, accuracy, and freshness.
3. Check whether the page has already been updated or has other explanations for its performance.
4. Schedule appropriate pages from Priority 2 for further review.
5. Continue monitoring the remaining pages.
6. Make content changes only after human assessment.

The ranked output is intended to support review allocation, not automatically trigger content updates.

## 6. Limitations and Honest Framing

This project has several limitations.

**Modest predictive performance:** The model achieved an F1 score of 0.3947 and recall of 0.3135 on the time-aware test set. It should not be treated as a reliable standalone prediction system.

**Limited feature set:** Only impressions, clicks, and average position were used. Other factors such as content quality, search intent, backlinks, competition, and content freshness were not incorporated into the final model.

**Label limitations:** A 20% reduction in monthly impressions is a chosen proxy threshold. It does not necessarily mean that a page needs refreshing.

**Data availability:** Monthly eligibility required at least 90% Google Search Console coverage. Differences in data availability may affect which pages are included.

**Client and page variation:** The chronological split was not a strict client-group holdout. Repeated pages and clients may occur across training and test periods.

**Average position calculation:** The feature was calculated as the average of available daily average-position values, rather than an impression-weighted average.

**No causal conclusion:** The analysis does not establish that content refreshes cause improvements in search performance.

The model should therefore be treated as an experimental decision-support baseline. Human review and additional validation are necessary before operational use.

## 7. Conclusion

This capstone developed an end-to-end workflow for exploring content-review prioritization using historical search-performance data.

The workflow included data preparation, monthly feature engineering, decline-label construction, time-aware model evaluation, baseline comparison, leakage checks, and ranked recommendations.

The Logistic Regression model performed better than the majority-class baseline, but its predictive performance remained modest. Applying the model to May 2026 records produced a ranked queue of 97,109 webpages, divided into three review-priority groups.

The results demonstrate a possible way to organize content-review effort using historical search signals. Further work should investigate additional features, client-aware validation, score calibration, and performance on a separate untouched future test period.

## 8. Reproducibility

The analysis was performed using Python, DuckDB, Pandas, NumPy, and Scikit-learn in Google Colab.

The executed capstone notebook and supporting assignment work are available in the public repository:

**GitHub repository:**  
https://github.com/Harshal-Bsys27/flyrank_internship-ML

**Capstone notebook:**  
https://github.com/Harshal-Bsys27/flyrank_internship-ML/blob/main/work/notebooks/ml_capstone_search_discoverability.ipynb

The notebook documents the data preparation, feature engineering, modelling, evaluation, recommendation generation, and integrity checks.

Individual page-level recommendation records and raw data exports are not included in this public paper.

## 9. Acknowledgments and Data Credit

Built on the [FlyRank ML Internship dataset](https://flyrank.ai).

I acknowledge FlyRank for providing the internship dataset and the opportunity to work on this machine learning research project.
