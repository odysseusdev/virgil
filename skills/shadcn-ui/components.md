---
description: component selection, extension patterns, icon usage, and composition conventions for shadcn/ui.
---

# shadcn-ui components

apply when selecting, composing, extending, or wrapping shadcn/ui components in any project.

## component-selection

- prefer shadcn/ui components over base UI primitives when a shadcn equivalent exists
- use base UI primitives directly only when no shadcn equivalent exists, or shadcn's version lacks needed behaviour
- when doing so, wrap it in a local component (mirror shadcn's pattern) instead of scattering raw imports through app code
- prefer `Sheet` over `Dialog` for edge-sliding content such as mobile nav or side panels
- prefer `Popover` over `DropdownMenu` for single non-list overlays

## extension

- never edit files under `components/ui/`; they are generated and overwritten by `npx shadcn@latest add`
- create styled or extended variants in `components/styled/`; wrap, never fork
- extended components must accept and forward all props of the base shadcn component, including `className` and `ref`
- use `cn()` to merge custom class names with base defaults; append custom classes after the base
- use the `render` prop when rendering a shadcn component as a different element or custom component; Base UI has no `asChild`

## icons

- use Phosphor Icons (`@phosphor-icons/react`) for all icons in shadcn components
- default weight is `Regular`; use `Bold` for emphasis, `Light` for decorative only
- use `size={16}` inside compact elements such as buttons, inputs, and badges; use `size={20}` for standalone or nav icons
- set `aria-hidden={true}` on decorative icons; set `aria-label` on icon-only interactive elements

## component-patterns

- use flat import patterns (e.g. `<CardHeader>` not `<Card.Header>`); shadcn exports are flat by default
- always destructure and forward `className` and `ref` in any wrapper around a shadcn primitive
- use `cn()` with base classes first, conditional overrides second, and forwarded `className` last
- never rely on shadcn component internals or undocumented props; treat the public API as the contract
