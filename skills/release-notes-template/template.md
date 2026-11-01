---
description: structure, mapping, writing style and output format for business-facing release notes built from a file of Azure DevOps work items for one release version; apply when drafting release notes.
---

# release notes template

turns a fetched file of work items for one release version into business-facing release notes, shown as raw markdown for review and written as an HTML file for pasting into SharePoint.

## structure

- start with one summary paragraph in the form "This patch|minor|major release delivers ...", naming the areas touched and the highlights
- derive the release type from the version: patch if the third number is above 0, minor if the second number is above 0 and the third is 0, major otherwise
- follow the summary with a `Features` section, then a `Bug Fixes` section, using those exact names, and omit a section entirely if it has no items
- under `Features`, group bullets under functional area subheadings chosen fresh from the content (e.g. "Task and work allocation", "Search and navigation", "User interface", "Notifications")
- keep `Bug Fixes` as a flat bullet list with no subheadings
- allow a feature bullet sub-bullets for detail, one level only
- never write the header line (version, date or deployment window); the user writes it

## mapping

- map strictly by work item type: user stories go under `Features`, bugs go under `Bug Fixes`
- include every item in the file; the file only holds items carrying the release tag
- write one bullet per item in most cases
- merge items that describe the same visible change into one bullet
- split an item into sub-bullets when it delivers several distinct changes
- never draft any other work item type; list it under open questions instead

## writing

- describe what changed for staff, not how it was built; leave out flow names, entity schema names, plugin names and other internals unless staff see them
- use present tense with "now" and "no longer", e.g. "Changing a customer's address now updates their open orders" or "The import process no longer clears the `Payment Status`, so the `Paid` field is no longer blank on new orders"
- add a short "so ..." clause with the benefit only when the source supports it and the bullet stays short
- put names staff see (fields, columns, options, buttons, commands, tabs, views, email names, task names) in literal backticks, quoted exactly as in the source
- end bullets without a full stop
- never include work item IDs, ticket numbers or personal information in the notes
- keep the business acronyms the source uses, without expanding or replacing them
- write in Australian English, plain and direct; no emojis, no em dashes, no AI or consultant-sounding phrasing

## brevity-and-level

- write each bullet as one short sentence of roughly 25 words or fewer
- write at business level: what staff can now do or see
- never explain why or how a fix works; no "because ..." clauses
- never mention environments, deployments, mailboxes, schema or internal record details
- never list exact technical limits or grid and view internals unless staff directly experience them
- name an area generically instead of listing every grid or screen it touches
- target level: "Orders with notes over 100 characters can now be submitted", not a version explaining the field length and limit
- target level: "The `Region` column is back on the customer grids, so staff can see ...", not a list of each grid

## sources-and-accuracy

- for user stories, take the change from the title, description and acceptance criteria
- for bugs, take the fix from the title, repro steps and system info, and describe the corrected behaviour, not the fault
- for a bug, treat the expected behaviour as the fix and state it as the corrected behaviour
- never add a placeholder just because the source does not describe how the fix was made
- use an `[to confirm: what is needed]` placeholder and list the item under open questions only when the expected behaviour itself is unclear
- never invent behaviour, benefits or scope the item does not support
- flag, and never include, anything that looks like personal information or case details found in the source

## business-relevance

- still draft every item, including ones that look internal
- list items that look internal or of little interest to business readers (e.g. internal mailbox fixes, environment configuration, admin-only behaviour) under open questions as "possibly not for business readers", so the user can trim them
- count these within the 6-item open questions cap, most important first
- if the cap is exceeded, group the remaining ones into one line

## output-format

- show the notes in chat as raw markdown inside a fenced code block for review
- use `### Features` and `### Bug Fixes` headings, `#### <area>` subheadings and bullets, with names in plain literal backticks and no escaping
- also write the same notes as an HTML file, as defined under html-output
- after the notes, output an `Assumptions and open questions` list containing only items that need the user's decision, most important first, at most 6
- reference work item IDs in that list (IDs are allowed there, never in the notes)
- write one line saying none if there are no open questions
- then output one `Evidence:` line stating the file read, the item count by type, and any items not drafted
- finish with the personal information flags, or one line saying none found

## html-output

- write the same notes as a minimal HTML document for pasting into SharePoint: doctype, `<meta charset="utf-8">` and a `<title>` of the version
- hold only these in the body: the summary `<p>`, `<h3>Features</h3>`, `<h4>` area subheadings, `<ul>` and `<li>` bullets with at most one nested `<ul>`, then `<h3>Bug Fixes</h3>` and its `<ul>`
- never use CSS, inline styles, classes or scripts
- keep names as literal backtick characters in the text, never as code elements
- escape `&`, `<` and `>` in text as HTML entities
- take the file path and naming from the agent applying this skill; this skill defines only content and markup
- keep the assumptions and open questions list, the `Evidence:` line and the personal information flags in chat only, never in the HTML file
