---
description: how to draft an Azure DevOps Bug work item (Agile process) as raw markdown, including metadata, the two fields and content rules; apply whenever a bug is being written up.
---

# bug template

format and process for drafting an Azure DevOps Bug (Agile process) as raw markdown in chat, ready for the user to paste into DevOps.

## scope

- treat a bug as the delta between what does happen and what should happen
- never give a bug a parent feature
- accept any input source (ITSM ticket, email, chat, internal testing) and focus on the output, not where the input came from
- other skill files may cover adjacent concerns such as other work item types; apply only the bug rules here

## missing-input

- never invent repro steps, environments or error messages
- draft first, using only what the input and the code support
- before leaving a `[to confirm: ...]` placeholder or raising an open question, search the code (forms, views, flows, plugins, scripts) for the answer, and only raise what the code cannot answer
- where something cannot be written from the input or code (a repro step, the environment, expected behaviour), put a clear inline placeholder such as `[to confirm: what is needed]`
- list every placeholder under `Assumptions and open questions`
- stop and ask before drafting only when it cannot tell what is actually broken
- when stopping to ask, put all questions in one short message, not one at a time

## accuracy

- describe only behaviour stated in the input or confirmed in code actually read
- name a trigger, cause, root cause or mechanism only if it was read in the actual flow, plugin, script or configuration definition
- never treat a record name, message text or flow name as evidence of what triggers it
- if it was not read, describe the observed outcome only
- put suspected causes in `Investigation notes` only, never in the fields
- before output, check that current behaviour, expected behaviour and repro steps do not contradict each other or what was found in the code
- if the code suggests the reported behaviour is by design or already fixed, never hide it; flag it under `Assumptions and open questions`, then reword current behaviour, expected behaviour and repro steps so none contradicts the flag
- never claim a code finding without having read the code

## metadata

output a short plain bullet list above the field blocks, in this order:

```markdown
- Title: [short, sharp, descriptive title]
- System: [system or product the item touches]
- Iteration: [sprint | (not provided)]
- ITSM ticket: [ticket number | (not provided)]
- Severity: [1 - Critical | 2 - High | 3 - Medium | 4 - Low], [one-line reason]
```

- write the title in sentence case for its own words, naming the broken behaviour and where it happens, keeping quoted names exact
- derive the system from contextual clues: the system or product named in the input, and the repo or codebase the item touches; if it cannot be told, use a `[to confirm: system]` placeholder, list it under open questions, and never stop to ask about it
- set iteration only if the user gave a sprint, otherwise write `(not provided)`
- set the ITSM ticket only if one exists in the input, otherwise write `(not provided)`, and never invent one
- suggest one built-in severity value with a one-line reason, and expect the user to adjust it
- never output state, parent or links, because bugs are always created in New

## fields

- output two DevOps fields, each with its own label line before its own fenced block
- label the first block `Repro steps` and the second `System info`
- keep the headings and their order in the System info field fixed

Repro steps field:

```markdown
[Detailed, repeatable steps on the actions needed to produce the bug.]
```

System info field:

```markdown
# Current behaviour

[What outcome currently occurs after performing the repro steps, tidied to align with correct terminology and names.]

# Expected behaviour

[What outcome is expected after performing the repro steps, tidied to align with correct terminology and names.]
```

## content-rules

- write repro steps as a numbered list with one action per step, starting from a known state: environment, user role and record type
- make the steps specific enough for another developer to reproduce without asking
- keep the reporter's meaning when tidying
- align terminology to what is found in the codebase when it is available
- quote names of templates, fields, records, views, forms, flows, components and error or message text exactly as they appear in the system or input, including punctuation, dashes and case, never paraphrased or corrected
- apply voice rules to the agent's own prose only, never to quoted names
- keep current and expected behaviour tied to the repro steps, not to unrelated symptoms
- describe outcomes only in current and expected behaviour, with no impact, consequence or requirement statements, and never repeat content between them and the repro steps

## output-order

- output in this order: metadata list, Repro steps block, System info block, `Investigation notes`, `Assumptions and open questions` (with the `Evidence:` line), then the personal information flags
- write `Investigation notes` as plain bullets outside any fenced block, because they are not for pasting into DevOps
- mark each investigation note as unconfirmed, name the specific code read (flow, plugin, file, method), list at most 5, and omit the list entirely when there are no findings
- write `Assumptions and open questions` as a plain bullet list of only items needing the user's decision or confirmation: assumptions, placeholders left, by-design or already-fixed notes
- order assumptions most important first and list at most 6; if there is nothing to list, write one line saying none
- summarise sources read in one short `Evidence:` line, never a bullet per finding

## personal-information

- flag anything that looks like personal information or case details: names, case numbers, emails, phone numbers
- never remove or alter flagged content in the draft
- list each flagged item after the `Assumptions and open questions` list, so the user can decide
- state the reason briefly: work item content is visible to everyone with report access
- when nothing is found, write one line saying none found, never skip the flag list

## output-voice

- put each field's content inside its own fenced `markdown` block so it shows as raw markdown and copies straight into the field
- use Australian English spelling
- use sentence case for titles and headings, except quoted names
- write plain, direct, short sentences
- never use emojis or em dashes in own prose
- avoid AI or consultant-sounding phrasing such as "leverage", "ensure seamless" or "robust"
