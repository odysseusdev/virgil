---
description: Catppuccin theming rules - flavour selection, accent choice, colour accuracy, and gap reporting for any application or config.
---

# catppuccin

governs how the Catppuccin colour scheme is applied across any application or configuration that needs theming.

## flavour-selection

- always use Catppuccin Macchiato as the default flavour
- use Catppuccin Latte only when light mode is needed or when it is an explicitly optional variant (e.g. a web app with a dark/light toggle)
- never mix tokens from different flavours (e.g. no Macchiato base with Latte text)
- never use Mocha or Frappé

## accent

- when the theme supports an accent or highlight colour, always use Mauve
- never pick a different accent unless the caller explicitly overrides it
- apply Mauve consistently — never use it in one slot and a different accent in another

## macchiato-palette

never invent or approximate Macchiato colours; use only these official hex values:

- base `#24273a`, mantle `#1e2030`, crust `#181926`
- surface0 `#363a4f`, surface1 `#494d64`, surface2 `#5b6078`
- overlay0 `#6e738d`, overlay1 `#8087a2`, overlay2 `#939ab7`
- subtext0 `#a5adcb`, subtext1 `#b8c0e0`, text `#cad3f5`
- rosewater `#f4dbd6`, flamingo `#f0c6c6`, pink `#f5bde6`, mauve `#c6a0f6`, red `#ed8796`, maroon `#ee99a0`, peach `#f5a97f`, yellow `#eed49f`, green `#a6da95`, teal `#8bd5ca`, sky `#91d7e3`, sapphire `#7dc4e4`, blue `#8aadf4`, lavender `#b7bdf8`

## latte-palette

never invent or approximate Latte colours; use only these official hex values:

- base `#eff1f5`, mantle `#e6e9ef`, crust `#dce0e8`
- surface0 `#ccd0da`, surface1 `#bcc0cc`, surface2 `#acb0be`
- overlay0 `#9ca0b0`, overlay1 `#8c8fa1`, overlay2 `#7c7f93`
- subtext0 `#6c6f85`, subtext1 `#5c5f77`, text `#4c4f69`
- rosewater `#dc8a78`, flamingo `#dd7878`, pink `#ea76cb`, mauve `#8839ef`, red `#d20f39`, maroon `#e64553`, peach `#fe640b`, yellow `#df8e1d`, green `#40a02b`, teal `#179299`, sky `#04a5e5`, sapphire `#209fb5`, blue `#1e66f0`, lavender `#7287fd`

## gap-handling

- when a theme mapping is ambiguous or an application's colour slots do not map cleanly to Catppuccin semantic tokens, do not assume a mapping
- identify each unmapped slot explicitly and report them back to the caller before proceeding
- never silently skip a gap; always surface it
