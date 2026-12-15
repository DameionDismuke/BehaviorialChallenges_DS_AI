# Data Science: Two Difficult Production Challenges

**Project context:** Roblox: moderation analytics and gaming telemetry

**Behavioral question:** What were the most difficult problems I dealt with when working with Data Science, why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Understand how data was generated before trusting it.

---

## Production issue 1: Moderation labels hide unreported harmful content

### 1. What I would notice (problem and impact)

A classifier looks effective on reported and reviewed chat, but audit samples reveal harmful content among messages that were never reported. I would notice that performance depends heavily on the report source and language segment.

### 2. Why I would consider this difficult

The labeled dataset can be huge yet systematically biased. Unreviewed does not mean safe, and changing the review threshold changes what gets labeled next.

### 3. Technical root cause to validate

The labeling process is selective: user reports and queue policy determine which messages are reviewed. Evaluation treats that convenience sample as the target population.

### 4. Metrics I would investigate

Review coverage = reviewed messages / eligible messages by segment; audited prevalence; recall on independent audit labels; weighted false-negative rate with uncertainty; reviewer agreement. Example: 20/200 independently audited positives missed = 10% missed-positive rate in that sample, not a population estimate without weights.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would clarify the population and sampling frame, then stop interpreting reported-only accuracy as platform-wide accuracy.
2. I would compare label coverage by language, channel and report source, accounting for privacy and review capacity.
3. I would draw a stratified random audit sample including unreported messages and obtain independent labels under approved procedures.
4. I would compare prevalence and recall across strata, using sampling weights and confidence intervals when appropriate.
5. I would adjust sampling and evaluation, and flag low-coverage groups for review instead of treating missing labels as negatives.
6. I would monitor coverage and audit estimates over time as slang and moderation policy change.

### 6. Research and findings

**Research-backed mechanism:** [Lakkaraju et al., The Selective Labels Problem (2017)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5958915/) shows why outcomes observed through human decisions may not represent the underlying population. My finding: the same mechanism can affect moderation evaluation, even if this specific Roblox scenario is hypothetical.

### 7. Hands-on reproduction and verification

Generate a synthetic dataset where harmful messages in one group are less likely to be reported. Compare reported-only recall with random-audit recall and weighted estimates.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to investigate how ground truth is selected before optimizing a model. More observations do not fix systematic missingness.

### 9. Handwritten summary

- **Problem:** Moderation labels hide unreported harmful content.
- **Root cause:** The labeling process is selective: user reports and queue policy determine which messages are reviewed. Evaluation treats that convenience sample as the target population.
- **Metric:** Review coverage = reviewed messages / eligible messages by segment
- **Lesson:** I learned to investigate how ground truth is selected before optimizing a model. More observations do not fix systematic missingness.

### 10. My 30–60 second interview practice answer

> The difficult part about data science is that the data can look clean but still give the wrong picture. In moderation, I would challenge an evaluation built only from reported messages because unreported content is not necessarily safe. I would compare label coverage, take an independent stratified audit sample and measure recall across segments. If the two evaluations disagree, I would change the sampling strategy before changing the model. That taught me to understand where the labels come from, not just how many I have.

### 11. Questions I should be ready to answer

- Why are unreported messages not negative labels?
- How do I weight a stratified sample?
- How would I quantify uncertainty?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: A gaming experiment appears to improve engagement because telemetry disappears

### 1. What I would notice (problem and impact)

A 50/50 experiment shows higher engagement in treatment, but the number of users with usable session events is unexpectedly lower in that group. I would notice the missing users are concentrated on one client version.

### 2. Why I would consider this difficult

The random assignment can be correct while the analysis dataset is biased after assignment. A statistically significant KPI does not rescue missing telemetry.

### 3. Technical root cause to validate

A treatment-side change alters event flush behavior on session exit, and an inner join on session telemetry excludes users without an event. Missingness differs between groups.

### 4. Metrics I would investigate

Sample ratio mismatch (SRM) chi-square on unique assigned versus analyzed users; telemetry join rate; missing-session rate by client and variant; intent-to-treat engagement. Example: expected 5,000/5,000, observed 5,000/4,500 analyzed; chi-square against equal observed total = 26.32, indicating a serious imbalance to investigate.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would suspend the rollout recommendation and verify the assignment source independently.
2. I would compute SRM on assigned IDs and again after each pipeline join to find where imbalance begins.
3. I would segment missingness by client build, OS, geography and session length without exposing personal data.
4. I would replay session exit on the affected client and compare emitted versus ingested events.
5. I would repair instrumentation and use the assignment table as the denominator; missing engagement remains unknown unless a zero is justified.
6. I would rerun or extend the experiment under an approved analysis plan, and only interpret lift after data quality checks pass.

### 6. Research and findings

**Research-backed mechanism:** [Microsoft Research: Diagnosing Sample Ratio Mismatch in A/B Testing](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/) documents SRM as a prerequisite check and how selective data loss can bias results. [PlayFab experimentation guidance](https://learn.microsoft.com/en-us/xbox/playfab/live-service-management/game-configuration/experiments/experimentation-keys) discusses client telemetry changes as a cause. My finding: assignment validity and observation validity are distinct.

### 7. Hands-on reproduction and verification

Simulate equal random assignment, then drop 10% of treatment users selectively. Calculate SRM before and after the join and show why observed engagement lift is biased.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned that statistical significance means little if the measurement pipeline is broken. Data quality is part of experiment design.

### 9. Handwritten summary

- **Problem:** A gaming experiment appears to improve engagement because telemetry disappears.
- **Root cause:** A treatment-side change alters event flush behavior on session exit, and an inner join on session telemetry excludes users without an event. Missingness differs between groups.
- **Metric:** Sample ratio mismatch (SRM) chi-square on unique assigned versus analyzed users
- **Lesson:** I learned that statistical significance means little if the measurement pipeline is broken. Data quality is part of experiment design.

### 10. My 30–60 second interview practice answer

> I would investigate a case where an experiment shows positive engagement but loses more treatment users in the analysis. I would first compare the assignment counts, then trace every join until I find the imbalance. I would segment it by client version and test how session telemetry is emitted. Once the logging is repaired, I would rerun the analysis using the correct denominator. I would track sample ratio mismatch and join coverage. The lesson is to validate the experiment before trusting the outcome.

### 11. Questions I should be ready to answer

- What is SRM?
- Why not impute all missing sessions as zero?
- When would I rerun the experiment?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Understand how data was generated before trusting it. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
