# AI Engineering: Two Difficult Production Challenges

**Project context:** Electronic Arts and Capital One: production AI application design

**Behavioral question:** What were the most difficult problems I dealt with when working with AI Engineering, why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Treat model and service calls as unreliable dependencies.

---

## Production issue 1: Retry amplification turns a brief dependency failure into an outage

### 1. What I would notice (problem and impact)

A short model-service slowdown causes latency and error rates to keep rising even after incoming request volume stabilizes. I would notice many more model calls than user requests and growing queue depth.

### 2. Why I would consider this difficult

Every individual retry policy seems reasonable. The problem emerges only when retries at the API, orchestration and SDK layers multiply under load.

### 3. Technical root cause to validate

Several layers retry the same transient failure with independent deadlines and no shared retry budget. Timed-out work may still consume downstream capacity.

### 4. Metrics I would investigate

Attempt amplification = downstream calls / logical requests; p95/p99 latency; throttles per minute; queue age; cost per completed request. Three attempts at each of three nested layers can produce up to 27 downstream attempts for one logical request; this is a theoretical worst case, not measured traffic.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would shed nonessential workload and reduce retry concurrency to protect the dependency.
2. I would correlate logical request IDs with nested attempt IDs and deadline timestamps.
3. I would inject 429 and timeout responses under load to verify which layers retry.
4. I would centralize retries at one appropriate boundary, enforce a total deadline and budget, apply exponential backoff with jitter and honor Retry-After where provided.
5. I would cap concurrency, distinguish permanent errors and use a safe fallback or explicit unavailable response.
6. I would load-test recovery, monitor queue drain and canary the change with rollback thresholds.

### 6. Research and findings

**Research-backed mechanism:** [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) explains how retries sustain overload. [AWS Builders' Library: Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) explains bounded retry design and idempotency. My finding: local resilience rules can create system-level instability.

### 7. Hands-on reproduction and verification

Use a fake dependency that returns throttling errors under concurrency. Compare attempts per request and recovery time for nested retries versus a shared budget.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to think about reliability across service boundaries, not just within one function.

### 9. Handwritten summary

- **Problem:** Retry amplification turns a brief dependency failure into an outage.
- **Root cause:** Several layers retry the same transient failure with independent deadlines and no shared retry budget. Timed-out work may still consume downstream capacity.
- **Metric:** Attempt amplification = downstream calls / logical requests
- **Lesson:** I learned to think about reliability across service boundaries, not just within one function.

### 10. My 30–60 second interview practice answer

> A difficult AI engineering problem would be a short model slowdown turning into a bigger outage. I would notice that model calls increase faster than user requests. I would trace retries through the API, orchestrator and SDK, then reproduce throttling under load. I would put retries at one controlled boundary, set a total deadline and cap concurrency. I would measure attempt amplification, queue age and tail latency. The lesson is that a retry intended to make a system reliable can actually make the whole system less reliable.

### 11. Questions I should be ready to answer

- Why does backoff alone not fix nested retries?
- What should I retry?
- How do I protect a downstream provider during recovery?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: Token quota reservation throttles requests despite low actual output

### 1. What I would notice (problem and impact)

Most answers are short, yet inference returns throttling errors during bursts. I would notice that actual output tokens seem low while configured maximum output tokens are much larger.

### 2. Why I would consider this difficult

Request counts and average actual token usage do not fully explain admission behavior. Provider quota accounting can reserve capacity before generation and differ by model.

### 3. Technical root cause to validate

The service uses a large max_tokens value for every request, regardless of task. Concurrent requests reserve more capacity than needed under the applicable Bedrock quota rules.

### 4. Metrics I would investigate

Throttle rate = throttled attempts / total attempts; input/output token counts; configured max_tokens distribution; initial reserved-versus-final token usage when observable; truncation rate; p95 latency. Illustrative: 20 requests each configured for 4,000 output tokens request far more initial capacity than 20 configured for 500, even if both generate about 200 tokens each.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would limit concurrency temporarily and preserve high-priority traffic.
2. I would inspect provider quota scope, model-specific token accounting, CloudWatch metrics and request configuration.
3. I would replay the same requests with different output limits at fixed concurrency and compare throttles and completion quality.
4. I would set task-specific output budgets based on observed lengths and structured response needs.
5. I would implement token-aware admission control and avoid retrying into quota exhaustion; monitor truncation and valid output rate.
6. I would canary the limits and adjust only after checking both reliability and answer completeness.

### 6. Research and findings

**Research-backed mechanism:** [AWS Bedrock token accounting](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas-token-burndown.html) describes initial quota deductions, max_tokens and model-specific token usage. My finding: optimize requested capacity as well as actual generation. Exact accounting depends on the model and endpoint; this example does not claim a historical EA or Capital One quota rule.

### 7. Hands-on reproduction and verification

Build a mock token bucket with a reservation and refund on completion. Run identical workloads with two output caps and measure admission, truncation and completion.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned that capacity planning for AI needs to consider token budgets, concurrency and provider semantics, not just requests per second.

### 9. Handwritten summary

- **Problem:** Token quota reservation throttles requests despite low actual output.
- **Root cause:** The service uses a large max_tokens value for every request, regardless of task. Concurrent requests reserve more capacity than needed under the applicable Bedrock quota rules.
- **Metric:** Throttle rate = throttled attempts / total attempts
- **Lesson:** I learned that capacity planning for AI needs to consider token budgets, concurrency and provider semantics, not just requests per second.

### 10. My 30–60 second interview practice answer

> I would look at a system getting throttled even though most AI answers are short. I would check the configured output limit, model quota rules and concurrent requests rather than only looking at actual output tokens. I would reproduce the workload with different limits, then set task-specific budgets and token-aware admission control. I would monitor throttling, latency and truncation together. That taught me that AI capacity is not measured in requests alone; how much capacity each request asks for matters too.

### 11. Questions I should be ready to answer

- How do token quotas differ from billing?
- How do I prevent truncation?
- What metrics show a quota problem instead of service failure?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Treat model and service calls as unreliable dependencies. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
