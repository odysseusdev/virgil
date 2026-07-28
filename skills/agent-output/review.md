---
description: review file format for an agent's itemized findings output. apply when authoring or reviewing a review file.
---

# review format

## base template

every review file begins with this structure:

```markdown
# <topic> review

**agent**: <agent-id>
**date**: <ISO 8601 date>
**scope**: one or two sentences restating what was reviewed, in the reviewer's own words.
**source**: <path to build handoff being reviewed>

## summary

one or two sentences giving an at-a-glance severity breakdown, e.g. "2 blocking, 3 should-fix, 1 nitpick".

## findings

`path/to/file:line` **blocking**: description. fix: what to do.
`path/to/file:line` **should-fix**: description. fix: what to do.
`path/to/file:line` **nitpick**: description.

(repeat for every distinct finding, in the order encountered or by descending severity.)

## verdict

one of `approve`, `approve-with-notes`, `changes-required` (any `blocking` finding forces `changes-required`), plus one sentence explaining why.
```

## field rules

- `scope` restates what was reviewed in the reviewer's own words. do not copy the prompt verbatim.
- `source` is mandatory and names the exact build handoff path this review traces back to. never write a review that appears to originate from nowhere.
- every finding names an exact file and line, backtick-wrapped (`path/to/file:line`), and uses exactly one of three severities: `blocking`, `should-fix`, `nitpick`.
- `blocking` findings must block approval; `should-fix` findings are worth doing but not release-blocking. `nitpick` findings are optional polish and do not require a `fix:` line.
- `verdict` is mandatory and is exactly one of `approve`, `approve-with-notes`, `changes-required`; never a free-text substitute.
- `verdict` must be logically consistent with `findings`: a `blocking` finding present anywhere in the file means the verdict must be `changes-required`. no blocking finding present is a precondition for either `approve` or `approve-with-notes`.
- `date` is ISO 8601: `2026-06-29`. no times, no relative dates.

## filename convention

reviews are written to `{{output}}/reviews/YYYY-MM-DD-review-<slug>.md`, matching the directory-per-artifact-type pattern already used for `plans/`, `decisions/`, and `research/`.

- the reviewer's own handoff stays a short pointer, same as every other artifact-producing role: its `## result` section summarises the outcome at a glance and names the review file's path, it never repeats the full findings list.
