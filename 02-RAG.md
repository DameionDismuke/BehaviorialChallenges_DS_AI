# Retrieval-Augmented Generation: Two Difficult Production Challenges

**Project context:** Capital One: governed policy knowledge base

**Behavioral question:** What were the most difficult problems I dealt with when working with Retrieval-Augmented Generation, why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Relevant information is not necessarily valid information.

---

## Production issue 1: Correct citation, wrong effective date

### 1. What I would notice (problem and impact)

A policy assistant cites an authentic document, but its guidance applies to last quarter. I would notice complaints concentrated around policy rollout dates rather than general questions.

### 2. Why I would consider this difficult

Both the old and new policy are semantically relevant. A high similarity score and a real citation can hide the fact that the evidence is invalid for the requested date or jurisdiction.

### 3. Technical root cause to validate

Chunk metadata loses the parent's effective interval or scope. Retrieval ranks both revisions together without a mandatory as-of-date and authorization filter.

### 4. Metrics I would investigate

Temporal violation rate = returned evidence outside requested interval / evidence checked (e.g., 12/200 = 6%); valid-policy answer rate on labeled as-of-date tests; authorized coverage; abstention rate. Track historical queries separately from current queries.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would flag disputed answers and require manual policy verification.
2. I would trace query date, policy ID, revision, chunk IDs and authorization scope.
3. I would build a paired test set where the same question has different answers before and after a policy change.
4. I would propagate policy ID, effective_from, effective_to and access metadata to every chunk, then apply mandatory filters before ranking where supported.
5. I would rerank only eligible candidates, verify citation lineage and abstain if valid evidence is missing or ambiguous.
6. I would regression-test exact boundaries, future policies, overlapping versions and denied access before rollout.

### 6. Research and findings

**Research-backed mechanism:** [OpenSearch document-level security](https://docs.opensearch.org/latest/security/access-control/document-level-security/) illustrates document-level constraints. My finding: authorization and temporal validity must be enforced as explicit constraints, not left to similarity ranking. Verify the deployed Serverless collection's supported controls; managed-cluster DLS is not automatically a Serverless feature.

### 7. Hands-on reproduction and verification

Create two fictional policies with overlapping vocabulary and non-overlapping dates; run the same query at two dates and assert the expected revision and citation. Include a denied user and a missing-policy case.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned that relevance, authority, authorization and time are separate dimensions of evidence quality.

### 9. Handwritten summary

- **Problem:** Correct citation, wrong effective date.
- **Root cause:** Chunk metadata loses the parent's effective interval or scope. Retrieval ranks both revisions together without a mandatory as-of-date and authorization filter.
- **Metric:** Temporal violation rate = returned evidence outside requested interval / evidence checked (e.g., 12/200 = 6%)
- **Lesson:** I learned that relevance, authority, authorization and time are separate dimensions of evidence quality.

### 10. My 30–60 second interview practice answer

> One RAG problem I would focus on is a system giving a confident answer with a real citation, but citing an expired policy. I would trace the policy revision and effective date all the way from ingestion to retrieval. The solution is not changing the embedding model. I would carry the effective dates and access metadata into each chunk, filter before ranking, and test questions on both sides of a policy change. If the correct evidence is unavailable, the system should abstain. My lesson is that relevance does not automatically mean validity.

### 11. Questions I should be ready to answer

- How do I handle a historical query?
- Why not simply retrieve the newest document?
- How do I enforce access at retrieval time?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: A delayed ingestion event resurrects old policy content

### 1. What I would notice (problem and impact)

After a policy update, the index initially contains the new version but later starts returning old chunks again. The source bucket remains correct, so a normal ingestion success dashboard looks healthy.

### 2. Why I would consider this difficult

Events can arrive late, be duplicated and finish out of order. A worker can spend longer embedding an old file than a newer worker, allowing the old job to publish last.

### 3. Technical root cause to validate

The S3-triggered pipeline uses last-completed-write wins. It has no durable monotonic revision check at publish time and does not retire old chunk IDs atomically from the active revision manifest.

### 4. Metrics I would investigate

Index regression rate = active revisions that move backward / publication attempts; source-index mismatch rate (e.g., 5/250 = 2%); duplicate-event count; ingestion freshness p95; orphan active chunks. Target zero backward publications in replay tests.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would freeze affected policy publication and compare source versions with the active manifest.
2. I would inspect S3 object key, version ID, sequencer, job timing and index revision in ingestion traces.
3. I would force revision 7 to finish after revision 8 in a test.
4. I would store per-object sequencer state and assign an authoritative monotonic business revision; S3 sequencers are comparable only for the same object key.
5. I would stage immutable chunks, validate the complete revision and conditionally advance a durable active manifest. Use supported index version guards where available, and keep old revisions inaccessible to current queries.
6. I would reconcile source and index, replay duplicates and late deletes, then monitor freshness and rollback to a known valid manifest if needed.

### 6. Research and findings

**Research-backed mechanism:** [AWS S3 event ordering and duplicates](https://aws.amazon.com/blogs/storage/manage-event-ordering-and-duplicate-events-with-amazon-s3-event-notifications/) documents out-of-order delivery and per-key sequencer tracking. [OpenSearch Index API](https://docs.opensearch.org/latest/api-reference/document-apis/index-document/) describes version guards. My finding: event deduplication alone does not prevent stale job publication; the final commit needs a guard. Confirm API support for Serverless before choosing implementation.

### 7. Hands-on reproduction and verification

Run two workers with artificial delays and duplicate events; assert the active revision remains 8, and only complete revision 8 chunks are eligible. Test deletion with a durable tombstone.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to treat the RAG index as a derived data product that needs consistency and reconciliation, not just a vector store.

### 9. Handwritten summary

- **Problem:** A delayed ingestion event resurrects old policy content.
- **Root cause:** The S3-triggered pipeline uses last-completed-write wins. It has no durable monotonic revision check at publish time and does not retire old chunk IDs atomically from the active revision manifest.
- **Metric:** Index regression rate = active revisions that move backward / publication attempts
- **Lesson:** I learned to treat the RAG index as a derived data product that needs consistency and reconciliation, not just a vector store.

### 10. My 30–60 second interview practice answer

> I would investigate why an updated policy appears correct and then rolls back in search. I would compare source versions with ingestion logs and reproduce an older embedding job finishing last. S3 events can arrive out of order, so I would add revision checks, stage chunks under immutable IDs and publish only if the revision is still current. I would measure source-to-index mismatches and backward publications. The lesson is that a good retrieval algorithm cannot compensate for an inconsistent index.

### 11. Questions I should be ready to answer

- How do S3 sequencers work across keys?
- Why do I need a publish-time guard?
- How would I handle deleted documents?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Relevant information is not necessarily valid information. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
