# Mobile Development (iOS): Two Difficult Production Challenges

**Project context:** Toyota, Walmart, Shake Shack: SwiftUI/UIKit application patterns

**Behavioral question:** What were the most difficult problems I dealt with when working with Mobile Development (iOS), why were they difficult, and what did I learn?

> **Evidence status:** These are research-backed production-style practice cases written in my voice. They are not verified incidents at the named employers. The research confirms the technical mechanisms, not my personal involvement. All sample numbers are synthetic or theoretical; replace them with measured evidence before making past-tense interview claims. Proposed fixes are not claims of implementation.

**My guiding principle:** Design for unpredictable behavior, not just the happy path.

---

## Production issue 1: An older API response overwrites the currently selected vehicle

### 1. What I would notice (problem and impact)

A user switches from vehicle A to B, but after a slow response the dashboard shows A's status under B's selection. I would notice that normal sequential testing passes and the defect only appears with rapid navigation or poor network conditions.

### 2. Why I would consider this difficult

There is no crash and both API results are valid. Main-thread execution does not guarantee logical ordering across asynchronous calls.

### 3. Technical root cause to validate

The view model applies results without checking the request generation or selected entity after an await. Cancellation may be cooperative and a response can still arrive after the UI changes.

### 4. Metrics I would investigate

Stale update rate = wrong-entity state commits / completed requests; mismatch incidents per session; canceled tasks; p95 time to current vehicle display. Example: 7/200 forced out-of-order completions commit stale state = 3.5% in the test harness.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would prevent stale status from being displayed and identify the affected screen flows.
2. I would log privacy-safe request generation, selected vehicle ID, start/finish order and state commits.
3. I would use a stub network client to return A after B and reproduce it deterministically.
4. I would cancel the previous request on selection changes, keep view-model state isolated, and validate generation and vehicle ID before committing.
5. I would separate loading/error state by selection and cover disappearance/background behavior as appropriate.
6. I would add XCTest cases for late successes and errors, then monitor mismatch reports and screen latency.

### 6. Research and findings

**Research-backed mechanism:** [Swift concurrency documentation](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html) explains cooperative cancellation and actor isolation. My finding: MainActor serializes access but does not guarantee that a resumed task still represents the current user intent.

### 7. Hands-on reproduction and verification

Create a mock Swift network service returning A after 300 ms and B after 20 ms; select A then B. Assert B remains displayed after A completes, including when cancellation is ignored.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned that UI state needs an explicit owner and a validity check across asynchronous boundaries. The same idea applies to agent state.

### 9. Handwritten summary

- **Problem:** An older API response overwrites the currently selected vehicle.
- **Root cause:** The view model applies results without checking the request generation or selected entity after an await. Cancellation may be cooperative and a response can still arrive after the UI changes.
- **Metric:** Stale update rate = wrong-entity state commits / completed requests
- **Lesson:** I learned that UI state needs an explicit owner and a validity check across asynchronous boundaries. The same idea applies to agent state.

### 10. My 30–60 second interview practice answer

> A difficult iOS issue would be a dashboard showing the wrong vehicle after a user switches selections quickly. Both API responses are valid, but an older request finishes after the newer one. I would trace the request IDs and reproduce it with a stubbed network service. Then I would cancel obsolete work and check the selected vehicle and request generation before updating the view model. I would measure stale state commits and add regression tests. The lesson is that thread safety and correct state ordering are two different things.

### 11. Questions I should be ready to answer

- Why is MainActor not enough?
- What happens if a request ignores cancellation?
- How would I test this with XCTest?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## Production issue 2: A SwiftUI kiosk freezes even though the work is inside a Task

### 1. What I would notice (problem and impact)

A kiosk menu loads, but tapping an item intermittently freezes the interface during a large catalog refresh. I would notice poor input responsiveness despite successful API calls and no crash.

### 2. Why I would consider this difficult

The work appears asynchronous because it is inside Task. The actual decoding or image preparation can still run on the main actor and block the UI run loop.

### 3. Technical root cause to validate

A task inherits main-actor isolation from its context. Synchronous CPU work remains on that actor before an await or between suspension points.

### 4. Metrics I would investigate

Main-thread hang duration; hangs per session; p95 tap-to-render; CPU stack samples; peak memory. Example: a 600 ms main-thread decode is a synthetic hang reproduction; Apple's tools commonly flag extended unresponsiveness around 250 ms, not a universal product SLO.

> **Measurement note:** Any numbers above are illustrative, not measured company outcomes. Capture the baseline and post-fix result using the same workload, time window and denominator.

### 5. How I would navigate it step by step

1. I would reproduce the freeze on a representative low-end supported device and catalog size.
2. I would capture Instruments Hangs and Time Profiler traces around menu refresh and taps.
3. I would distinguish a busy main thread from a blocked thread and identify the synchronous decoding stack.
4. I would isolate heavy decoding/image preparation away from the UI actor using an appropriate worker boundary, passing Sendable values and returning only UI state on MainActor.
5. I would batch updates, bound concurrent image preparation and preserve cancellation.
6. I would compare traces, memory and responsiveness on the same workload and add performance regression tests.

### 6. Research and findings

**Research-backed mechanism:** [Apple: Improving app responsiveness](https://developer.apple.com/documentation/xcode/improving-app-responsiveness) describes inherited main-actor context and avoiding long-running UI-thread work. [Instruments hang analysis](https://developer.apple.com/tutorials/instruments/getting-started-with-hang-analysis) distinguishes busy and blocked main threads. My finding: async syntax does not guarantee background execution.

### 7. Hands-on reproduction and verification

In a small SwiftUI demo, perform expensive synchronous parsing from a main-actor Task and record a trace. Move it to a suitable non-UI execution boundary and compare responsiveness under the same input.

**Acceptance criteria:** The failure is reproducible before the fix and the stated invariant holds after the fix. Compare the metrics above with the same workload; confirm no new errors or unacceptable regressions.

### 8. What I would learn and how it improves me professionally

I learned to measure the actual execution context and protect the UI thread, not assume a concurrency keyword solves performance.

### 9. Handwritten summary

- **Problem:** A SwiftUI kiosk freezes even though the work is inside a Task.
- **Root cause:** A task inherits main-actor isolation from its context. Synchronous CPU work remains on that actor before an await or between suspension points.
- **Metric:** Main-thread hang duration
- **Lesson:** I learned to measure the actual execution context and protect the UI thread, not assume a concurrency keyword solves performance.

### 10. My 30–60 second interview practice answer

> I would investigate a kiosk freezing during a catalog refresh even though the code uses Task. I would use Instruments to check the main thread and find whether parsing or image preparation is running there. A task can inherit MainActor isolation, so asynchronous-looking code can still block user interaction. I would move heavy work to an appropriate worker and return only the finished state to the UI. Then I would compare hang duration, tap latency and memory. That taught me to verify where work executes rather than assume.

### 11. Questions I should be ready to answer

- What is actor inheritance?
- How do I distinguish a blocked thread from a busy one?
- Why not detach every task?

### Personal evidence to add

- Actual incident and business impact:
- What I personally implemented versus what my team owned:
- Baseline / post-fix metrics and observation window:
- Verified outcome and trade-offs:
- What I would do differently:

---

## My overall takeaway

Design for unpredictable behavior, not just the happy path. I want to understand the failure mechanism, reproduce it, verify the fix with evidence, and carry the lesson into my next project.
