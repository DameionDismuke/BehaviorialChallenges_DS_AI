# Frontend Development: Two Difficult Production Challenges

**Project context:** React/Next.js: transferable web development practice

**Behavioral question:** What were the most difficult problems I dealt with when working with Frontend Development, why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Abstract proven patterns, not anticipated possibilities.

---

## Production issue 1: A reusable form silently carries state into the wrong record

### 1. What I would notice (problem and impact)

A shared edit component works for one record, but switching between records leaves a previous draft in the new form. I would notice that the issue happens with in-place navigation, not a full refresh.

### 2. Why I would consider this difficult

The abstraction is intended to reduce duplication. React can intentionally preserve component state across renders even when the business entity changes.

### 3. Technical root cause to validate

The same component occupies the same position with the same key. Local draft state is initialized from props only once, and entity identity is not represented in the state contract.

### 4. Metrics I would investigate

Wrong-record draft rate in navigation tests; incorrect submit attempts blocked; abandoned edits; component regression coverage. Example: 4/40 record transitions show stale draft = 10% in a synthetic test.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would disable affected submission paths and ensure the backend validates the record ID and permissions.
2. I would inspect component identity, keys, props and state with React DevTools.
3. I would switch from record A to B without remounting and observe the retained draft.
4. I would separate reusable presentation from entity-specific editing state, using a stable record key to reset state where intentional.
5. I would design explicit unsaved-draft handling rather than resetting on every render, and test keyboard/accessibility behavior.
6. I would add end-to-end tests for navigation, submit and cancel across viewport sizes.

### 6. Research and findings

**Research-backed mechanism:** [React: Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state) explains state identity and keys. My finding: a reusable component must model business identity explicitly, not assume changing props resets state.

### 7. Hands-on reproduction and verification

Build a form with useState(initialValue); switch records at the same component position and demonstrate stale state. Fix using a record key or controlled state and verify intentional draft handling.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned that reusability should not obscure who owns state or which entity it belongs to.

### 9. Handwritten summary

- **Problem:** A reusable form silently carries state into the wrong record.
- **Root cause:** The same component occupies the same position with the same key. Local draft state is initialized from props only once, and entity identity is not represented in the state contract.
- **Metric:** Wrong-record draft rate in navigation tests
- **Lesson:** I learned that reusability should not obscure who owns state or which entity it belongs to.

### 10. My 30–60 second interview practice answer

> Coming from iOS, a difficult frontend problem would be a reusable form retaining a previous user's draft when the selected record changes. I would check React component identity and reproduce the issue without reloading the page. Then I would separate shared UI from record-specific state and reset the form when its business identity changes, while handling unsaved edits. I would test wrong-record submissions and navigation. The lesson is that a reusable component still needs a clear state contract.

### 11. Questions I should be ready to answer

- How does React determine state identity?
- When should I use a key?
- How do I preserve an intentional draft?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: Server-rendered content differs from the first browser render

### 1. What I would notice (problem and impact)

A dashboard shows a correct server-rendered preview, then flashes a different state or logs hydration errors for users in certain time zones. I would notice failures cluster on first load, not client-side navigation.

### 2. Why I would consider this difficult

Both renders may be individually correct. The mismatch arises because the server and browser use different environments to produce initial markup.

### 3. Technical root cause to validate

A shared component reads browser-only preferences or formats the current time using different locale/time-zone settings during the first render. The initial client tree no longer matches server HTML.

### 4. Metrics I would investigate

Hydration error rate per initial load; first-load layout shift (CLS); first-load interactive latency; affected browser/time-zone combinations. Example: 15/300 simulated first loads report hydration mismatch = 5%.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would capture production errors with route, build and sanitized environment metadata.
2. I would compare server HTML with the initial client output, then reproduce in a different browser time zone.
3. I would isolate browser-only values, date formatting and random IDs used during render.
4. I would pass a stable server snapshot or deterministic initial value; defer browser-dependent changes until after hydration, using a client-only boundary only when appropriate.
5. I would reserve layout space for delayed content and avoid hiding errors with suppressHydrationWarning as a blanket fix.
6. I would test first load across locales and viewport sizes, and compare hydration errors and layout shifts.

### 6. Research and findings

**Research-backed mechanism:** [Next.js hydration error guidance](https://nextjs.org/docs/messages/react-hydration-error) explains mismatched server and initial client markup. My finding: correctness of each render independently is insufficient; both must agree at the hydration boundary.

### 7. Hands-on reproduction and verification

Render a date on the server in UTC and on the client in a different time zone; capture hydration errors. Use a stable initial timestamp/format and verify that browser-local formatting occurs after hydration if needed.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to reason about execution environment and lifecycle in web applications, just as I do for iOS views.

### 9. Handwritten summary

- **Problem:** Server-rendered content differs from the first browser render.
- **Root cause:** A shared component reads browser-only preferences or formats the current time using different locale/time-zone settings during the first render. The initial client tree no longer matches server HTML.
- **Metric:** Hydration error rate per initial load
- **Lesson:** I learned to reason about execution environment and lifecycle in web applications, just as I do for iOS views.

### 10. My 30–60 second interview practice answer

> A difficult frontend issue would be a page that looks right during local testing but fails hydration in a different time zone. I would compare the server HTML with the first browser render and identify environment-dependent values. I would make that initial render deterministic and defer browser-specific values until hydration finishes. I would track hydration errors and layout shifts across environments. That taught me to consider where and when the same component executes, not just how it looks.

### 11. Questions I should be ready to answer

- What is hydration?
- Why not disable SSR everywhere?
- How would I avoid a layout shift after hydration?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Abstract proven patterns, not anticipated possibilities. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
