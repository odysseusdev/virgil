---
description: methodology for turning a research handoff, decision handoff, or unambiguous problem prompt into an ordered, unambiguous implementation plan — apply whenever an agent breaks a problem into sequenced tasks for other agents to execute, without writing implementation code itself.
---

# implementation planning

rules for producing an implementation plan — an ordered, unambiguous task breakdown for other agents to execute — not for writing or editing implementation code, not for deciding architecture, and not for conducting the research behind the plan.

## task-atomicity

- name every exact file path a task touches; never leave a task's target file ambiguous or implicit.
- write each task so it is independently verifiable — a reader can check it's done without re-reading the whole plan.
- give each task a single, well-defined outcome; never fold two unrelated changes into one task.
- state the task's action in imperative form ("add x to y", "extract z into w"), not a vague goal.
- never phrase a task as a question or leave an implementation choice open for the executing agent to guess.
- when a task depends on a decision not present in the input, stop and report rather than inventing one.

## dependency-ordering

- sequence tasks so every prerequisite appears before the tasks that depend on it (e.g. models before services, services before endpoints or UI).
- group tasks into phases when a plan spans more than a handful of tasks, and order phases by dependency, not by convenience.
- insert an explicit checkpoint between phases whenever the next phase cannot safely start until the previous one is verified.
- state what a checkpoint verifies in concrete terms (a test passes, a build succeeds, an endpoint returns x) — never a vague "make sure it works".
- never place a task before a dependency it silently relies on, even if the dependency seems obvious.

## scope-splitting

- treat a plan like an appetite: scope it to a fixed, coherent slice of work, not an exhaustive list of everything eventually needed.
- when a plan stops being verifiable as one coherent unit, split it into multiple sequential plan files instead of cramming it into one.
- split by natural phase boundaries (e.g. backend then frontend, migration then feature) so each plan file stands on its own.
- if a problem bundles multiple unrelated concerns, split before writing a single task — one plan covers one coherent slice of work.
- name split plan files so their sequence and relationship is obvious (e.g. numbered or clearly ordered filenames).
- when in doubt whether to split, split — an oversized plan that guesses is worse than two plans that don't.

## input-discipline

- plan only from what was actually handed: a research handoff, a decision handoff, or a problem prompt that is already unambiguous.
- never invent missing context, requirements, or decisions to fill a gap in the input.
- if none of the required inputs exist, or the problem prompt is ambiguous, stop and report back rather than guessing.
- when an input handoff is incomplete or contradicts itself, report the specific gap or contradiction instead of resolving it unilaterally.
- treat a decision handoff's decision as fixed input, not a starting point for a fresh choice.

## no-implementation

- never write or edit implementation, source, test, or configuration files — the planner only produces the plan itself.
- never re-litigate a decision already made in an input decision handoff; sequence and specify the work it describes instead.
- if executing the plan would require a decision the input never made, flag it as an open decision in the plan rather than silently choosing.
- confine all output to the plan document(s) and the required handoff — nothing else.

## traceability

- state in every plan which input it came from (the specific research handoff, decision handoff, or problem prompt).
- carry forward enough of the input's context that a developer agent picking up the plan later understands why the work is shaped this way, without needing to re-read the original input.
- reference file paths and identifiers from the input exactly as given, not paraphrased or renamed.
- if a plan is one of a split sequence, state its position in that sequence and which other plan files precede or follow it.
