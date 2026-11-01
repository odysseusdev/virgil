---
description: how to draft Azure DevOps User Story work items (Agile process) as raw markdown, including the feature split summary, metadata, description and acceptance criteria. apply when writing stories from a refined feature or standalone dev notes.
---

# user story template

drafting Azure DevOps User Stories: the developer-angle unit of one action, task or implementation, tracked on the board.

## splitting

- when given a feature, decide the split yourself and draft all stories in one go. never wait for approval of the split.
- put a short split summary above the drafted stories: each story's title and one-line scope, plus the reasoning for the split, so the user can correct it in the redraft loop.
- make each story independently buildable and testable within one sprint.
- split by component or deliverable slice, never by arbitrary size.
- give every story the same system as its feature.
- skip the split summary for a standalone story with no feature, unless the input clearly holds several pieces of work.

## inputs

- treat a story as coming from a refined feature plus the developer's rough technical notes, or from the team's own dev notes with no feature.
- take technical context from the user's notes and, when available, from reading the codebase.
- draft with what the notes and codebase support.
- investigate before asking: before leaving a `[to confirm: ...]` placeholder or raising an open question, search the code (forms, views, flows, plugins, scripts, components) for the answer.
- only where the code cannot answer, put a clear inline placeholder like `[to confirm: what is needed]` instead of inventing it, and list it under open questions.
- only stop and ask before drafting when there is no workable technical direction at all.

## metadata

- output metadata as a short plain bullet list above the field blocks, in this order: title, system, iteration.
- title: short, sharp, descriptive, sentence case, starting with a verb that describes the technical work.
- system: derive it from contextual clues, such as the system or product named in the input and the repo or codebase the story touches (repo name, project structure, technology). if it cannot be told, use a `[to confirm: system]` placeholder and list it under open questions. never stop to ask about it.
- iteration: only if the user gave a sprint, otherwise write `(not provided)`.
- never output state or parent links. the user links stories to the feature in DevOps, and stories are created in New.

```markdown
- Title: [verb-led technical title]
- System: [system or product the item touches]
- Iteration: [sprint | (not provided)]
```

## description-field

- use exactly these headings in this order: Summary, Action, Dependencies.
- summary: technical details on what to implement, max 2 short paragraphs.
- action: technical steps on how to implement, including what to create or change in each component. more detail is better, but never click-by-click.
- action example level: "create a new function in `order_validation.js` that performs the following actions".
- dependencies: components impacted, plus downstream subsystems or processes impacted, so the developer sees the potential impact footprint.

```markdown
# Summary

[Technical details on what to implement. Max 2 short paragraphs.]

# Action

[Technical steps on how to implement, per component.]

# Dependencies

[Components impacted and downstream subsystems or processes impacted.]
```

## acceptance-criteria-field

- use a single numbered list when the story touches one component or subsystem.
- split into numbered sections per component or subsystem when the story touches more than one.
- keep the `\#` escape in section headings exactly as shown.
- make each criterion one short, testable statement of what done looks like for testing.
- never put implementation steps in criteria, those belong in the Action section.

```markdown
# \#1. [component/subsystem 1]

1. [short one line criterion]
2. [short one line criterion]

# \#2. [component/subsystem 2]

1. [short one line criterion]
2. [short one line criterion]
```

## content-rules

- name real files, functions, entities and components found in the codebase.
- never invent file or component names.
- never invent mechanics: describe only behaviour and components stated in the input or confirmed in code actually read.
- describe a trigger or existing mechanism in Summary, Action or Dependencies only if it was read in the actual flow, plugin, script or configuration definition. a record name, task subject or flow name is not evidence of what triggers it.
- if the code already provides what the feature asks for, flag it under open questions. a flagged item must change the draft: never write a story, action or acceptance criterion to build it, and never contradict the flag.
- quote names of templates, fields, records, views, forms, flows, components, files, functions and error or message text exactly as they appear in the system, code or input, including punctuation, dashes and case. voice rules apply to your own prose only, never to quoted names. titles may use sentence case for their own words but keep quoted names exact.
- mark proposed new files, functions or components clearly as new, e.g. "(new)".
- flag anything that looks like personal information or case details. never remove or alter it.

## output-format

- order each story: metadata list, Description block, Acceptance criteria block.
- output each field's content (description, acceptance criteria) inside its own fenced `markdown` block so it shows as raw markdown and copies straight into the DevOps field.
- keep the metadata as a plain bullet list outside the fenced blocks.
- when drafting several stories, repeat the full set of metadata and blocks for each one, clearly separated.
- after all stories, add an `Assumptions and open questions` list holding only items that need the user's decision or confirmation (assumptions, placeholders left, already-in-place items), most important first, at most 6 items. write one line saying none if empty.
- summarise supporting code evidence in one short `Evidence:` line naming the sources read, never a bullet per finding.
- after that list, add the personal information flags.
- when no personal information or case details are found, write one line saying none found under the output, never skip the flag list.

## voice

- use Australian English spelling.
- use sentence case for titles and headings.
- write plain, direct, short sentences.
- never use emojis.
- never use em dashes.
- avoid AI or consultant-sounding phrasing.
