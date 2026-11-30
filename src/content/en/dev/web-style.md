---
title: Front Style
subtitle: What's used to style the interface
group: Frontend - Web
order: 5
summary: "What to use to style interface components?"
---

## Styling libraries

| Library                | Use                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Tailwind CSS**       | Utility-first framework: styles directly in the markup, without leaving the component                                      |
| **Tailwind Animation** | Animation utilities (keyframes, transitions) on top of Tailwind                                                          |
| **twekcn**             | Custom color theming for shadcn/ui                                                                                        |
| **CSS Modules**        | `.module.css` files with local scope: each class isolated per component, standard CSS with no runtime or dependencies      |

## CSS architecture

| Methodology    | Format                                          | Main use                                                    |
| -------------- | ----------------------------------------------- | ----------------------------------------------------------- |
| **BEM**        | `.block__element--modifier`                     | Naming convention: organize classes by component and its parts |
| **SUIT**       | `.Component-property--modifier`                 | Naming convention: stricter BEM variant with prefixes        |
| **Atomic CSS** | Utility classes (one class = one property)      | Approach: reusable, composable styles, the basis of Tailwind |

### BEM (Block Element Modifier)

The most widely used naming methodology. It splits CSS into self-contained blocks.

```css
/* Block: main component */
.card {
}

/* Element: inner parts of the block */
.card__title {
}
.card__image {
}
.card__body {
}

/* Modifier: variant of the block or element */
.card--featured {
}
.card__title--large {
}
```

### SUIT (Structure Use Animation Template)

A stricter variant of BEM with clear naming rules.

```css
/* Component */
.Card {
}
.Card-title {
}
.Card-image {
}

/* Utility */
.u-flex {
}
.u-text-center {
}

/* State */
.is-active {
}
.is-hidden {
}
```

### Atomic CSS

One style per class, combinable in the markup. The philosophy behind Tailwind.

```css
/* Each class does one thing */
.mt-4 {
  margin-top: 1rem;
}
.text-bold {
  font-weight: bold;
}
.bg-blue {
  background-color: blue;
}
```

## Component UI

| Lib            | You need...                                     |
| -------------- | ----------------------------------------------- |
| **shadcn/ui**  | Full styling control, code in your repo         |
| **radix/ui**   | Build primitives from scratch (no styles)       |
| **Mantine**    | All-inclusive: components + hooks, styled       |
| **HeadlessUI** | Headless logic only, to combine with Tailwind   |
| **HeroUI**     | Rapid prototyping with a good default look      |

## Modern CSS patterns

Frequently used media queries, without relying on JS to detect them.

- `prefers-color-scheme` — OS-level dark mode, no manual toggle.
- `orientation` — different layout for landscape/portrait (useful on mobile/tablet).
- `display-mode: fullscreen` — specific styles when the app runs as a fullscreen PWA.

## Recent additions

- **[gridlanes.webkit.org](https://gridlanes.webkit.org/)** — interactive WebKit demo on naming lines in CSS Grid: write rules and see in real time how the browser interprets them (`grid-template-columns: [start] 1fr [middle] 1fr [end]`).
