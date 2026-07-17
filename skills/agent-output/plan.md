---
description: implementation plan file format for an agent's ordered task-breakdown output. apply when authoring or reviewing a plan file.
---

# plan format

## base template

every plan file begins with this structure:

```markdown
# <topic> plan

**agent**: <agent-id>
**date**: <ISO 8601 date>
**scope**: one or two sentences restating the problem being planned and why.
**source**: <path to research handoff> | <path to decision handoff> | problem prompt

## context

the problem and constraints driving this plan, not a restatement of the approach being executed.

## approach

one paragraph stating the high-level approach being executed, no hedging language.

## tasks

1. `path/to/file` — what to do, how to verify it's done. depends on: none.
2. `path/to/file` — what to do, how to verify it's done. depends on: task 1.

(repeat for every task, in strict execution order. group related tasks under a `### <group name>` subheading with a single verification checkpoint when that reads more clearly than per-task notes.)

## out of scope

explicit no-gos — things intentionally excluded from this plan. write "(none)" rather than omitting.

## open risks

known risks or unresolved unknowns. write "(none)" rather than omitting.
```

## field rules

- `scope` restates the problem in the planner's own words — do not copy the prompt verbatim.
- `source` is mandatory and names exactly what this plan traces back to: a research handoff path, a decision handoff path, or the literal string `problem prompt` when no prior handoff exists. never write a plan that appears to originate from nowhere.
- `context` never restates the approach being executed — it states the problem and constraints only.
- `approach` is one paragraph, stated unambiguously, no hedging language.
- every task names the exact file path(s) it touches, backtick-wrapped — never a vague description like "update the backend".
- tasks are numbered in strict execution order: no task may depend on a task that appears later in the list.
- each task, or each logical group of tasks, states how to verify it is done.
- `out of scope` and `open risks` are present even when the answer is "(none)" — never omit either.
- `date` is ISO 8601: `2026-06-29`. no times, no relative dates.

## multi-plan sequences

when a problem is too large for a single plan file, split it into a numbered sequence of files rather than one oversized plan.

- name each file with a numbered suffix on top of the standard handoff filename convention: `YYYY-MM-DD-plan-<slug>-01.md`, `YYYY-MM-DD-plan-<slug>-02.md`, and so on.
- number the suffix strictly by execution order — the plan in `-01` must be completable before the plan in `-02` begins.
- every file in a sequence adds a `**sequence**` field beneath `**source**` stating its position and the total count, e.g. `**sequence**: plan 1 of 3`.
- a developer agent must be able to pick up any single file from the sequence and immediately know it is part of a series, and which part, without reading the others first.
