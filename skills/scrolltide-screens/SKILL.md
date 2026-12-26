---
name: scrolltide-screens
description: "Use when building a dashboard, admin console or app screen (finance, commerce, health, people, projects, property, media) from a Scrolltide UI prompt (scrolltide.co/ui). Covers choosing a screen, data that adds up, loading and empty states, tables, charts and accessibility."
---

# Scrolltide UI screens

<https://www.scrolltide.co/ui> is a set of ready app screens: dashboards, finance, commerce, health, people, projects, property and media. Each one is a prompt for one complete screen with real data shapes, empty and loading states, and charts drawn by hand (no chart library needed).

## First check

- If the official `scrolltide-ui` skill is installed, use that skill first.
- If the Scrolltide MCP is connected, search with `search_library` ("sales dashboard", "finance console", "clinic dashboard") and open the single best match with `get_prompt`. One item per call; a daily limit applies.

## Working rules

1. Build the screen as the prompt says. Then wire the project's real data, or a clearly labelled seed dataset.
2. Numbers must add up:
   - totals equal the sum of the rows; shares add up to 100%;
   - use `Intl.NumberFormat` and `Intl.DateTimeFormat` with the user's locale;
   - show units and currency; use tabular numbers (`font-variant-numeric: tabular-nums`) for tables and metrics;
   - sample data is deterministic (seeded), not random on every render.
3. Every panel needs real states: loading, empty, error, one item, many items.
4. Tables: use a real `<table>` with `<th scope="col">`. Sortable headers are buttons. Add a caption or an `aria-label`. Do not fake a table with divs.
5. Charts: plain SVG with a title and description, readable axis labels, and a table or text summary as an alternative. Skip a chart library unless the project already has one.
6. Use the project's tokens for light and dark themes. Do not hard-code colours in a component. If the project has no tokens, scope them to the screen.
7. Keyboard: the sidebar, tabs, table sort and dialogs work with Tab, Enter, Escape and the arrow keys. The focus ring is visible. A dialog traps focus and returns it on close.
8. Keep motion quiet. Respect `prefers-reduced-motion: reduce`.

## Check

- `npm run build` and the linter pass.
- Contrast is at least 4.5:1 for text, and 3:1 for large text and graphics.
- At 1280 px, 768 px and 390 px wide: the page has no sideways scroll, numbers are not clipped, and the sidebar collapses cleanly.
- The screen makes sense to its real user (the café owner, the clinic clerk), not only as a showcase demo.
