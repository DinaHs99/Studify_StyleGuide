# Studify -- CSS Style Guide

[https://studify-styleguide.netlify.app/]

---

## Project Name
**Studify**

A CSS Style Guide and component library created for the semester project.

---

## Team Members
- **Dina Alhusaini** - fhs50841@fh-salzburg.ac.at
- **Alex Kechter** - akechter.incoming@fh-salzburg.ac.at


---

## Repository Structure

```
├── index.html            # Style guide page
├── css/
│   ├── reset.css         # CSS reset
│   ├── variables.css     # Design tokens
│   ├── style.css         # Global & layout styles
│   └── components.css   # UI components
├── assets/
│   └── images/
└── README.md
```

---

## CSS File Structure & Rules

We use **structured CSS files** to separate responsibilities and keep the codebase clean and scalable.

### reset.css
- Removes browser inconsistencies
- Keeps accessibility defaults intact
- Provides a clean base for all components

### variables.css
- All **design tokens** defined using CSS Custom Properties
- Colors, typography, spacing, radii, shadows, transitions

### style.css
- Global styles
- Typography rules
- Layout (sidebar, content area)

### components.css
- Reusable UI components
- Buttons, links, forms, cards, figures
- Project-specific components

### Formatting Rules
- Indentation: **2 spaces**
- One declaration per line
- Logical grouping of rules
- No inline styles
- Valid HTML & CSS only

---

## Design Tokens

- **Typography:**
  - Base font size: `16px`
  - UI Font: Quicksand
  - Logo Font: Vibes

- **Color system:**
  - Neutral scale
  - Primary & Accent colors
  - Semantic tokens (text, surface, error, border)

- **Spacing scale:**
  - `--space-xs`
  - `--space-s`
  - `--space-m`
  - `--space-l`

---

## Component Library

The style guide includes the following components:

- Links (default, hover, active, visited, focus)
- Buttons (primary, secondary, disabled, focus)
- Form inputs (input, textarea, select)
- Card component (Flexbox-based)
- Figure component using the `:has()` selector
- Project-specific component (To-Do item)

---

## CSS Methodology

We use a **hybrid CSS methodology**:

### BEM (Block–Element–Modifier)
- Example: `.card`, `.figure figure--a`, `.btn--primary`
- Improves readability and scalability

### Utility Classes
- Used sparingly for spacing and reuse
- Keeps components consistent

**Why this approach?**
- Prevents selector conflicts
- Easy collaboration in a team
- Scales well for future development

References:
- https://getbem.com/

---

## Tooling

- **GitLab** — version control
- **Netlify** — static site hosting
- **Prettier** — formatting HTML & CSS
- **Stylelint** — CSS linting

---

## Accessibility

The style guide follows **WCAG 2.1 AA** principles:

- Semantic HTML
- Correct heading hierarchy
- Visible focus states
- Sufficient color contrast
- Keyboard-accessible components

The site achieves a **Lighthouse Accessibility score of 99**.

---

## Submission Information

- **Git repository:** https://gitlab.mediacube.at/fhs50841/studify_styleguide.git
- **Live site:** https://studify-styleguide.netlify.app/

