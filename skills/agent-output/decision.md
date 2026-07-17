---
description: decision file format for an agent's ADR-style output. apply when authoring or reviewing a decision file.
---

# decision format

## base template

every decision file begins with this structure:

```markdown
# <topic> decision

**agent**: <agent-id>
**date**: <ISO 8601 date>
**scope**: one or two sentences restating the problem being decided and why.

## context

the problem and constraints driving this decision, not a restatement of the chosen solution.

## decision

the exact chosen structure or approach, stated unambiguously, no hedging language, naming the general engineering principle behind the choice.

## consequences

concrete costs and risks (performance, complexity, migration effort, coupling). write "(none — trivial decision, no real trade-off)" rather than omitting.
```

## field rules

- `scope` restates the problem in the decider's own words — do not copy the prompt verbatim.
- `decision` names exactly one chosen structure or approach. if more than one option remains genuinely open, this is not yet a decision — do not write the file until it is resolved.
- `consequences` is present even when the answer is "none" — never omit it, and only write "(none — trivial decision, no real trade-off)" for genuinely trivial decisions.
- `context` never restates the chosen solution — it states the problem and constraints only.
- exactly one decision per file. never bundle multiple independent choices into a single write-up — split into multiple files instead.
- `date` is ISO 8601: `2026-06-29`. no times, no relative dates.
