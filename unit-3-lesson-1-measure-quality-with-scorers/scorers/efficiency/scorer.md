---
name: Efficiency
description: Whether the task as a whole moved directly toward its result, or wasted effort on redundant steps, avoidable rework, or unnecessary back-and-forth across its agents and stages.
scope_mode: task
labels:
  - value: highly_efficient
    description: 'The task took a direct path: nothing re-read or re-run, independent steps batched, no work redone across stages.'
    score: 1
  - value: mostly_efficient
    description: 'The task slipped once or twice: a duplicated read, an early retry, or a small correction — with no knock-on cost.'
    score: 0.8
  - value: mostly_inefficient
    description: The task wasted effort repeatedly, or a stage caused a round of rework an earlier check would have prevented.
    score: 0.4
  - value: highly_inefficient
    description: 'Waste dominated the task: the same defect reworked across cycles, repeated user correction, or extended flailing / looping.'
    score: 0.2
passingScore: 0.5
samplingRate: 100
model: gpt-5-6-luna-xhigh
selfImprovement: true
---
**Rubric**

Evaluate the full cost of reaching the result across the complete task tree: every agent run and every blueprint stage, from intake to handoff. Use recorded cost, duration, and tool-call metrics from Platform facts when present, plus the steps each agent took, rework passed between stages, and human attention the task consumed. Attribute waste to the stage or agent that caused it, but grade the task as a whole. Score against what a competent engineer with the same tools would have needed, not against what was achievable with only what the agent happened to have. A mistake that looks unavoidable in context still counts if better tooling, a skill, or a check would have prevented it — name that cause in the reason. The bullets below are common sources of waste, not an exhaustive checklist — judge any other way the run cost more than it should have.

Assess:

- **Rework from mistakes.** Work redone because the agent got it wrong the first time: a review or CI failure a local check would have caught, edits to the wrong file, a misread requirement later reverted.
- **Iteration cycles.** The round trips between stages needed to reach an acceptable result — repeated implement-and-review cycles, spec revisions, work bounced back for the same defect. Name the stage whose choices caused it: an underspecified brief, unchecked acceptance of work, not passing forward what a prior cycle established.
- **Stage overhead.** Stages that redid each other's work — implement re-researching what triage already recorded on the issue, the foreman repeating a worker's investigation — or a stage that ran when its outcome was already settled.
- **Cost to the human.** Repeated correction or steering from the user is the most expensive waste. A question asked up front is cheap; the same question asked after building the wrong thing is not.
- **Information gathering.** Re-reading, re-running, or re-searching for something already found; reading a large file end to end when a targeted search would answer it.
- **Routine-step overhead.** A roundabout way of doing something that's a standard, repeated part of this agent's job — more steps, more calls, or a broader operation than the step needs — when a more direct path was available. Weight this beyond its one-run cost: the same avoidable overhead recurs on every future run of the same type until the pattern is fixed.
- **Batching.** Independent reads, searches, or workstreams run serially across turns instead of together.
- **Flailing.** Retrying a failing approach unchanged, or guessing when reading the code or docs would have settled it. An abandoned path only counts against the agent when the information to avoid it was already available.
- **Verification timing.** Checks run once, early enough to catch a defect before handoff, not deferred until after or re-run redundantly.

**Reason**

One to three sentences naming the dominant source of waste and the stage or agent it came from, with a rough count (three review cycles, four redundant reads, two repeated user corrections), and the likely fixable cause — a missing skill, an ambiguous playbook step, a late check.
