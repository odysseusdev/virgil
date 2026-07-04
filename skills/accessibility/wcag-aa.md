---
description: WCAG AA accessibility rules for HTML/CSS/JS -- colour contrast, keyboard navigation, ARIA and semantic markup, and images and media.
---

# wcag aa accessibility

framework-agnostic rules for meeting WCAG 2.1 AA compliance in HTML, CSS, and JavaScript.

## colour-contrast

- use a minimum contrast ratio of 4.5:1 for normal text against its background
- use a minimum contrast ratio of 3:1 for large text (18pt regular or 14pt bold and above)
- use a minimum contrast ratio of 3:1 for UI components and graphical objects (icons, input borders, focus indicators)
- never rely on colour alone to convey meaning -- always pair colour with text, pattern, or icon
- ensure focus indicators meet the 3:1 contrast ratio against adjacent colours
- verify contrast in both light and dark modes if the UI supports theme switching

## keyboard-navigation

- make all interactive elements reachable and operable by keyboard using Tab and Shift+Tab
- ensure the tab order follows a logical sequence that matches the visual reading order
- never create keyboard traps -- users must always be able to move focus away from any component
- place a visible skip-link as the first focusable element on every page to bypass repeated navigation
- never apply `outline: none` or `outline: 0` without providing a clearly visible custom focus style as a replacement
- manage focus explicitly after dynamic content changes -- move focus to the new content when a modal opens, and return it to the trigger element when the modal closes
- apply the same focus management discipline to drawers, toasts, and any other component that inserts or removes content from the DOM

## aria-and-semantic-html

- prefer native semantic HTML elements over ARIA roles on generic elements -- use `<button>` not `<div role="button">`
- use landmark regions (`<main>`, `<nav>`, `<aside>`, `<header>`, `<footer>`) to structure every page
- associate every form input with a visible `<label>` via `for`/`id`, or provide `aria-label` or `aria-labelledby` when a visible label is not possible
- use `aria-live` regions to announce dynamic content updates (status messages, search results, notifications) to screen readers
- never apply `aria-hidden="true"` to an element that is focusable or contains focusable descendants
- set a `lang` attribute on the `<html>` element matching the primary language of the page
- do not use ARIA to override native semantics unless the native element cannot fulfil the role

## images-and-media

- provide descriptive `alt` text on all informative images that conveys the same information a sighted user would get
- use `alt=""` on decorative images so screen readers skip them entirely
- provide an extended text description for complex visuals such as charts, diagrams, and infographics -- either inline or via a linked page
- provide closed captions for all video content, including pre-recorded and live streams
- provide text transcripts for all audio-only content
- never use images of text to convey information unless the image is a logo or brand mark where the specific rendering is essential
