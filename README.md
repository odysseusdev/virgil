<div align="center">

<img src="assets/logo.png" width="160" alt="virgil" />

# virgil

![license](https://img.shields.io/badge/license-MIT-a6da95?style=for-the-badge&labelColor=363a4f)
![format](https://img.shields.io/badge/format-hephaestus-c6a0f6?style=for-the-badge&labelColor=363a4f)
![contributions](https://img.shields.io/badge/contributions-not_accepted-6e738d?style=for-the-badge&labelColor=363a4f)

**_guiding me through this hell that is ai._**

a compendium of ai agents and skills, written once in plain markdown, that follows me through whichever circle of hell i'm currently lost in.

[what is this?](#-what-is-this) | [what's in it?](#-whats-in-it) | [using it](#-using-it) | [contributing](#-contributing) | [license](#-license)

</div>

## 📜 what is this

`virgil` is my compendium of agents and skills i actually use, kept in one place instead of scattered loose across every project i touch.

this repo doesn't run anything itself. it just makes sure everything else i run knows the way down, and the way back out.

primarily this feeds [hephaestus](https://github.com/odysseusdev/hephaestus), my cli that binds to a canonical source directory like this one and forges its contents into whatever coding harness a project needs.

## 📦 what's in it?

```
virgil/
  agents/        # one .md file per agent
  skills/        # one subdirectory per skill
    <slug>/
      *.md
```

### agents

#### meta

| agent           | summary                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| `agent-creator` | creates a new canonical agent file from a description                       |
| `agent-refiner` | updates an existing canonical agent file per requested changes              |
| `skill-creator` | creates a new canonical skill directory and content file from a description |
| `skill-refiner` | updates an existing canonical skill file per requested changes              |

#### research

| agent          | summary                                                             |
| -------------- | ------------------------------------------------------------------- |
| `investigator` | surfaces existing codebase patterns, architecture, and conventions  |
| `researcher`   | surfaces external prior solutions, adoption data, and failure modes |

#### plan

| agent       | summary                                                                   |
| ----------- | ------------------------------------------------------------------------- |
| `architect` | evaluates a problem and documents an architectural decision ADR-style     |
| `planner`   | turns a research handoff, decision handoff, or problem prompt into a plan |

#### build

| agent           | summary                                                                              |
| --------------- | -------------------------------------------------------------------------------------- |
| `web-developer` | implements React/web frontend work                                                   |
| `cli-developer` | implements TypeScript CLI tools and publishable npm packages                         |
| `tester`        | writes and runs verification tests beyond a developer's baseline coverage, optional  |
| `reviewer`      | reads built code and issues an itemized, severity-rated review with a verdict        |
| `documenter`    | updates repo-local documentation to reflect a finished, reviewed change              |

#### devops

| agent                  | summary                                                                 |
| ---------------------- | ----------------------------------------------------------------------- |
| `work-item-writer`     | drafts Azure DevOps features, bugs and user stories as raw markdown     |
| `release-notes-writer` | turns a version's work items file into business-facing release notes   |

### pipeline

some agents are designed to work together in a pipeline, each stage handing its output to the next as a handoff:

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 12, "bottom": 6}}}}%%
flowchart LR
  subgraph research[research]
    investigator["`**investigator**
    *codebase evidence*`"]
    researcher["`**researcher**
    *external evidence*`"]
  end

  subgraph plan[plan]
    architect["`**architect**
    *decisions*`"]
    planner["`**planner**
    *implementation plans*`"]
  end

  subgraph build[build]
    webDeveloper["`**web-developer**
    *react/web frontend*`"]
    cliDeveloper["`**cli-developer**
    *typescript cli/npm*`"]
    tester["`**tester**
    *verification tests, optional*`"]
    reviewer["`**reviewer**
    *severity-rated findings*`"]
    documenter["`**documenter**
    *repo-local docs*`"]
  end

  investigator --> architect
  researcher --> architect
  architect --> planner
  planner --> webDeveloper
  planner --> cliDeveloper
  webDeveloper -.-> tester
  cliDeveloper -.-> tester
  tester --> reviewer
  reviewer --> documenter

  style research stroke-dasharray: 5 5
  style plan stroke-dasharray: 5 5
  style build stroke-dasharray: 5 5
```

reviewer may loop back to whichever build agent produced the code, until it approves, before handing off to documenter.

other agents exist outside this shape too, like the meta ones that maintain this canon, the devops ones that draft work items and release notes on their own, or future one-offs built for a specific job.

### skills

skills fall into two shapes: methodology skills an agent reviews before acting (`research`, `architecture`, `planning`, `agent-output`), and convention skills that encode a personal preference of mine for a specific language, framework, or tool (`typescript`).

the list grows too fast to keep mirrored here.

the format both agents and skills follow (frontmatter fields, required sections, template tokens) is documented in [`skills/hephaestus/`](skills/hephaestus/) and enforced by the `*-creator` / `*-refiner` agents above.

## 🔧 using it

### with hephaestus

```bash
hephaestus bind ~/path/to/virgil
hephaestus forge
```

### using outside hephaestus

**_"abandon hope, ye who skip the docs."_**

copy the agent or skill you want straight into your project's own agent/skill directory. the body of each file (role, steps, boundaries) is plain markdown and reads fine on its own, no cli required.

a few things are hephaestus-shaped rather than harness-agnostic, and won't survive the trip elsewhere unforged:

- **frontmatter**: fields like `tier`, `tools`, and `skills` follow hephaestus's own schema, documented in [`skills/hephaestus/`](skills/hephaestus/). a different harness will want its own shape here.
- **the `{{output}}` token**: hephaestus agents write their output (handoffs, research, decisions, plans) to a directory resolved at forge time. replace the token with a directory of my choosing.
- **the `{{skills}}` token**: hephaestus expands this at forge time into the listed skills' content. replace it with your own references or inline the skill yourself.

## 🚪 contributing

see [CONTRIBUTING.md](CONTRIBUTING.md).

## ⚖️ license

see [LICENSE](LICENSE).
