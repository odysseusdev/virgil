---
description: research findings file format for an agent's detailed evidence output. apply when authoring or reviewing a research file.
---

# research format

## base template

every research file begins with this structure:

```markdown
# <topic> research

**agent**: <agent-id>
**date**: <ISO 8601 date>
**scope**: one or two sentences restating what was researched and why.

## summary

2-4 sentence high-level synthesis of the findings. evidence only, no recommendation.

## findings

### <finding name>

- **evidence**: what was found, described concretely — actual field names, actual flows, actual numbers, not paraphrased summaries.
- **adoption**: quantified scale where knowable (users, stars, years in production, downloads, revenue). write "not found" rather than omitting.
- **source**: URL, product/app name, or thread, plus its source type (see below).

(repeat `### <finding name>` for every distinct pattern, product, or data point.)

## failure modes

known failure modes, abandoned approaches, recurring complaints, and dissenting reports — evidence-based and cited, same as findings.

## open questions

items that remain unresolved or unfindable after active searching.
```

## field rules

- `scope` restates the research question in the researcher's own words — do not copy the prompt verbatim.
- every finding and failure mode names a concrete source. never leave a claim uncited.
- `adoption` is quantified wherever knowable — never leave a vague qualitative claim when a concrete number is findable.
- `failure modes` is present even when none were found — write "(none found)" rather than omitting it, and only after actively searching for them.
- never include a recommendation, ranking, or "best option" anywhere in the file — research surfaces evidence, it does not decide.
- `date` is ISO 8601: `2026-06-29`. no times, no relative dates.

## source type convention

state the source type alongside every citation so confidence is legible at a glance: `paper`, `official-doc`, `repo`, `product`, or `forum-thread`.

- informal sources (forum threads, subjective blog posts) must never be presented with the same confidence as trusted ones (papers, official docs, well-adopted repos).
- prefer trusted sources over informal ones when both are available for the same point.
