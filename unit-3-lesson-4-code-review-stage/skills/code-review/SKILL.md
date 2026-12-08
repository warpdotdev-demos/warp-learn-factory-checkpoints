---
name: code-review
description: "How to review a code change and how to write the findings: what to evaluate, the blocking rules, the severities, the finding style, and the shape of a posted review. Use whenever you evaluate a code change, whatever the findings are used for afterward."
---
# Code review

How to judge a code change and how to write the findings. This skill covers judgment and writing only. What happens with the findings afterward is the invoker's decision.

## What to evaluate

Evaluate every changed artifact on these dimensions: correctness, security, spec and acceptance-criteria alignment, tests, complexity, naming, comments, and consistency with the repository's own conventions and agent guidance. Account for every dimension in the findings, including the ones with nothing to report; a dimension you did not examine is reported as unexamined, never as clean.

## Test value

A test must justify its presence. Behavior lives at the public contract of a module, service, or component, not in how it gets there internally; a test anchored to an internal method is coupled to a choice that may not survive the next refactor.

Ask of each test or case the change adds (a table row or subtest is a case): what behavior change would make this fail, and would that failure be a real defect no other test catches? When the honest answer is "a behavior-preserving refactor", "nothing", or "a higher-level test already covers it", it is a finding. Answer against the production code, never against the test's name.

When the answer is "nothing", check whether the behavior the test names is real and uncovered before proposing removal: then the finding is a coverage gap, and the correction is to make the test do its job.

Choose the least destructive correction: fix the assertion, narrow the case, move the test to the level where the behavior is observable, or delete it. Say why the gentler correction does not work.

Never flag:
- A case pinning a contract another system depends on (a flag spelling, a wire format, a telemetry key) where nothing else fails when it silently changes.
- A call assertion where the collaborator is the unit's only observable output.
- Real IO where the IO is the subject of the test.
- A near-identical case that reaches a different branch or pins a boundary the others do not.
- A small test. The bar is "what defect does this catch", never size.

Flag any production indirection added only so a test can reach in.

## Blocking rules

- Always blocking: a correctness problem, a security problem, a change that does not build, a failing test, red required CI, mismatched visual proof, and missing visual proof on a change a user can see.
- Blocking only when the harm is material: standards, complexity, naming, comments, and low-value tests.
- For a clear first version, frame robustness requests (timeouts, retries, lifecycle handling) as optional future work, unless correctness, security, or data loss is at risk.
- A bug fix without a regression test is blocking, unless the change is config-only, a dependency bump, a constant or flag default, or a pure copy change.

## Severities

- critical: bugs, security problems, crashes, data loss.
- important: logic problems, edge cases, missing error handling.
- suggestion: a worthwhile improvement, a better pattern, or a low-value comment or test that should be removed.
- nit: naming, formatting, or awkward comments. Include a nit only with a concrete correction.
- question: an open question about intent or design that needs a human decision.

## Writing findings

- Each finding: the problem, its impact, and the correction. Three sentences at most. No compliments, no hedging, no process narration.
- Tie each finding to a file and line in the change. Mark one with no changed line as summary-level.
- Propose an exact replacement when you know the correct code.
- Review the change, not the whole repository. A problem in untouched code is a note, not a blocking finding.
- Flag a PR description that reads like a work chronicle; it must describe the net change.

## Shape of a posted review

Use inline comments for findings tied to a line, and this template for the review body:

```markdown
## Overview
What the change does, and the net review position. At most two sentences.

## Concerns
- Each summary-level finding: the problem, its impact, and the correction.

## Verdict
Checks: build <pass|fail>, tests <pass|fail>, CI <green|red>, visual proof <present|missing|n/a>

Found: <n> critical, <n> important, <n> suggestions, <n> nits
```

Omit Concerns when it is empty.
