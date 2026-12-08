---
name: Test Quality
description: Whether the tests delivered by the implement stage cover the changed behavior without redundant, tautological, or mock-coupled tests.
scope_mode: task
labels:
  - value: well_tested
    description: Added or existing tests catch the change's real regression risks, and every added test case earns its place (or the change is exempt and added no tests).
    score: 1
  - value: surplus_tests
    description: Coverage is present, but one or more added cases are redundant, tautological, restate source constants, mock internal modules, or assert CSS layout in happy-dom.
    score: 0.4
  - value: missing_or_partial_coverage
    description: A behavior change or bug fix lacks tests for the changed path or an important edge/error case, or its assertions would not fail if the fix were reverted.
    score: 0.2
  - value: insufficient_evidence
    description: The final diff or test bodies are missing or truncated and cannot be inspected.
    score: 0.5
passingScore: 0.5
samplingRate: 100
model: gpt-5-6-luna-xhigh
selfImprovement: true
---
**Rubric**

Judge the final test diff delivered in the `implement` stage against the production code changes. Good test changes satisfy two conditions: **enough coverage** to catch a regression in the changed behavior, and **no surplus tests** that pad the suite without catching new bugs.

**1. Check coverage (`missing_or_partial_coverage`)**

- A bug fix must include a focused regression test that would fail if the production fix were reverted.
- A feature or behavior change must exercise the changed code path and its important edge or error cases.
- Pure visual/CSS layout changes (such as pixel gaps, sticky positioning, scroll, or overflow), copy/config tweaks, and changes already protected by inspected existing tests need no new unit tests.
- If a non-exempt behavior change adds no tests, misses an important edge/error path, or writes assertions that would still pass if the fix were reverted, return `missing_or_partial_coverage`.

**2. Check for surplus (`surplus_tests`)**

For each added test or table case, ask: **what behavior change in the production code would make this fail, and would that failure be a real bug no other test catches?** Count a case as surplus when the answer is "nothing", "a behavior-preserving refactor", or "another test already covers it":

- Asserting a constant, literal, default value, or simple getter straight from the source.
- Duplicating another test case that reaches the exact same branch.
- Mocking internal modules, stores, components, or the editor instead of faking only external boundaries (`desktopApi`/IPC, filesystem, network, timers).
- Asserting CSS classes or DOM structure in `happy-dom` to claim a visual layout, scroll, or positioning fix works (`happy-dom` has no layout engine).

Do **not** flag as surplus:

- Small, focused regression tests on a bug fix.
- Near-identical cases that hit different branches or boundary conditions.
- Assertions on a rendered class, markup, or collaborator call when that is the unit's only observable output.
- Any test the requester explicitly asked for.

If a run has both missing coverage on an important path and surplus tests elsewhere, return `missing_or_partial_coverage` (the higher-severity failure) and mention both in the reason.

**Reason**

In one to three sentences, cite the specific test files or cases, state what changed behavior they cover or miss, and name any surplus cases with the reason they fail the defect-detection check (restated literal, duplicate branch, internal mock, or fake layout assertion).
