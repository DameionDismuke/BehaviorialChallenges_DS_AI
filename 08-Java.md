# Java: Two Difficult Production Challenges

**Project context:** Foundational enterprise Java practice; no specific employer incident verified

**Behavioral question:** What were the most difficult problems I dealt with when working with Java, why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Understand the behavioral contracts behind the language.

---

## Production issue 1: A mutable cache key makes entries effectively unreachable

### 1. What I would notice (problem and impact)

A session lookup returns null even though a cache inspection shows an entry for the same logical object. I would notice cache misses and repeated object creation after a user attribute changes.

### 2. Why I would consider this difficult

The code compiles and there is no exception. The object is still in the map, but the lookup uses a hash/equality state different from the one used when it was inserted.

### 3. Technical root cause to validate

A mutable field contributes to equals and hashCode on a key inserted into a HashMap. Changing that field violates the collection's key stability expectation.

### 4. Metrics I would investigate

Unexpected cache miss rate; duplicate logical keys; cache entry growth; lookup p95. Example: 10/100 lookups miss after controlled key mutation = 10% in a test, not production.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would inspect key insertion and lookup paths and temporarily bypass an unsafe cache if necessary.
2. I would record the key's stable ID and hash before and after mutation without logging sensitive attributes.
3. I would reproduce the miss with a minimal HashMap unit test.
4. I would replace object keys with immutable value keys using stable identifiers, keeping mutable state in the value.
5. I would audit equals/hashCode consistency and rebuild contaminated cache entries instead of trying to mutate keys back.
6. I would test mutation, equality and repeated lookups, then monitor cache misses and memory after rollout.

### 6. Research and findings

**Research-backed mechanism:** [Oracle Java Map contract](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html) warns that changing equality-relevant fields while an object is a map key has unspecified behavior. My finding: this is a violated data-structure contract, not a random cache issue.

### 7. Hands-on reproduction and verification

Create a User key whose equals/hashCode depend on id; put it in a HashMap and change id. Demonstrate the failed lookup for the chosen implementation, then use an immutable ID key and verify access.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to understand object identity, value equality and immutability before choosing data structures.

### 9. Handwritten summary

- **Problem:** A mutable cache key makes entries effectively unreachable.
- **Root cause:** A mutable field contributes to equals and hashCode on a key inserted into a HashMap. Changing that field violates the collection's key stability expectation.
- **Metric:** Unexpected cache miss rate
- **Lesson:** I learned to understand object identity, value equality and immutability before choosing data structures.

### 10. My 30–60 second interview practice answer

> One Java problem I would study is a cache entry that is still present but cannot be retrieved. I would inspect how the key is created and notice that a field used in equals and hashCode changes after insertion. I would reproduce it with a small HashMap test, then use an immutable identifier as the key and keep mutable data in the value. I would measure unexpected misses and duplicate entries. The lesson is that the language's data structures depend on contracts that the developer has to respect.

### 11. Questions I should be ready to answer

- How do equals and hashCode relate?
- Why does an immutable key help?
- Would ConcurrentHashMap fix a mutable key?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: ThreadLocal request context survives into the next pooled request

### 1. What I would notice (problem and impact)

An application audit log occasionally associates a background request with the previous request's correlation or tenant context. I would notice that single-request tests pass and the problem appears only after worker reuse or exceptions.

### 2. Why I would consider this difficult

Each request appears to have isolated context, but the thread is reused across requests. The defect may only appear on an error path that skips cleanup.

### 3. Technical root cause to validate

A ThreadLocal is set per request but remove is not executed in a finally block. Pooled threads retain the prior value; relying on that value for authorization would make the impact more serious.

### 4. Metrics I would investigate

Context mismatch count / audited requests; requests missing explicit context; retained values on idle workers in tests; memory trend. Example: 3/100 fault-injected reused-worker requests inherit the prior correlation ID = 3%.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would stop trusting affected audit fields, contain any potential access issue and notify the appropriate owners.
2. I would correlate worker thread ID, request ID and context lifecycle without logging credentials.
3. I would force two requests onto a single-thread executor, make the first throw, then inspect the second.
4. I would prefer explicit immutable request context; where ThreadLocal is required, set and remove or restore it in a finally block at the request boundary.
5. I would ensure context propagation is explicit across async tasks and that authorization is independently enforced.
6. I would test exceptions, nested contexts and worker reuse, then verify audit isolation and memory behavior.

### 6. Research and findings

**Research-backed mechanism:** [Oracle Thread-Local Variables](https://docs.oracle.com/en/java/javase/24/core/thread-local-variables.html) documents pooled-thread value leakage and potential retention. My finding: thread-local is not automatically request-local when threads are reused.

### 7. Hands-on reproduction and verification

Use Executors.newSingleThreadExecutor; set a ThreadLocal in task A and throw before cleanup. Task B should expose the stale value; repeat with try/finally and assert it is absent.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned that state lifetime must match the business operation, not the lifetime of the worker thread.

### 9. Handwritten summary

- **Problem:** ThreadLocal request context survives into the next pooled request.
- **Root cause:** A ThreadLocal is set per request but remove is not executed in a finally block. Pooled threads retain the prior value; relying on that value for authorization would make the impact more serious.
- **Metric:** Context mismatch count / audited requests
- **Lesson:** I learned that state lifetime must match the business operation, not the lifetime of the worker thread.

### 10. My 30–60 second interview practice answer

> I would investigate a Java service that occasionally attaches the wrong correlation ID to a request. I would check whether the same pool thread handled both requests and reproduce an exception that skips cleanup. ThreadLocal values belong to the thread, not the request. I would use explicit request context or guarantee cleanup in finally, then test worker reuse and failure paths. My metric would be cross-request context mismatches. That taught me to distinguish resource lifetime from business state lifetime.

### 11. Questions I should be ready to answer

- Why can a pooled thread retain values?
- How does finally help?
- How should async tasks receive context?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Understand the behavioral contracts behind the language. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
