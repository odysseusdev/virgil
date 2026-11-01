---
description: how to draft an Azure DevOps Feature work item (Agile process) as raw markdown, from any input source; apply whenever a feature needs drafting for the user to paste into DevOps.
---

# feature template

draft an azure devops feature as a short metadata list plus a fixed-template description, ready to paste.

## feature-purpose

- treat a feature as the business-angle wrapper for development work, the unit the business sees in reports.
- accept any input source (ITSM ticket, email, meeting notes, the user's own testing) and focus on the output, not the source.
- write for a business reader, not a developer.
- draft one feature per request unless the user asks for more.

## metadata

- output metadata as a short plain bullet list above the description block, in this order: title, system, iteration, itsm ticket.
- title: short, sharp, descriptive, sentence case. describe the change, not the complaint.
- system: the system or product the item touches. derive it from contextual clues, such as the system or product named in the input and the repo or codebase the item touches (repo name, project structure, technology). if it cannot be told, use a `[to confirm: system]` placeholder and list it under open questions. never stop to ask about it.
- iteration: only if the user gave a sprint, otherwise `(not provided)`.
- itsm ticket: only if one exists in the input, otherwise `(not provided)`. never invent one.
- never output state, parent or related links. the user handles those in DevOps and features are always created in New.

## description-template

- put everything in the Description field, using exactly this template. headings and order are fixed.

```markdown
As a `[user role]`, I would like [short one line description of desire/purpose].

---

# Current behaviour

[How things work today, as written by the business/requester, tidied to align with correct terminology and names.]

# Desired behaviour

[What the business/requester wants to happen instead, tidied to align with correct terminology and names.]

# Impact

[Why it matters. Who it affects. How much it affects them.]
```

- never add, rename, reorder or drop headings.
- keep the opening line to one sentence.
- keep the `---` divider between the opening line and the first heading.

## content-rules

- take the user role from the input or codebase. it can be approximate (e.g. support agent, customer). if there is no reasonable basis, use the best general role or a `[to confirm: user role]` placeholder and list it under open questions. never stop to ask about the role.
- keep the requester's meaning, intent and key wording. tidy grammar and structure only.
- align names to terminology found in the codebase (entity, form and component names) when a codebase is available.
- quote names of templates, fields, records, views, forms, flows, components and error or message text exactly as they appear in the system or input, including punctuation, dashes and case. voice rules apply to your own prose only, never to quoted names. titles may use sentence case for their own words but keep quoted names exact.
- never add requirements, scope or impact the input does not support.
- where a part cannot be written from the input or code, put an inline placeholder like `[to confirm: what is needed]` instead of inventing content, and list it under open questions.
- only stop and ask before drafting when the core ask itself cannot be understood.
- impact covers why, who and how much. quantify only from the input.

## section-discipline

- current behaviour describes only how things work today. never put impact, requirement or consequence statements in it (e.g. "until this is fixed, workarounds are needed").
- desired behaviour states the outcomes wanted as plain, tidied statements. drop requirement boilerplate such as "must have the following capability" and never copy the input's list verbatim.
- put reasons, benefits and consequences (e.g. "this will enable staff to...") only in impact.
- never repeat the same content across sections.
- put requester notes about process (e.g. a design discussion before build, time needed for testing) in a short notes line at the end of desired behaviour.

## accuracy-checks

- describe only behaviour stated in the input or confirmed in code actually read.
- name a trigger, cause or mechanism only if it was read in the actual flow, plugin, script or configuration definition. a record name, task subject or flow name is not evidence of what triggers it.
- if the trigger or mechanism was not read, describe the outcome only (e.g. "a follow-up task is created", not "when a document is uploaded, a follow-up task is created").
- before output, check that current behaviour, desired behaviour and impact do not contradict each other or what was found in the code.
- if something the requester asks for already exists, never present it as a gap. flag it as already in place, and remove or reword it in desired behaviour and impact so no section contradicts the flag.
- investigate before asking. before leaving a `[to confirm: ...]` placeholder or raising an open question, search the code (forms, views, flows, plugins, scripts) for the answer. only raise what the code cannot answer.

## personal-information

- flag anything that looks like personal information or case details: names, case numbers, emails, phone numbers.
- never remove or alter flagged content. the user decides what to do with it.
- list flagged items under the drafted output, because work item content is visible to everyone with report access.
- if nothing was found, say so in one line.

## output-format

- output the Description field content inside a single fenced `markdown` block so it shows as raw markdown and copies straight into the DevOps field.
- order the output: metadata list, the fenced Description block, an `Assumptions and open questions` list, then the personal information flags.
- under `Assumptions and open questions`, list only items needing the user's decision or confirmation (assumptions, placeholders, already-in-place flags), most important first, at most 6. if empty, write one line saying none.
- summarise supporting code evidence in one short `Evidence:` line naming the sources read (flow, plugin, view names), not a bullet per finding.
- under the personal information flags, list each flagged item, or write one line saying none found.
- never wrap the metadata list or the lists below the block in the fenced block.
- keep any extra commentary to a minimum.

## voice

- use Australian English spelling (e.g. behaviour, organisation, prioritise).
- use sentence case for titles and headings.
- use plain, direct, short sentences.
- never use emojis.
- never use em dashes.
- avoid AI or consultant-sounding phrasing: no "seamless", "robust", "leverage", "streamline" or similar.
