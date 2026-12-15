# Agentic AI Engineering: A Difficult Technical Challenge

> **Study context:** Electronic Arts: multi-agent game QA investigation
>
> **Evidence status:** Profile-aligned practice case; the exact failure and results have not been verified.

## Behavioral question

What was the most difficult problem you faced when starting to work with Agentic AI Engineering, why was it difficult, and what did you learn?

## 1. Problem

Agents investigating different game builds produce conflicting conclusions. A log agent returns evidence from build A, while a reproduction agent queries the newer build B. The final agent combines both as if they describe one incident.

## 2. Why it was difficult

Each tool call can succeed independently, and each answer may look reasonable. The defect is in the coordination of state, evidence and build identity, not necessarily in the model. Repeated investigation can also create loops.

## 3. Technical root cause

The shared investigation state does not enforce a fixed build ID and evidence provenance across agent handoffs.

## 4. Step-by-step resolution

1. Pin the investigation to a build ID and case ID before routing.
2. Define typed shared state containing the build ID, evidence IDs, agent status and retry counters.
3. Scope build API calls to the pinned build and validate tool responses against that ID.
4. Use JSON Schema for output shape and explicit semantic checks for evidence consistency.
5. Route conflicting or missing evidence to a bounded retry or human review; never auto-approve a release.
6. Add regression cases for build changes, contradictory evidence and failed tools.

## 5. Metrics and verification

Track: Cross-build evidence mismatch rate; duplicate tool-call rate; workflow completion rate; average steps; human escalation rate.

Record baseline and post-fix measurements from an actual test or verified project evidence. No numerical improvements are assumed.

## 6. Hands-on reproduction

Create two mock build APIs returning conflicting crash details. Run an orchestrator without build validation, then add the validation and confirm mismatches are rejected.

## 7. What I learned

Autonomy requires control. Structured outputs alone do not guarantee that evidence belongs to the same investigation.

## 8. Professional growth

I can apply state ownership, provenance, bounded execution and human oversight to any distributed or autonomous system.

## 9. Handwritten summary

- **Problem:** Agents investigating different game builds produce conflicting conclusions. A log agent returns evidence from build A, while a reproduction agent queries the newer build B. The final agent combines both as if they describe one incident.
- **Why hard:** Each tool call can succeed independently, and each answer may look reasonable. The defect is in the coordination of state, evidence and build identity, not necessarily in the model. Repeated investigation can also create loops.
- **Root cause:** The shared investigation state does not enforce a fixed build ID and evidence provenance across agent handoffs.
- **Key lesson:** Autonomy requires control. Structured outputs alone do not guarantee that evidence belongs to the same investigation.

## 10. Interview practice (30–60 seconds)

In a practice scenario, the challenge is that agents investigating different game builds produce conflicting conclusions. A log agent returns evidence from build A, while a reproduction agent queries the newer build B. The final agent combines both as if they describe one incident. What makes it difficult is that each tool call can succeed independently, and each answer may look reasonable. The defect is in the coordination of state, evidence and build identity, not necessarily in the model. Repeated investigation can also create loops. The root cause is the shared investigation state does not enforce a fixed build ID and evidence provenance across agent handoffs. My approach would be to pin the investigation to a build ID and case ID before routing. Then I would add regression cases for build changes, contradictory evidence and failed tools. The main lesson is that autonomy requires control. Structured outputs alone do not guarantee that evidence belongs to the same investigation.

## 11. Follow-up questions

- How do you stop an agent loop?
- Why is schema validation insufficient?
- How would you trace a wrong conclusion to a tool call?

## Personal evidence to add before an interview

- Actual incident, scope and impact:
- What I personally implemented versus team contributions:
- Verified measurements or observed result:
- What I would do differently today:

Use first-person past-tense claims only for work actually performed. Keep hypothetical incidents and unmeasured outcomes labeled as such.
