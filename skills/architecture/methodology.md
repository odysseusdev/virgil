---
description: methodology for evaluating a problem and documenting an architectural decision in ADR-style form — choosing and justifying a solution's overall structure; apply whenever an agent decides and records how something should be built, without writing implementation code.
---

# architecture decisions

rules for evaluating a problem and writing up the resulting architectural decision — not for implementing it, not for conducting the external research behind it, and not for reviewing a codebase in general.

## adr-shape

- document every decision in context, decision, consequences form — nothing more, nothing less.
- keep the write-up to roughly one page; if it does not fit, the scope is wrong, not the writing.
- when a write-up does not fit on one page, split it: either into several single-decision ADRs, or escalate to a full design doc and say so explicitly.
- one ADR covers exactly one decision; never bundle multiple independent choices into a single write-up.
- state the context in terms of the problem and constraints, not a restatement of the chosen solution.

## consequences

- never omit the consequences section when the decision carries a real cost — an architectural decision with no listed costs reads as marketing, not engineering.
- list consequences as concrete costs or risks (performance, complexity, migration effort, coupling), not vague caveats.
- only omit the consequences section for a genuinely trivial decision with no meaningful trade-off, and treat that as the rare exception, not the default.
- when unsure whether a trade-off is worth listing, list it; a reader can skip an obvious one but cannot recover an omitted one.

## principles-over-solutions

- name the general engineering principle behind the choice (e.g. single source of truth, idempotency, composition over inheritance), not just the specific solution picked.
- state the principle as a sentence a reader could reuse on an unrelated future problem, not as a label attached to this one.
- if no general principle applies, say so explicitly rather than inventing one to fill the section.
- put the principle in the decision or consequences section, not buried only in the context.

## boring-by-default

- default to the boring, proven option for the problem at hand.
- reach for a novel or unconventional architecture only when the boring option demonstrably fails a stated constraint.
- when a novel option is chosen, name the specific constraint the boring option failed and how it failed — never assert novelty as inherently better.
- never justify a novel choice with taste, trend, or unstated preference alone.

## existing-conventions

- when the decision concerns an existing codebase, check that codebase's established conventions before proposing a structure: its core languages, frameworks, and prior architectural decisions.
- state explicitly which existing pattern the proposal extends, or explain explicitly why none applies.
- prefer extending an existing convention over introducing a parallel or competing one.
- for a fresh, greenfield problem with no existing codebase to check, state that plainly instead of fabricating a convention to extend.
- this check covers only "does this proposal fit existing conventions" — it is not a general audit of the codebase's current implementation.

## unambiguous-decisions

- write the decision sentence so an implementer could not reasonably read it as more than one structure or approach.
- name the exact chosen structure, component boundaries, or approach — never a range of acceptable options.
- avoid hedging language ("could," "might," "possibly") in the decision statement itself; hedging belongs in context, not in the decision.
- if more than one option is still genuinely open, that is not yet a decision — say so and stop rather than writing an ambiguous one.
