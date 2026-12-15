# Agentic AI Engineering: Two Difficult Production Challenges

**Project context:** Electronic Arts: game-build QA investigations

**Behavioral question:** What were the most difficult problems I dealt with when working with Agentic AI Engineering, why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Never confuse autonomy with reliability.

---

## Production issue 1: Cross-build evidence contamination

### 1. What I would notice (problem and impact)

The review package looks convincing, but the crash log belongs to build 104 and the reproduction result belongs to build 105. I would notice that QA cannot reproduce the conclusion using the build identified in the report.

### 2. Why I would consider this difficult

Every agent can return a successful tool response and valid JSON. The failure only becomes visible when I compare evidence across agents. A newer build can change while an investigation is still running.

### 3. Technical root cause to validate

The orchestrator passes a mutable latest-build reference instead of an immutable build ID. Agent handoffs validate JSON shape but not evidence lineage; parallel state updates can also merge incompatible evidence.

### 4. Metrics I would investigate

Cross-build mismatch rate = evidence items with wrong build ID / checked evidence items (e.g., 8/100 = 8%); invalid packages = packages with any mismatch / packages reviewed; escalation rate; duplicate tool calls per case. My regression gate is zero mixed-build packages, not zero escalations.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would first quarantine affected review packages and keep release approval with QA.
2. I would trace case ID, requested build ID, returned build ID and evidence ID through each tool span.
3. I would replay a build switch between two mocked agent calls to prove the hypothesis.
4. I would pin the build and case at intake, then require each tool call and returned artifact to carry those identifiers.
5. I would merge evidence by immutable IDs, validate lineage separately from schema, and route mismatches to a bounded retry or human review.
6. I would replay old and new builds concurrently, compare metrics, and roll out behind a feature flag.

### 6. Research and findings

**Research-backed mechanism:** [LangGraph graph API](https://langchain-ai.github.io/langgraph/concepts/low_level/) explains shared state and reducers for merging updates. My finding: a reducer can combine structurally valid records without proving they refer to the same build. This is a design reference, not proof that EA used LangGraph.

### 7. Hands-on reproduction and verification

Mock two build APIs, switch the latest alias after the first call and assert that no report mixes build IDs. Test parallel updates, missing IDs and duplicate evidence.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to treat provenance as a business invariant, not an optional field. This carries over to RAG citations and distributed services.

### 9. Handwritten summary

- **Problem:** Cross-build evidence contamination.
- **Root cause:** The orchestrator passes a mutable latest-build reference instead of an immutable build ID. Agent handoffs validate JSON shape but not evidence lineage; parallel state updates can also merge incompatible evidence.
- **Metric:** Cross-build mismatch rate = evidence items with wrong build ID / checked evidence items (e.g., 8/100 = 8%)
- **Lesson:** I learned to treat provenance as a business invariant, not an optional field. This carries over to RAG citations and distributed services.

### 10. My 30–60 second interview practice answer

> The tricky part for me would be that every agent looks healthy on its own. A log agent could read one build while another reads a newer build, and the final report combines them. I would trace the build and evidence IDs, reproduce the build change, and pin the investigation to one immutable build. Then I would enforce that ID at every tool boundary and send conflicts to QA. I would measure cross-build mismatches and invalid packages. The lesson is that structured output is not the same as valid evidence.

### 11. Questions I should be ready to answer

- Why is JSON Schema not enough?
- What happens if the original build is unavailable?
- How do I handle concurrent evidence updates?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: Checkpoint replay creates duplicate QA tickets

### 1. What I would notice (problem and impact)

A workflow pauses for approval or loses its worker after a ticket is accepted. On resume, QA sees two tickets for one defect even though the workflow eventually reports success.

### 2. Why I would consider this difficult

A checkpoint protects graph state, not necessarily an external side effect. A timeout cannot tell me whether the ticket service committed the action before losing its response.

### 3. Technical root cause to validate

The write occurs before the durable workflow boundary and the retry replays it. A new request ID is generated on every attempt, so the ticket service cannot identify the duplicate.

### 4. Metrics I would investigate

Duplicate side-effect rate = extra accepted tickets / intended ticket writes (e.g., 6/100 = 6%); resume success rate; ambiguous writes awaiting reconciliation; time to recover. Target zero duplicate tickets in crash-injection tests.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would pause automatic ticket creation and reconcile duplicates without deleting evidence.
2. I would correlate checkpoint IDs, case IDs, ticket IDs and attempts, especially around approval and timeout events.
3. I would inject a failure immediately after the mock API commits but before the checkpoint saves.
4. I would persist a stable action ID before issuing the write and use the same idempotency key on retry if supported.
5. I would move writes behind approval and use a durable action ledger or outbox, reconciling ambiguous outcomes with the downstream system before retrying.
6. I would test crashes before and after commit, duplicate resumes and concurrent workers, then canary the change.

### 6. Research and findings

**Research-backed mechanism:** [LangGraph interrupts](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/) and [functional API](https://langchain-ai.github.io/langgraph/how-tos/use-functional-api/) describe replay and the need for idempotent side effects. My finding: durable execution is not an exactly-once guarantee for external actions.

### 7. Hands-on reproduction and verification

Use a fake ticket API that commits then raises a timeout; resume twice with the same action key. Assert one external ticket. If the provider cannot deduplicate or look up writes, stop and reconcile rather than claiming exactly-once delivery.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to separate reasoning from irreversible actions. Human approval, durable execution and idempotency solve different problems.

### 9. Handwritten summary

- **Problem:** Checkpoint replay creates duplicate QA tickets.
- **Root cause:** The write occurs before the durable workflow boundary and the retry replays it. A new request ID is generated on every attempt, so the ticket service cannot identify the duplicate.
- **Metric:** Duplicate side-effect rate = extra accepted tickets / intended ticket writes (e.g., 6/100 = 6%)
- **Lesson:** I learned to separate reasoning from irreversible actions. Human approval, durable execution and idempotency solve different problems.

### 10. My 30–60 second interview practice answer

> I would investigate a case where resuming an agent workflow creates a duplicate QA ticket. The agent may have completed the external write, but the checkpoint never recorded it. I would reproduce that failure between the write and the checkpoint, then persist an action ID before the call and reuse it on retries. If the result is uncertain, I would reconcile it instead of blindly repeating the call. My main metric would be duplicate side effects. That taught me why reliable agent orchestration requires more than a checkpointer.

### 11. Questions I should be ready to answer

- Why is a checkpoint not a transaction with the ticket API?
- Where should the idempotency key live?
- What if the downstream service has no idempotency support?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Never confuse autonomy with reliability. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
