# Machine Learning: Two Difficult Production Challenges

**Project context:** Medtronic: alert ranking and clinical decision support

**Behavioral question:** What were the most difficult problems I dealt with when working with Machine Learning, why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Measure performance against real-world consequences.

---

## Production issue 1: A high-ranking model produces unreliable probabilities

### 1. What I would notice (problem and impact)

An alert model ranks cases reasonably well, but a score near 0.8 corresponds to a much lower observed event frequency in a subgroup. I would notice inconsistent alert volumes at the same threshold.

### 2. Why I would consider this difficult

AUROC measures ranking, not probability reliability. A good aggregate score can obscure subgroup behavior, and clinical error costs differ. This is alert support, not autonomous diagnosis.

### 3. Technical root cause to validate

Training uses resampling or weighted loss and the serving score is treated as a calibrated probability. The validation population and prevalence may differ from deployment.

### 4. Metrics I would investigate

AUROC and PR-AUC; reliability diagrams and Brier score; recall at fixed alert budget; false negatives per subgroup with confidence intervals. Example: 40 events among 100 predictions near 0.8 gives observed frequency 0.4 in that bin.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would keep clinical review and existing safety fallback in place.
2. I would confirm the outcome definition, label delay and patient-level/time splits to rule out leakage.
3. I would compare calibration and threshold behavior by approved cohort and alert volume.
4. I would fit a calibration model on a separate representative validation set, comparing sigmoid and isotonic methods without fitting on the test set.
5. I would select operating thresholds with clinical stakeholders using recall, alert burden and safety constraints.
6. I would validate on untouched patients and later time windows, shadow deploy, and monitor calibrated scores and subgroup uncertainty.

### 6. Research and findings

**Research-backed mechanism:** [scikit-learn probability calibration](https://scikit-learn.org/stable/modules/calibration.html) distinguishes probability reliability from discrimination and describes reliability diagrams. My finding: Brier score is useful but not a pure calibration measure; I would inspect reliability plots too.

### 7. Hands-on reproduction and verification

Train a small classifier on resampled synthetic data, calibrate against a representative holdout and compare reliability diagrams and recall at an alert budget. Do not use real patient data.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned that the best model is the one that supports the actual decision safely, not necessarily the one with the highest single metric.

### 9. Handwritten summary

- **Problem:** A high-ranking model produces unreliable probabilities.
- **Root cause:** Training uses resampling or weighted loss and the serving score is treated as a calibrated probability. The validation population and prevalence may differ from deployment.
- **Metric:** AUROC and PR-AUC
- **Lesson:** I learned that the best model is the one that supports the actual decision safely, not necessarily the one with the highest single metric.

### 10. My 30–60 second interview practice answer

> One difficult ML problem would be a model with strong ranking metrics but unreliable probabilities. For alert ranking, I would check calibration and recall at the actual alert budget, not just AUROC. I would use patient-level splits, compare subgroups and fit calibration on a separate validation set. Then I would agree on a threshold with clinical stakeholders and test it on untouched data. I learned that performance has to be measured against the consequences of the decision, not just a leaderboard metric.

### 11. Questions I should be ready to answer

- What is the difference between AUROC and calibration?
- Why separate calibration and test sets?
- What if a subgroup has very few outcomes?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: Training-serving skew from delayed sensor events

### 1. What I would notice (problem and impact)

Offline validation is stable but online alert scores shift after a feature pipeline deployment. I would notice an increase in missing rolling features and alerts concentrated on records with delayed events.

### 2. Why I would consider this difficult

The model artifact has not changed. Offline feature jobs can use data that was unavailable at the moment of prediction, while live processing receives late or missing events.

### 3. Technical root cause to validate

The offline rolling window uses event time and later-arriving events; the online path uses processing time or a different missing-value default. Training sees information unavailable at serving time.

### 4. Metrics I would investigate

Feature parity mismatch rate = differing features / paired comparisons; late-event rate; missingness per feature; score delta distribution; recall at fixed budget once outcomes mature. Example: 90/1,000 paired feature records differ = 9% record-level mismatch.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would restore the known-good feature path or conservative fallback while investigating.
2. I would compare versioned model and feature code and capture privacy-safe feature snapshots at inference.
3. I would reconstruct point-in-time training records using both event time and availability time.
4. I would inject late, duplicated and missing sensor events into offline and online pipelines to isolate the mismatch.
5. I would share feature definitions and missing-value rules, define late-arrival policy and train from point-in-time-correct features.
6. I would shadow compare feature vectors and scores, then evaluate delayed labels before controlled rollout.

### 6. Research and findings

**Research-backed mechanism:** [Google Rules of ML, Rule 29](https://developers.google.com/machine-learning/guides/rules-of-ml) recommends saving serving features to reduce training-serving skew. My finding: event-time correctness must include what was actually available when a prediction occurred.

### 7. Hands-on reproduction and verification

Simulate sensor readings with event and arrival timestamps. Compare a retrospective rolling average with an as-of-availability average; assert online/offline equality for the same cutoff.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to treat feature generation as part of the model contract and version it alongside the model.

### 9. Handwritten summary

- **Problem:** Training-serving skew from delayed sensor events.
- **Root cause:** The offline rolling window uses event time and later-arriving events; the online path uses processing time or a different missing-value default. Training sees information unavailable at serving time.
- **Metric:** Feature parity mismatch rate = differing features / paired comparisons
- **Lesson:** I learned to treat feature generation as part of the model contract and version it alongside the model.

### 10. My 30–60 second interview practice answer

> I would investigate an alert model that performs well offline but changes behavior in production without a model update. My first step would be comparing the actual serving features with the training features. Delayed sensor events can make offline rolling averages look more complete than what was available live. I would reproduce that with late events, align the feature definitions and train with point-in-time data. I would track feature parity and alert recall after labels arrive. That taught me that model reliability starts before inference.

### 11. Questions I should be ready to answer

- What is point-in-time correctness?
- How is skew different from drift?
- How do I validate without immediate labels?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Measure performance against real-world consequences. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
