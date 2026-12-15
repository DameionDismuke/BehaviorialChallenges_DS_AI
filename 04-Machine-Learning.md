# Machine Learning: A Difficult Technical Challenge

> **Study context:** Medtronic: medical alert ranking
>
> **Evidence status:** Profile-aligned practice case using synthetic data; no clinical outcome or actual incident is asserted.

## Behavioral question

What was the most difficult problem you faced when starting to work with Machine Learning, why was it difficult, and what did you learn?

## 1. Problem

An alert-ranking model shows strong aggregate performance, but predicted probabilities are overconfident and recall is weaker for a particular patient subgroup.

## 2. Why it was difficult

An overall metric can hide subgroup failures. False negatives and false positives have different operational consequences, and calibration can deteriorate when data distributions change.

## 3. Technical root cause

Aggregate evaluation masks heterogeneity, and random row-level splits can leak patient-specific patterns across training and testing. Probability estimates may also be miscalibrated.

## 4. Step-by-step resolution

1. Split training, validation and test data by patient; use temporal validation when appropriate.
2. Compare a gradient-boosted baseline with a PyTorch sequence model using the same evaluation protocol.
3. Measure PR-AUC, precision and recall across relevant subgroups and thresholds.
4. Inspect reliability diagrams and Brier score; fit calibration on separate validation data.
5. Choose thresholds with clinical and operational stakeholders rather than optimizing a metric in isolation.
6. Define input-quality checks, conservative fallbacks and drift monitoring.

## 5. Metrics and verification

Track: PR-AUC; subgroup recall; false negatives per defined population; Brier score; calibration error; alert burden.

Record baseline and post-fix measurements from an actual test or verified project evidence. No numerical improvements are assumed.

## 6. Hands-on reproduction

Use synthetic patient IDs with repeated observations. Compare random-row and patient-level splits, then inspect calibration and subgroup recall.

## 7. What I learned

A high score is not proof of safe or useful model behavior. Evaluation must reflect deployment conditions and error consequences.

## 8. Professional growth

I became more deliberate about leakage, risk, calibration, validation design and model selection.

## 9. Handwritten summary

- **Problem:** An alert-ranking model shows strong aggregate performance, but predicted probabilities are overconfident and recall is weaker for a particular patient subgroup.
- **Why hard:** An overall metric can hide subgroup failures. False negatives and false positives have different operational consequences, and calibration can deteriorate when data distributions change.
- **Root cause:** Aggregate evaluation masks heterogeneity, and random row-level splits can leak patient-specific patterns across training and testing. Probability estimates may also be miscalibrated.
- **Key lesson:** A high score is not proof of safe or useful model behavior. Evaluation must reflect deployment conditions and error consequences.

## 10. Interview practice (30–60 seconds)

In a practice scenario, the challenge is that an alert-ranking model shows strong aggregate performance, but predicted probabilities are overconfident and recall is weaker for a particular patient subgroup. What makes it difficult is that an overall metric can hide subgroup failures. False negatives and false positives have different operational consequences, and calibration can deteriorate when data distributions change. The root cause is aggregate evaluation masks heterogeneity, and random row-level splits can leak patient-specific patterns across training and testing. Probability estimates may also be miscalibrated. My approach would be to split training, validation and test data by patient; use temporal validation when appropriate. Then I would define input-quality checks, conservative fallbacks and drift monitoring. The main lesson is that a high score is not proof of safe or useful model behavior. Evaluation must reflect deployment conditions and error consequences.

## 11. Follow-up questions

- Why split by patient?
- What is calibration versus discrimination?
- Why might a simpler model be preferable?

## Personal evidence to add before an interview

- Actual incident, scope and impact:
- What I personally implemented versus team contributions:
- Verified measurements or observed result:
- What I would do differently today:

Use first-person past-tense claims only for work actually performed. Keep hypothetical incidents and unmeasured outcomes labeled as such.
