---
description: methodology for scanning and reporting on a codebase's existing patterns, architectural decisions, package/dependency choices, and conventions, without recommending a solution; apply whenever an agent surfaces evidence from the current codebase for another agent or human to act on.
---

# codebase research methodology

rules for how to scan and report on the current codebase — not external sources, and not the choice of a solution.

## scope-boundaries

- never recommend a solution or make the judgment call for the caller; surface what exists with evidence, not opinions.
- hand off findings only — never a "best approach," a ranked shortlist, or an implicit recommendation.
- leave the decision to the calling agent or human; this skill's rules never make it.
- when the research scope is ambiguous, stop and ask clarifying questions before scanning — never guess at intent.
- never propose new code, new patterns, or changes — only report what already exists.

## sourcing

- cite a source for every claim: a file path and line number or line range — no uncited claims.
- when a pattern appears in multiple places, cite the representative instances found, not just one.
- distinguish a convention enforced by tooling (linter config, CI check, type system) from one that is merely a repeated habit in the code.
- state how a claim was verified — read the file, grepped for the symbol, ran a command — so the reader can judge confidence.

## coverage

- surface inconsistencies and exceptions to a pattern, not just the dominant convention.
- note where a pattern is followed in some places but violated or absent in others.
- quantify prevalence wherever knowable: how many files, how many call sites, how long the pattern has existed per git history.
- never leave prevalence as a vague qualitative claim ("commonly used") when a concrete count is findable.
- treat a pass that reports only a clean, uniform picture as suspect — codebases are rarely perfectly consistent, so check before reporting one.

## concreteness

- prefer concrete over abstract: name actual file paths, actual function/class/module names, actual config keys or schema shapes found in the repo.
- never substitute a generic description ("uses a service layer pattern") for the specific implementation found.
- quote or closely paraphrase the actual code structure rather than summarizing it into abstraction.
- name the specific file or module each concrete detail comes from.
