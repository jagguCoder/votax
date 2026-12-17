---
name: consistency-design-system
description: Enforces site-wide visual and behavioral consistency across every page and shared component. Bans one-page patching, inconsistent button widths on mobile, mismatched section spacing, container drift, card style drift, and typography differences. Must audit and unify Home, Work, case studies, Header, Footer, and global CSS.
---

# Site-Wide Consistency & Design System Skill

## Core Rule
A website is ONE product, not separate pages. Never fix or design a single page in isolation. Every change must be checked against Home, Work, case studies, Header, Footer, and shared components.

## Mandatory First Step: Site-Wide Audit
Before editing UI, audit:
1. All pages/routes (Home, Work, each case study, About, Contact).
2. Shared components (Header, Nav, Footer, CTA bands, Cards, Buttons).
3. Global CSS / Tailwind tokens.

Find drift in:
- Button width, height, padding, radius, font weight, mobile behavior.
- Primary vs secondary CTA hierarchy.
- Container max-width and horizontal padding.
- Section vertical spacing.
- Card radius, border, shadow, background.
- Heading sizes/weights/line-height.
- Accent color usage and opacity.
- Nav/header height, sticky behavior, mobile menu.
- Footer layout and link behavior.

## Mandatory Mobile Button Rule
This is non-negotiable:
- On mobile (<640px), primary and secondary CTA buttons inside hero/CTA bands and stacked forms must be full width: `w-full`.
- On `sm:` and above, they return to auto/inline width: `sm:w-auto`.
- Do NOT leave a primary CTA at arbitrary partial width, content width, or fixed pixel width on mobile.
- Icon-only buttons must remain 44x44px minimum, but labeled CTAs must stack cleanly full-width.
- Tabs/pills are excluded; they stay content-width or scrollable.

## Shared Button System
Use only centralized classes/components:
- `.btn-primary`
- `.btn-secondary`
- `.btn-ghost` (if needed)

Each must define:
- consistent min-height (>= 44px)
- consistent horizontal padding
- consistent radius
- consistent font size/weight
- consistent hover/focus-visible/active/disabled states
- consistent mobile width behavior

If inline button classes exist across pages, extract or normalize them into the shared system.

## Cross-Page Consistency Rules
1. Every page uses the same container width and padding scale.
2. Every major section uses the same vertical spacing rhythm.
3. Every CTA band uses the same button stacking behavior and mobile width.
4. Every card uses the same radius, border, shadow, and internal padding scale.
5. Every page uses the same heading scale and muted-text treatment.
6. Header and Footer must render identically across all routes.
7. No page gets a "special" one-off button or card style without being promoted to the design system.

## Banned Anti-Patterns
- Fixing only one page while leaving Home/other pages inconsistent.
- Primary CTA not full-width on mobile.
- Different button heights/radii across pages.
- Container width drift between pages.
- Different section spacing per page without reason.
- Inline one-off styles duplicating shared component logic.
- Claiming consistency without listing all audited files/routes.

## Mandatory Output Contract
Before coding:
- List all pages/components audited.
- List every inconsistency found (especially mobile CTA width issues).
- State the unified rule/component that will replace them.

After coding:
- Provide a **Site-Wide Consistency Report**:
  - Routes checked
  - Shared components updated
  - Drift fixed (buttons, spacing, containers, cards, nav, footer)
  - Mobile CTA width confirmation per page
  - Build result
  - Any remaining exceptions