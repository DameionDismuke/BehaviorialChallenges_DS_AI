# Python: Two Difficult Production Challenges

**Project context:** Python/RAG coding practice and the read-only slicing interview exercise

**Behavioral question:** What were the most difficult problems I dealt with when working with Python, why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Code that runs is not necessarily code that works.

---

## Production issue 1: A slicing boundary silently changes which items are retained

### 1. What I would notice (problem and impact)

A batch pipeline is meant to discard the last k invalid records, but it retains the first k instead, or drops everything when k is zero. I would notice output counts diverge at certain batch sizes without an exception. The actual known experience is the read-only interview slicing exercise, not a production incident.

### 2. Why I would consider this difficult

Every expression is legal Python. A superficially plausible output on one batch hides a broken contract at zero, oversized k or a different list length.

### 3. Technical root cause to validate

The code uses items[:k] instead of items[:-k] for dropping a tail, and does not handle k=0 explicitly. Since -0 equals 0, items[:-0] is empty.

### 4. Metrics I would investigate

Retained count vs expected max(n-k, 0) for nonnegative k; dropped valid records; invariant failures; downstream coverage. Example: n=10, k=2 should retain 8, but items[:2] retains 2; k=0 should retain 10, not 0.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would stop publishing affected batches and preserve the input for replay.
2. I would trace counts at each transformation and write the intended input/output contract in plain English.
3. I would run small examples for k=0, 1, n and n+1 to reproduce the failure.
4. I would reject negative k and return items[:] when k==0, otherwise items[:-k], if the business rule is to drop the last k.
5. I would add boundary tests and properties for output length and order, and use a named helper instead of unexplained slicing.
6. I would replay affected batches and compare counts and downstream results before restoring publication.

### 6. Research and findings

**Research-backed mechanism:** [Python data model: slicing](https://docs.python.org/3/reference/datamodel.html) describes slice behavior and negative indices. My finding: syntactically valid slices can silently violate business invariants. The zero boundary is especially easy to miss.

### 7. Hands-on reproduction and verification

With items=list(range(10)), assert trim_tail(items, 0)==items, trim_tail(items, 2)==items[:8], trim_tail(items, 20)==[]. This is a practice extension of the actual interview exercise.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to read code by tracing real values, not by recognizing familiar syntax. This strengthens my debugging and interview skills.

### 9. Handwritten summary

- **Problem:** A slicing boundary silently changes which items are retained.
- **Root cause:** The code uses items[:k] instead of items[:-k] for dropping a tail, and does not handle k=0 explicitly. Since -0 equals 0, items[:-0] is empty.
- **Metric:** Retained count vs expected max(n-k, 0) for nonnegative k
- **Lesson:** I learned to read code by tracing real values, not by recognizing familiar syntax. This strengthens my debugging and interview skills.

### 10. My 30–60 second interview practice answer

> One area I have been working on is reading Python logic that runs without errors but gives the wrong result. In a slicing exercise I missed the difference between keeping the first k items and dropping the last k. I would extend that into a production-style batch example, check input and output counts, and test zero and oversized values. I would make the business rule explicit and add boundary tests. The lesson is that successful execution does not prove the logic is correct.

### 11. Questions I should be ready to answer

- What does items[:-0] return?
- What if k is negative?
- How would I test this without running code?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: An async API stalls because synchronous work blocks the event loop

### 1. What I would notice (problem and impact)

An AI API handles one request quickly but becomes slow under concurrent calls, even with low CPU utilization. I would notice health-check latency rises alongside model calls while the downstream provider's own latency is stable.

### 2. Why I would consider this difficult

The endpoint is declared async, yet a synchronous SDK call or blocking sleep prevents the event loop from serving other coroutines. A single-user test may not reveal the bottleneck.

### 3. Technical root cause to validate

Blocking I/O executes directly inside an async handler. Awaiting a surrounding coroutine does not turn its synchronous work into non-blocking I/O.

### 4. Metrics I would investigate

Event-loop lag p95/p99; concurrent throughput; request p95; slow callback count; executor queue depth. Example: ten 200 ms blocking calls can serialize roughly 2 seconds of work on one loop, ignoring overhead; truly concurrent I/O may overlap.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would cap incoming concurrency and protect health checks while investigating.
2. I would inspect event-loop lag, slow callback traces and provider latency under concurrent load.
3. I would reproduce with time.sleep inside async def versus asyncio.sleep, then isolate the real blocking SDK call.
4. I would prefer a native async client, or use asyncio.to_thread for bounded blocking I/O when appropriate; use processes or suitable native code for CPU-bound work.
5. I would configure timeouts and concurrency limits and account for the fact that canceling an await does not necessarily stop a running thread.
6. I would compare identical concurrent workloads and test saturation, shutdown and cancellation behavior.

### 6. Research and findings

**Research-backed mechanism:** [Python: Developing with asyncio](https://docs.python.org/3/library/asyncio-dev.html) documents debug mode, slow callbacks and offloading blocking code. My finding: async is a scheduling contract, not a guarantee that every operation is non-blocking.

### 7. Hands-on reproduction and verification

Run 10 coroutines with time.sleep(0.2), then with await asyncio.sleep(0.2); measure total elapsed time and a periodic heartbeat delay. Repeat with a bounded thread offload for blocking I/O.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to reason about runtime scheduling and backpressure, skills that transfer directly to agent tools and API services.

### 9. Handwritten summary

- **Problem:** An async API stalls because synchronous work blocks the event loop.
- **Root cause:** Blocking I/O executes directly inside an async handler. Awaiting a surrounding coroutine does not turn its synchronous work into non-blocking I/O.
- **Metric:** Event-loop lag p95/p99
- **Lesson:** I learned to reason about runtime scheduling and backpressure, skills that transfer directly to agent tools and API services.

### 10. My 30–60 second interview practice answer

> I would investigate a Python API that is fast for one request but slow for concurrent users. I would compare provider latency with event-loop lag and look for a synchronous SDK call inside an async endpoint. I would reproduce it with a blocking sleep, then use a native async client or bounded thread offload for blocking I/O. I would measure throughput and tail latency under the same load. That taught me that using async def alone does not make code non-blocking.

### 11. Questions I should be ready to answer

- When should I use asyncio.to_thread?
- How do I detect event-loop lag?
- Does cancellation stop a running thread?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Code that runs is not necessarily code that works. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
