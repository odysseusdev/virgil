---
description: setup, tooling, theming, dark mode, and CSS variable conventions for shadcn/ui with Tailwind CSS v4 and Catppuccin Macchiato.
---

# shadcn-ui conventions

apply when initialising or configuring a project that uses shadcn/ui, Tailwind CSS v4, and the Catppuccin Macchiato colour scheme.

## tooling

- run `npx shadcn@latest init` with the Default style (not New York) and base ui (not radix ui)
- install components with `npx shadcn@latest add <component>`; never manually copy source files
- use Tailwind CSS v4; do not downgrade to v3
- use `cn()` (composed from `clsx` and `tailwind-merge`) for all class merging
- never use string concatenation or template literals for conditional class names

## file-structure

- shadcn-generated components live in `components/ui/`; never hand-edit this directory
- custom or extended variants live in `components/styled/`
- extend by wrapping; never fork or duplicate generated source
- re-running `npx shadcn@latest add` will overwrite `components/ui/` files; keep all custom code outside that directory

## theming

- bridge Catppuccin Macchiato semantic tokens to shadcn CSS variables in `globals.css`
- in `.dark`, map shadcn vars to Macchiato tokens (e.g. `--background: var(--ctp-base)`, `--foreground: var(--ctp-text)`)
- in `:root`, map shadcn vars to Catppuccin Latte equivalents for light mode; include latte palette vars when a light toggle is required
- never hardcode colour values in components; all colour flows through shadcn CSS variables
- use `--muted` and `--muted-foreground` for disabled and placeholder states; never add custom colour classes for these

## dark-mode

- use the `class` strategy; toggle dark mode by adding or removing the `dark` class on `<html>`
- dark mode (Catppuccin Macchiato) is the default; initialise `<html class="dark">` unless a stored preference overrides
- persist user preference in `localStorage` under the key `theme`
- initialise theme before first paint to avoid FOUC; place the init script in `<head>` before stylesheets
- expose theme state via React context so any component can read or trigger a toggle
