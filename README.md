<div align="center">

<img src="assets/abandon-all-hope.png" width="160" alt="virgil" />

# virgil

![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![format](https://img.shields.io/badge/format-hephaestus-7B5EA7?style=flat-square)
![contributions](https://img.shields.io/badge/contributions-not_accepted-lightgrey?style=flat-square)

**_guiding me through this hell that is ai._**

a canonical source of ai agents and skills, written once in plain markdown, that can be carried through whichever circle of hell you're currently lost in.

[what is this?](#-what-is-this) | [the canon](#-the-canon) | [using it](#-using-it) | [contributing](#-contributing) | [license](#-license)

</div>

## 📜 what is this

`virgil` is my personal canon: the agents and skills i actually use, kept in one place instead of scattered loose across every project i touch. it doesn't write the code or finish the journey for you — it just makes sure every session knows the way down, and the way back out.

primarily this feeds [hephaestus](https://github.com/odysseusdev/hephaestus), my cli that binds to a canon directory like this one and forges its contents into whatever coding harness a project needs.

## 🗺️ the canon

```
virgil/
  agents/        # one .md file per agent
  skills/        # one subdirectory per skill
    <slug>/
      *.md
```

### agents

| agent                      | summary                                                                     |
| -------------------------- | --------------------------------------------------------------------------- |
| `agent-creator`            | creates a new canonical agent file from a description                       |
| `agent-refiner`            | updates an existing canonical agent file per requested changes              |
| `skill-creator`            | creates a new canonical skill directory and content file from a description |
| `skill-refiner`            | updates an existing canonical skill file per requested changes              |
| `typescript-cli-developer` | builds publishable TypeScript CLIs with Catppuccin-themed terminal output   |

### skills

| skill                | description                                                                  |
| -------------------- | ---------------------------------------------------------------------------- |
| `accessibility`      | WCAG AA rules — colour contrast, keyboard nav, ARIA, semantic markup, media  |
| `catppuccin`         | Catppuccin theming — flavour selection, accent choice, colour accuracy       |
| `handoff`            | where to write a handoff file, and when to write one at all                  |
| `hephaestus`         | frontmatter schema and body structure for hephaestus agents                  |
| `npm-package-dev`    | authoring, building, versioning, and publishing a TypeScript library package |
| `shadcn-ui`          | component selection, extension patterns, icon usage for shadcn/ui            |
| `typescript`         | TypeScript conventions — declarations, naming, types, functions, comments    |
| `typescript-cli-dev` | building CLI tools with TypeScript/Node — bin setup, args, UX, distribution  |
| `vitest`             | Vitest conventions — config, structuring, mocking, coverage, CI              |

the format both files follow — frontmatter fields, required sections, template tokens — is documented in [`skills/hephaestus/`](skills/hephaestus/) and enforced by the `*-creator` / `*-refiner` agents above.

## 🕯️ using it

### with hephaestus

```bash
hephaestus bind ~/path/to/virgil
hephaestus forge
```

### using outside hephaestus

**_"abandon hope, ye who skip the docs."_**

copy the agent or skill you want straight into your project's own agent/skill directory. the body of each file — role, steps, boundaries — is plain markdown and reads fine on its own, no cli required.

a few things are hephaestus-shaped rather than harness-agnostic, and won't survive the trip elsewhere unforged:

- **frontmatter** — fields like `tier`, `tools`, and `skills` follow hephaestus's own schema, documented in [`skills/hephaestus/`](skills/hephaestus/). a different harness will want its own shape here.
- **the `{{handoff.dir}}` token** — hephaestus agents write handoffs to a directory resolved at forge time. replace the token with a directory of your choosing.
- **the `{{skills}}` token** — hephaestus expands this at forge time into the listed skills' content. replace it with your own references or inline the skill yourself.

## 🤝 contributing

see [CONTRIBUTING.md](CONTRIBUTING.md).

## ⚖️ license

see [LICENSE](LICENSE).
