# AI Engineering: A Difficult Technical Challenge

> **Study context:** Electronic Arts and Capital One: production LLM application reliability
>
> **Evidence status:** Profile-aligned practice case; the exact failure and results have not been verified.

## Behavioral question

What was the most difficult problem you faced when starting to work with AI Engineering, why was it difficult, and what did you learn?

## 1. Problem

A successful LLM prototype starts failing under concurrent workloads. Slow or malformed model responses trigger retries, increasing queue depth and token use. Some requests time out even when the model provider is otherwise available.

## 2. Why it was difficult

The failure emerges from interactions between model latency, concurrency, deadlines and retries. Making the prompt better does not resolve cascading failures.

## 3. Technical root cause

Unbounded or poorly coordinated retries, missing end-to-end deadlines and insufficient backpressure amplify transient failures.

## 4. Step-by-step resolution

1. Instrument each request with correlation IDs, per-stage latency and retry counts.
2. Set end-to-end deadlines and propagate remaining time to downstream calls.
3. Retry only transient errors with capped exponential backoff and jitter.
4. Limit concurrency and apply queue backpressure; use idempotency for side-effecting operations.
5. Validate output contracts; use an explicit fallback or failure state when recovery is unsafe.
6. Load-test failures and version prompts, model settings and regression evaluations.

## 5. Metrics and verification

Track: p95 end-to-end latency; timeout rate; retry amplification; queue depth; token cost per successful request; schema validation failure rate.

Record baseline and post-fix measurements from an actual test or verified project evidence. No numerical improvements are assumed.

## 6. Hands-on reproduction

Use a mock LLM endpoint that randomly delays or fails. Compare naive immediate retries with bounded retries, timeouts and concurrency limits under the same synthetic workload.

## 7. What I learned

A production AI feature is a distributed software system. Reliability must be engineered around model uncertainty and external dependencies.

## 8. Professional growth

I can reason about operational failure modes, capacity, observability, cost and maintainability, not just model responses.

## 9. Handwritten summary

- **Problem:** A successful LLM prototype starts failing under concurrent workloads. Slow or malformed model responses trigger retries, increasing queue depth and token use. Some requests time out even when the model provider is otherwise available.
- **Why hard:** The failure emerges from interactions between model latency, concurrency, deadlines and retries. Making the prompt better does not resolve cascading failures.
- **Root cause:** Unbounded or poorly coordinated retries, missing end-to-end deadlines and insufficient backpressure amplify transient failures.
- **Key lesson:** A production AI feature is a distributed software system. Reliability must be engineered around model uncertainty and external dependencies.

## 10. Interview practice (30–60 seconds)

In a practice scenario, the challenge is that a successful LLM prototype starts failing under concurrent workloads. Slow or malformed model responses trigger retries, increasing queue depth and token use. Some requests time out even when the model provider is otherwise available. What makes it difficult is that the failure emerges from interactions between model latency, concurrency, deadlines and retries. Making the prompt better does not resolve cascading failures. The root cause is unbounded or poorly coordinated retries, missing end-to-end deadlines and insufficient backpressure amplify transient failures. My approach would be to instrument each request with correlation IDs, per-stage latency and retry counts. Then I would load-test failures and version prompts, model settings and regression evaluations. The main lesson is that a production AI feature is a distributed software system. Reliability must be engineered around model uncertainty and external dependencies.

## 11. Follow-up questions

- Which errors should be retried?
- What is retry amplification?
- How do you prevent a retry from repeating a side effect?

## Personal evidence to add before an interview

- Actual incident, scope and impact:
- What I personally implemented versus team contributions:
- Verified measurements or observed result:
- What I would do differently today:

Use first-person past-tense claims only for work actually performed. Keep hypothetical incidents and unmeasured outcomes labeled as such.
