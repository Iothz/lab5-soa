# Lab 5 Modules & Application Events -- Project Report

## EIP diagram (before)

![Before diagram](diagrams/before.png)

## What I specified

All changes are focused on making the application design, data flow, and behavior identical to the target architecture defined in `docs/EIP.png` without cyclic dependencies.
By comparing the initial starter implementation (`diagrams/before.png`) against the target diagram, the following differences and issues were identified before modifying the code:
- **Negative numbers not received:** Counter events reached the listener, but negative numbers published by `publishNegative()` were silently ignored.
- **Inverted channel types:** `evenChannel` was configured as publish-subscribe instead of direct (point-to-point), while `oddChannel` was an undeclared direct channel instead of publish-subscribe.
- **Message competition in odd module:** `OddFlows` and `SomeService` competed for odd messages (only one received each message) instead of both receiving every message.
- **Unwanted filter and discard flow:** `OddFlows` contained a filter checking `isEven` (rejecting all odd numbers) and an empty `discardChannel` flow, neither of which exists in the target diagram.
- **Modularity violation:** The router in `routing` depended directly on `OddNumberData` from the `odd` module, introducing a circular dependency between modules.

## What I changed

Edited the following files:

- `src/main/kotlin/soa/numbers/NumberSources.kt`
  - Added `@Transactional` to `publishNegative()` so events are handled after transaction commit.
- `src/main/kotlin/soa/routing/RoutingFlows.kt`
  - Configured `evenChannel` as `MessageChannels.direct()`.
  - Declared `oddChannel` as `MessageChannels.publishSubscribe()`.
  - Replaced the `OddNumberData` exception check in the router with `Parity.isEven(m.data)`.
- `src/main/kotlin/soa/odd/OddFlows.kt`
  - Removed the filter block that was incorrectly dropping odd numbers.
  - Removed the `discarded()` flow and `discardChannel`.
  - Removed unused imports to satisfy modularity and linter rules.
- `src/test/kotlin/soa/IntegrationFlowTests.kt` & `src/test/kotlin/soa/ModularityTests.kt`
  - Removed `@Disabled` annotations to enable testing.

## Technical decisions

The technical decisions made to match the target EIP patterns and Spring Modulith rules were:
- **Transaction boundary on event publication:**
  - Spring Modulith's `@ApplicationModuleListener` only processes events in the `AFTER_COMMIT` phase. Adding `@Transactional` to `publishNegative()` ensures the events are dispatched within a transaction and properly handled by the listener.
- **Explicit channel configuration:**
  - `evenChannel` was set to `MessageChannels.direct()` (point-to-point) because it has a single consumer (`evenFlow`).
  - `oddChannel` was declared as `MessageChannels.publishSubscribe()` so that every message is broadcast to both `oddFlow` and `SomeService` instead of having them compete over an implicit `DirectChannel`.
- **Decoupling routing logic:**
  - The router originally relied on `OddNumberData` from the `odd` module, causing cyclic dependencies. Using `Parity.isEven(m.data)` keeps the routing module self-contained and complies with Spring Modulith's architectural constraints.
  - *Rejected approach:* Initially keeping `runCatching { Parity.isEven(m.data) }.isFailure` was rejected because `Parity.isEven` returns a boolean without throwing exceptions; `isFailure` evaluated to `false` for every number, misrouting all traffic to `evenChannel`. A straightforward `if (Parity.isEven(m.data))` was used instead.
- **Removing filter and discard channel in `odd`:**
  - Filtering was unnecessary since routing by parity is already performed upstream. Removing the filter and the unused `discardChannel` avoids dropping valid messages and matches the target flow.

## How I verified

Once the changes were implemented to match the target diagram, the verification was carried out following these steps:
1. **Automated tests (`./gradlew test`):**
   - Removed `@Disabled` from `ModularityTests.kt` and `IntegrationFlowTests.kt`.
   - The first failure occurred in `ModularityTests` because `RoutingFlows` was importing and using `OddNumberData` from the `odd` module, causing a cyclic dependency violation.
   - After replacing it with `Parity.isEven`, tests failed again because `runCatching { ... }.isFailure` was kept, always returning `false` and sending all numbers to `evenChannel`. Switching to a standard `if (Parity.isEven(m.data))` fixed the routing and made all integration tests pass.
2. **Code quality checks (`./gradlew check`):**
   - Ran `./gradlew ktlintFormat` to clean up unused imports (such as the unused `Parity` in `OddFlows.kt`), followed by `./gradlew check` to verify that both tests and linter passed without errors.
3. **Manual verification (`./gradlew bootRun`):**
   - Inspected the console output to confirm the target behavior:
     - Negative numbers and counter numbers both produce `Event received` logs and pass through the gateway.
     - Even numbers only reach `Even Handler`.
     - Odd numbers reach both `Odd Handler` and `SomeService`.
     - No messages are rejected or discarded.
    
## AI disclosure

- **Tools / skills:** Gemini AI through chat.
- **Purpose:** Exploring the code, identifying architectural differences, explaining Spring Integration and Modulith behaviors, and structuring the report.
- **Representative prompts:**
  - "I will tell you the differences I found between starter and target, tell me if they are correct."
  - "Why does `if (Parity.isEven(m.data))` work, but with `runCatching { Parity.isEven(m.data) }.isFailure` no tests pass?"
  - "What does the filter in OddFlows do exactly?"
- **Affected files/sections:** All edited files were affected by AI to some extent, but the final implementation was
  reviewed by the author, and all suggestions were either accepted, modified, or rejected.
- **Validation steps:** All suggestions were reviewed by the author and either accepted, modified, or rejected. The
  final implementation was tested and manually verified to ensure correctness.
- **Citations:** No external sources were used for this lab.
- **Human-reviewed:** All code and the report were reviewed by the author to ensure correctness and clarity. If any
  code was unclear or not understandable, I would have asked for clarification or rejected the suggestion.
