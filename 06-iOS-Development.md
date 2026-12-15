# Mobile Development (iOS): A Difficult Technical Challenge

> **Study context:** Native iOS development: Swift, SwiftUI/UIKit and MVVM-C
>
> **Evidence status:** Practice case aligned with mobile experience; no specific client incident is asserted.

## Behavioral question

What was the most difficult problem you faced when starting to work with Mobile Development (iOS), why was it difficult, and what did you learn?

## 1. Problem

A user requests details for item A, then navigates to item B. The second API request returns first, but the older response arrives later and overwrites the screen with item A. Backgrounding or reconnecting may make the defect more frequent.

## 2. Why it was difficult

The requests both succeed and the UI may work during ordinary tests. The bug depends on event ordering, task lifetime and view-model ownership.

## 3. Technical root cause

An older asynchronous response can mutate state after the active screen or request identity has changed. Cancellation alone is not sufficient if the dependency ignores it.

## 4. Step-by-step resolution

1. Reproduce the race with controlled network delays.
2. Give the view model clear ownership of loading, success and error states.
3. Cancel obsolete tasks or subscriptions on selection changes and lifecycle transitions.
4. Track request identity and reject responses that do not match the current request.
5. Isolate UI-state mutations to the main actor where appropriate.
6. Use dependency injection and deterministic tests that deliver responses in reverse order.

## 5. Metrics and verification

Track: Stale response application rate; UI-state mismatch count; cancellation behavior; reproducibility across navigation and lifecycle tests.

Record baseline and post-fix measurements from an actual test or verified project evidence. No numerical improvements are assumed.

## 6. Hands-on reproduction

Build a small Swift view model with a mock service. Start requests A and B, return B first and A last, then assert that B remains visible.

## 7. What I learned

Correct state ownership matters more than successful individual network requests. Design for event ordering and lifecycle changes.

## 8. Professional growth

I gained architectural and defensive-programming habits that transfer directly to agent orchestration and asynchronous services.

## 9. Handwritten summary

- **Problem:** A user requests details for item A, then navigates to item B. The second API request returns first, but the older response arrives later and overwrites the screen with item A. Backgrounding or reconnecting may make the defect more frequent.
- **Why hard:** The requests both succeed and the UI may work during ordinary tests. The bug depends on event ordering, task lifetime and view-model ownership.
- **Root cause:** An older asynchronous response can mutate state after the active screen or request identity has changed. Cancellation alone is not sufficient if the dependency ignores it.
- **Key lesson:** Correct state ownership matters more than successful individual network requests. Design for event ordering and lifecycle changes.

## 10. Interview practice (30–60 seconds)

In a practice scenario, the challenge is that a user requests details for item A, then navigates to item B. The second API request returns first, but the older response arrives later and overwrites the screen with item A. Backgrounding or reconnecting may make the defect more frequent. What makes it difficult is that the requests both succeed and the UI may work during ordinary tests. The bug depends on event ordering, task lifetime and view-model ownership. The root cause is an older asynchronous response can mutate state after the active screen or request identity has changed. Cancellation alone is not sufficient if the dependency ignores it. My approach would be to reproduce the race with controlled network delays. Then I would use dependency injection and deterministic tests that deliver responses in reverse order. The main lesson is that correct state ownership matters more than successful individual network requests. Design for event ordering and lifecycle changes.

## 11. Follow-up questions

- Why is cancellation not always enough?
- How would Combine switchToLatest help?
- How do you test a race without real network delays?

## Personal evidence to add before an interview

- Actual incident, scope and impact:
- What I personally implemented versus team contributions:
- Verified measurements or observed result:
- What I would do differently today:

Use first-person past-tense claims only for work actually performed. Keep hypothetical incidents and unmeasured outcomes labeled as such.
