---
description: personal conventions for choosing and wrapping UI component primitives (shadcn/ui, Base UI, Radix) in React projects; applies when selecting or building UI components.
---

# shadcn ui conventions

personal preference for how UI primitives get selected and wrapped in React projects, not a general shadcn/Base UI/Radix tutorial.

## component-selection

- always choose a shadcn/ui component first for any UI need
- drop down to a primitive/headless library directly only when shadcn has no equivalent component
- exhaust shadcn's available components before reaching for a primitive library

## primitive-library-choice

- prefer Base UI over Radix when a primitive/headless library is needed
- when an existing repository already uses Radix, defer to and extend that existing choice rather than introducing Base UI
- never mix primitive libraries (Base UI and Radix) within a single project

## wrapping-primitives

- never consume a primitive library's components directly in JSX
- always wrap a primitive component in your own component before use
- place wrapped components in the same file/structure location shadcn uses for its generated components (e.g. a `components/ui`-equivalent directory)

## styling-wrappers

- style wrapped primitive components the same way shadcn's own generated components are styled
- use `cva` (class-variance-authority) to define variants
- use Tailwind CSS for styling
- forward refs on wrapped components
- match the general shape of shadcn's own generated components rather than inventing a different wrapping pattern
