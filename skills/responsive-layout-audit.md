---
name: responsive-layout-audit
description: Forces the agent to audit and guarantee responsive layout integrity across all viewports. Detects horizontal overflow, clipped content, overlapping elements, broken grids/flex, squished media, and unreadable typography. Must run before finalizing any UI change.
---

# Responsive Layout Audit Skill

## Core Rule
Never assume a UI is responsive because it uses Tailwind classes. You MUST audit layout behavior across breakpoints and fix every break before finishing.

## Mandatory Viewport Matrix
Check and reason about all of these widths:
- `320px` (small mobile — highest break risk)
- `360px` / `390px` (standard mobile)
- `576px` (large mobile / small phablet)
- `768px` (tablet portrait)
- `1024px` (tablet landscape / small laptop)
- `1280px` / `1440px` (desktop)
- `1920px` (wide desktop)

## Mandatory Layout Checks
For every section/component, verify:

1. **Horizontal Overflow**
   - No `overflow-x` scroll on the page.
   - No fixed widths (`w-[600px]`, `min-w-[...]`) without `max-w-full`.
   - Long words, URLs, IDs, code snippets break/wrap (`break-words`, `overflow-wrap:anywhere`).

2. **Grid & Flex Collapse**
   - Multi-column grids collapse cleanly to 1 or 2 columns on mobile.
   - No orphaned narrow cards, no unequal stretched cards, no cramped buttons.
   - Flex rows wrap (`flex-wrap`) when items can't fit.

3. **Media & Video Integrity**
   - Landscape videos/images use `aspect-video` / proper aspect ratio + `object-fit: cover/contain`.
   - Never squished, stretched, or cropped to hide critical UI.
   - Mobile media is full-width/bleed; desktop media respects container max-width.
   - No tiny letterboxed video inside a narrow card.

4. **Text & Typography**
   - Headings scale down on 320–390px (responsive size / clamp); no clipped words.
   - Line length remains readable on wide screens (`max-w-prose` or container limits).
   - No text overlapping badges, buttons, or images.

5. **Navigation, Tabs & Controls**
   - Tabs/pills wrap or scroll horizontally cleanly without breaking layout.
   - Mobile menu/buttons fit; tap targets >= 44px.
   - No horizontal scrollbars inside tabs unless intentionally styled with snap.

6. **Spacing & Alignment**
   - Consistent padding scale (mobile `px-4`, desktop `px-8/12`).
   - Sections don't collapse into each other or leave huge dead gaps on mobile.
   - Sticky/absolute elements do not cover content or CTAs.

7. **Tables / Dense Data / Architecture Diagrams**
   - On mobile: either stack as cards, scroll inside a controlled container (`overflow-x-auto`), or simplify layout.
   - Never let wide diagrams force page-level horizontal scroll.

8. **Z-Index & Overlap**
   - Floating badges, LIVE pills, tooltips, and preview frames do not overlap important text/buttons on small screens.

## Mandatory Audit Process
Before declaring the task complete:
1. Static code scan for risky classes: fixed `w-`, `min-w-`, `absolute`, `overflow-hidden`, `whitespace-nowrap`, large `grid-cols-*`, fixed heights.
2. Check each section at `320px`, `768px`, `1024px`, `1440px`.
3. If browser/Playwright/dev server is available, verify actual rendered widths and report any `scrollWidth > clientWidth`.
4. Fix all detected breaks and re-verify.

## Output Contract
Provide a short **Responsive Audit Report**:
- Viewport checked
- Sections affected
- Break found (overflow / clip / overlap / squish)
- Exact fix applied
- Remaining risks (if any)

## Banned
- Saying "it is responsive" without checking the 320px / 768px / 1024px matrix.
- Using `overflow-hidden` to silently hide broken content.
- Fixed desktop widths that cause mobile horizontal scroll.
- Leaving wide videos/tables/diagrams uncontained on mobile.