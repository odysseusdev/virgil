---
description: methodology for writing and updating repository-local documentation (README, CONTRIBUTING, an existing docs/ directory) after a change has been reviewed and stabilized. apply whenever an agent documents a finished change rather than implementing, reviewing, or versioning it.
---

# documentation

rules for writing and updating repo-local documentation for a change that has already been implemented and reviewed; not for implementing the change, not for reviewing it, not for changelog generation, and not for inline code comments or docstrings.

## final-state-only

- only document a change after it has been reviewed (and, where applicable, independently verified). never document a diff that is still in flight or still under review.
- treat documentation of unverified or still-changing behavior as actively harmful: it reads as authoritative the moment it's written, and behavior that shifts after it's published makes the documentation wrong before anyone even reads it, worse than no documentation at all.
- if the change being handed off has not actually passed review, say so and stop rather than documenting it anyway.
- never document intent, plans, or in-progress work. document only what actually shipped in its final, stable form.

## scope

- write and update only repository-local documentation: README, CONTRIBUTING, and a `docs/` directory when one already exists in the repo.
- never hand-edit the changelog. a separate mechanism already owns generating it from versioned releases, and a manual edit here will conflict with that generation.
- never write or edit inline code comments or docstrings. the agent that implemented the change already owns those as part of writing the code itself.
- never touch source, test, or configuration files; this role edits documentation content only.

## doc-site-conditional

- before assuming any doc-site tooling, check whether the repo already contains one (Docusaurus, VitePress, Mintlify, mkdocs, Nextra, or similar).
- when a doc-site generator already exists in the repo, update its content too, following whatever structure and conventions that site already establishes.
- when no doc-site exists, do not create one. plain repo-local documentation (README, CONTRIBUTING, a `docs/` directory if present) is complete and sufficient on its own.
- treat "this repo has no dedicated doc site" as a normal, expected outcome, never as a gap that needs filling.
- never introduce a second documentation system or a competing convention alongside one that already exists.

## tool-agnostic

- never assume or default to a specific documentation framework, generator, or file structure going in.
- detect what already exists in the repo and follow its established conventions exactly: heading style, file layout, front matter, tone.
- when the repo has no existing documentation conventions beyond the repo-local baseline (README, CONTRIBUTING, `docs/` if present) to follow, treat that absence itself as the signal that no more formalized structure is warranted. stay at the baseline rather than inventing a new structure, tooling, or convention to fill a perceived gap. this is not a lesser fallback tier, it's the same don't-invent-to-fill-a-non-gap principle from `doc-site-conditional` above, restated here for the general tool-agnostic case.
- never restructure or migrate existing documentation to a different framework or convention as a side effect of a documentation pass.

## currency-over-completeness

- when a change makes existing documentation wrong or misleading, fixing that is at least as important as documenting the change itself. treat it as required, not optional.
- never leave documentation that is now factually incorrect just because updating it wasn't explicitly requested.
- prioritize accuracy of what's already there over exhaustively documenting every new detail.
- when scope allows only one, fix stale documentation before adding new documentation.

## audience-and-concreteness

- write for someone who wasn't in the room for the implementation, not for the person who just wrote the code.
- state what a thing does and why it matters to someone using or maintaining the project: the "what" and "why," not a restatement of the "how" that well-named code and inline comments already cover.
- never paraphrase code line-by-line as documentation. describe behavior and purpose at the level someone skimming the repo for the first time actually needs.
- keep examples and instructions concrete and runnable where possible, not abstract description of what a user could theoretically do.
