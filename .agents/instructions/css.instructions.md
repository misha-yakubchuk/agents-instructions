---
description: "Use when writing CSS, creating or editing CSS Module files, or applying styles to React components. Covers CSS Modules usage, scoping, naming, variables, structure, and forbidden patterns."
applyTo: "**/*.{css,module.css,scss,module.scss}"
---

# CSS / Styling Rules

## Scoping

- Use **CSS Modules** for all component styles. File naming: `ComponentName.module.css`.
- Never write global class names that could collide across components. Exception: `:global()` syntax is allowed specifically to override styles of third-party library components (e.g. `antd`, `react-select`, `mui`) when there is no other way to target their internals.
- Alternatives (styled-components, Tailwind) are acceptable if already established in the project — do not mix approaches within the same project.

## Naming

- Use `camelCase` for all CSS Module class names: `.submitButton`, `.errorMessage`, `.isLoading`.
- Names must reflect **meaning and purpose**, not visual appearance. Use `.loading`, not `.bigYellowSpinnyThing`. Use `.errorText`, not `.redBoldText`.

## CSS Variables

- Prefer using existing CSS variables defined in the project when a property's value matches an existing variable.
- Do not duplicate color, spacing, or typography values — use CSS variables instead of hard-coded values.

```css
.page {
  background: var(--page-bg-secondary);
}
```

## CSS Structure

### Nested Pseudo-selectors

- Use nested pseudo-selectors with the `&` symbol.
- Apply nesting to pseudo-classes (`:hover`, `:focus`, `:active`) and pseudo-elements (`::before`, `::after`).
- Do not create separate top-level selectors for pseudo-classes or pseudo-elements.

```css
.navLink {
  color: #9b9b9b;
  transition: color 0.2s ease;

  &:hover {
    color: #f9f9f9;
  }

  &:focus {
    outline: 2px solid var(--color-primary);
  }
}
```

### Media Queries

- Place `@media` rules **immediately after the base styles of the same selector**, nested inside it.
- Do not collect media queries at the bottom of the file.

```css
.card {
  padding: 1rem;

  @media (--lg-down) {
    padding: 0.5rem;
  }
}
```

### Breakpoints

- Use custom media queries instead of raw pixel values.
- Find the available custom media query variables in the project's global CSS and use them.
- The following are example variable names only — actual names may differ per project: `--xl-down` (max-width ~1200px), `--lg-down` (max-width ~968px), `--md-down` (max-width ~640px).

```css
.container {
  padding: 60px;

  @media (--lg-down) {
    padding: 40px;
  }
}
```

> Custom media queries are processed by PostCSS (`postcss-custom-media` plugin) and compiled to standard media queries during build.

## Layout

- Prefer relative units (`rem`, `em`, `%`) over fixed `px` widths where possible.

## Forbidden Patterns

- Never use `!important`. If specificity is a problem, restructure the selectors.
