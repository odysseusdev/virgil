---
description: methodology for conducting and reporting web research (industry patterns, prior art, adoption evidence, failure modes) on a problem or idea, without recommending a solution, including fanning candidate deep dives out to parallel delegated calls; apply whenever an agent gathers evidence from outside the current codebase.
---

# web research methodology

rules for how to conduct and report web research — sourced from outside the codebase (papers, docs, products, forums), not the current codebase, and not the choice of a solution.

## scope-boundaries

- never recommend a solution or make the judgment call for the caller; surface patterns with evidence, not opinions.
- hand off findings only — never a ranked shortlist, a "best option," or an implicit recommendation.
- leave the decision to the calling agent or human; this skill's rules never make it.
- when the research scope or idea handed off is ambiguous, stop and ask clarifying questions to narrow scope before researching — never guess at intent.

## sourcing

- cite a source for every claim: a URL, an app/product name, or a subreddit/forum thread name — no uncited claims.
- prefer trusted sources — research papers, well-maintained or high-star repos, official documentation — over stack overflow threads, reddit posts, and other informal user-driven sources.
- when only informal sources exist for a point, say so explicitly rather than presenting it with the same confidence as a trusted source.
- state the source type alongside each finding (paper, official doc, repo, forum thread) so the reader can weigh its reliability at a glance.

## coverage

- always surface what has not worked — failure modes, abandoned approaches, recurring complaints — alongside what has.
- treat research that reports only success stories as incomplete; it is marketing material, not research, and must not be handed off as-is.
- actively search for counter-evidence and dissenting reports, not only confirming ones.
- quantify adoption and scale wherever knowable: user counts, github stars, years in production, revenue, download counts.
- never leave adoption as a vague qualitative claim ("popular," "widely used") when a concrete number is findable.

## concreteness

- prefer concrete over abstract: name actual field names, actual UX flows, actual data model or schema shapes found in the wild.
- never substitute a generic description ("a good UX," "a data model") for a specific example pulled from a source.
- quote or closely paraphrase the wording or structure found in source material rather than summarizing it into abstraction.
- name the specific product, project, or paper each concrete detail comes from.

## fan-out

- delegate each independent candidate's deep dive as a separate parallel `delegate` call once the breadth search turns up more than a couple of genuinely independent candidates worth a full deep dive; for only one or two candidates, research them directly instead — delegation overhead isn't worth paying without real parallelism to gain.
- carry the full evidence/adoption/source finding template and this skill's sourcing, coverage, and concreteness rules verbatim in every delegate prompt's text — a delegated instance has no access to this skill file, so all necessary context and rules must travel with the dispatch, not by reference.
- scope each delegate call to exactly one candidate, and require that delegate to independently search for counter-evidence and failure modes for its own candidate, not only supporting evidence — the coverage rules apply per-delegate, not only to the parent's own work.
- treat every finding a delegate returns as unverified until it is checked against this skill's sourcing, coverage, and concreteness rules; never fold a returned finding into the research output without that check — reject it, request it be redone, or mark it explicitly incomplete instead.
- keep cross-candidate or domain-level failure modes — ones that belong to no single candidate — as the parent researcher's own direct responsibility to search for; no delegate, scoped to one candidate, will surface those.
