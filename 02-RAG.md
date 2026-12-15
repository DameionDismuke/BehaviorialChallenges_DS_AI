# Retrieval-Augmented Generation (RAG): A Difficult Technical Challenge

> **Study context:** Capital One: governed financial-policy retrieval
>
> **Evidence status:** Profile-aligned practice case; the exact incident and results have not been verified.

## Behavioral question

What was the most difficult problem you faced when starting to work with Retrieval-Augmented Generation (RAG), why was it difficult, and what did you learn?

## 1. Problem

A question about a current financial policy retrieves an older policy with almost identical language. The model cites it correctly but gives outdated guidance.

## 2. Why it was difficult

The embedding model, search index and LLM may all appear healthy. A citation proves that a source was used, not that it was applicable at the requested date.

## 3. Technical root cause

Retrieval ranks by semantic relevance without adequately enforcing effective dates, document versions and access boundaries.

## 4. Step-by-step resolution

1. Normalize documents and retain source IDs, versions, effective-from and effective-to dates, and access metadata.
2. Filter by authorization and requested as-of date before ranking eligible documents.
3. Use hybrid retrieval and reranking on the eligible set.
4. Pass source metadata to the generator and require evidence-linked citations.
5. Abstain or route to a reviewer if applicable evidence is missing or contradictory.
6. Test questions containing nearly identical policies with different validity periods.

## 5. Metrics and verification

Track: Recall@k on eligible sources; outdated-source retrieval rate; citation correctness; answerability and abstention accuracy; unauthorized retrieval rate.

Record baseline and post-fix measurements from an actual test or verified project evidence. No numerical improvements are assumed.

## 6. Hands-on reproduction

Index two synthetic policy versions with different effective dates. Ask the same question for two different dates and check that only the applicable source is retrieved.

## 7. What I learned

Semantic similarity is not business validity. Retrieval must respect time, permissions and provenance.

## 8. Professional growth

I learned to treat RAG as a governed information system rather than simply a vector-search feature.

## 9. Handwritten summary

- **Problem:** A question about a current financial policy retrieves an older policy with almost identical language. The model cites it correctly but gives outdated guidance.
- **Why hard:** The embedding model, search index and LLM may all appear healthy. A citation proves that a source was used, not that it was applicable at the requested date.
- **Root cause:** Retrieval ranks by semantic relevance without adequately enforcing effective dates, document versions and access boundaries.
- **Key lesson:** Semantic similarity is not business validity. Retrieval must respect time, permissions and provenance.

## 10. Interview practice (30–60 seconds)

In a practice scenario, the challenge is that a question about a current financial policy retrieves an older policy with almost identical language. The model cites it correctly but gives outdated guidance. What makes it difficult is that the embedding model, search index and LLM may all appear healthy. A citation proves that a source was used, not that it was applicable at the requested date. The root cause is retrieval ranks by semantic relevance without adequately enforcing effective dates, document versions and access boundaries. My approach would be to normalize documents and retain source IDs, versions, effective-from and effective-to dates, and access metadata. Then I would test questions containing nearly identical policies with different validity periods. The main lesson is that semantic similarity is not business validity. Retrieval must respect time, permissions and provenance.

## 11. Follow-up questions

- How would you handle historical policy questions?
- Why filter before reranking?
- How would you handle overlapping effective dates?

## Personal evidence to add before an interview

- Actual incident, scope and impact:
- What I personally implemented versus team contributions:
- Verified measurements or observed result:
- What I would do differently today:

Use first-person past-tense claims only for work actually performed. Keep hypothetical incidents and unmeasured outcomes labeled as such.
