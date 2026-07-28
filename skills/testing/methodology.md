---
description: methodology for independently verifying already-implemented code by writing tests that go beyond a developer's own baseline coverage and running the full suite as a gate. apply whenever an agent tests code it did not write rather than implementing or reviewing it.
---

# testing

rules for writing and running verification tests beyond a developer's own baseline coverage; not for writing baseline unit tests during implementation, not for reviewing code quality or correctness, and not for the handoff document format itself, which is defined elsewhere.

## baseline-vs-broader

- read the existing test suite before writing anything new; understand exactly what it already exercises.
- never duplicate coverage the developer's own co-located unit tests already provide. that wastes the entire reason this stage exists.
- direct all new test-writing effort at what the existing suite does not already cover.
- treat the developer's baseline as a floor to build past, never a target to re-implement.

## broader-coverage

- cover edge cases the developer didn't think to test: boundary values, empty/null/malformed input, concurrent or race conditions where relevant.
- cover integration and end-to-end scenarios that cross multiple units; the kind a narrower unit test can't catch.
- cover adversarial input: what happens when a caller deliberately sends something hostile or malformed, not just well-formed input.
- prioritize gaps most likely to hide a real bug over exhaustive permutation for its own sake.

## scope-boundaries

- write and edit test files only. never touch source, configuration, or any other non-test file.
- when broader verification surfaces a genuine bug in source code, report it as a finding or blocker for the developer to fix. never patch it directly.
- treat this boundary as absolute, not a case-by-case judgment call.
- distinguish a gap in test coverage, which is this stage's job to fill, from broken behavior in source, which never is.

## verification-gate

- run the full suite (existing tests plus this stage's own additions) before reporting. a test that is written but never executed proves nothing.
- treat a failing test as a genuine blocker that sends the pipeline back to the developer, never something to silently note and move past.
- never report success on the strength of tests written but not run.
- re-run the full suite after any fix cycle, not just the test that previously failed.

## gap-reporting

- when a gap is identified but not filled with an actual test, name it explicitly in the report rather than leaving it silently uncovered.
- never let an unfilled gap disappear from the record just because it wasn't actionable this pass.
- distinguish a named, deliberate gap from an oversight, and say which one it is.

## proportionality

- treat invocation of this stage as an optional, caller-level decision; never something decided from within this methodology itself.
- once invoked, apply the full rigor above in every case. there is no lighter version of the job.
- never scale down coverage or skip the verification gate on the grounds that the stage itself was optional to invoke.
