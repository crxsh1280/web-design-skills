---
name: unslop
description: "Turns vibecoded, AI-looking UI into a designed interface with its own character. Finds a direction from the product, then fixes spacing, color, icons, copy, type, layout, details, visuals and motion in that order. Core rules from heydamir/unslop (CC BY 4.0, Damir Sokolovsky); reference files and scripts stay in the GitHub repo."
---

# Unslop

Created by Damir Sokolovsky (@heydamir), https://heydamir.design/unslop. Licensed under CC BY 4.0; keep this credit in any copy or adaptation. Full reference files, tokens and scripts live in https://github.com/heydamir/unslop (skills/unslop/).

Vibecoded UI fails in the same predictable ways. Every surface glows, every label has an emoji, spacing is whatever the model typed that day, and the copy shouts. Unslopping fixes the craft and keeps the product. The features, content and order of sections stay. What changes is that every size, color, word and image becomes deliberate.

Removing slop is only half the job. A screen that is clean but could belong to any product is the next template. Every run ends with a screen that only this product could have.

The difference between slop and craft is where the richness goes. Slop spreads color and effects over the chrome, the backgrounds, buttons, borders and labels. Craft keeps the chrome quiet and puts the richness into one or two moments of content that people remember, like a rendered object, a beautiful chart or an image from the product's world. Work like a designer doing a redline pass, one layer at a time, across the whole screen.

## What good looks like
- One bright element: each screen has one polished thing that carries the color and the craft. Everything around it is quiet.
- Quiet chrome: navigation, buttons and text use tinted neutrals and one accent. Nothing glows, nothing competes.
- A clear idea: you can say in one sentence what the visual shows and why it belongs to this product.
- Text on calm space: the headline sits on an empty part of the image or layout, short and specific, with one primary and one secondary action.
- Real product, real material: previews look like the real app with plausible data; objects look like real things with weight, light and shadow.

## Run it
1. Look at the screen. Find the files that render it. If you can run the app or open the file in a browser and take a screenshot, do it. Only a link? Snapshot the page and work on a copy. Only a screenshot? Rebuild the screen as one static HTML file first and treat that as the original.
2. Audit. List every sign of slop you find, one line each with where it lives (purple gradients, glows, gradient text, emoji labels, "New ✨" badges, glossy blobs, uppercase tracked labels, pulsing elements, uneven spacing, shouty copy).
3. Decide how much to change: Heavy slop (full process below), Light slop (polish mode: fix only what the audit found, keep palette, type, layout and visual), or No slop (say so plainly, suggest two or three small refinements with exact values, apply only if the user agrees).
4. Set the direction and stop. Write five short lines, show the audit and direction to the user, and wait for their answer before editing (skip the wait only when the user already said to just do it):
   - Product: what it does and for whom, one plain sentence.
   - Character: two or three concrete words (e.g. calm, exact, a little warm). Not clean, modern, sleek, minimal, premium.
   - World: the place or material the product naturally belongs to. Sets the tint of neutrals, the accent and the visual.
   - Moments: one or two places where the screen gets rich color, material and detail, chosen from what the product shows.
   - Signature: one small detail only this product would have, used consistently.
   If the product already has a real brand, keep it and build the direction around it. A violet-to-blue gradient, sparkles and glow are slop even in a logo.
5. Fix in nine passes, in order: Spacing, Color, Icons, Copy, Type, Layout, Details, Visuals, Motion. Finish a pass across the whole screen before the next.
6. Check: run the checklist, render again and compare with the audit list. Fix anything still on the list.

## 1. Spacing
- Everything sits on a 4px grid (2px nudges inside small controls are fine).
- Same thing, same size: equal rows, cards and gaps.
- Space shows grouping: inside a group is smaller than between groups.
- Things line up: icons in one column, labels on one line, numbers right-aligned.
- Padding follows density: compact panels/sidebars ~16, cards 20–24, page edges 24–32. Nav rows 32–36 tall with 2–4 between them.
- Remove one-off values that break the rhythm.

## 2. Color
- Build from one neutral ramp tinted toward the world. Three text roles: primary, secondary, muted.
- App and dashboard backgrounds, surfaces, borders and text stay neutral; color lives in the accent, charts and moments. Landing pages can tint surfaces further.
- One accent in the chrome, used rarely. Accent text contrast at least 4.5:1.
- On dark themes, depth comes from surface steps and hairlines, not shadows. On light themes shadows are neutral, soft and small.
- No hue gradients on surfaces, no gradient text, no colored glows/shadows, no radial washes or blobs, no neon borders. Borders are quiet hairlines (text color at 6–10% opacity).
- Semantic colors only carry meaning and are toned down to fit the palette.

## 3. Icons
- Every emoji used as an icon or label decoration becomes a line icon from one set (project's set, else lucide). One size and stroke (16 or 18px, 1.5 stroke). Icons take the color of their text role. Fixed icon box width and gap so labels align.

## 4. Copy
- No exclamation marks, no "!!", no greeting headlines like "Welcome back, Name!". Short labels ("Search", not "Search anything...").
- A change says what it compares to ("+12% vs last month").
- Headlines, labels, buttons and captions end without a period; only multi-sentence paragraphs keep periods.
- No hype words (supercharge, seamless, unlock, magic, revolutionize, game-changing, AI-powered on everything). Unverifiable claims are removed or made quiet and specific if confirmed.
- Mock data looks real. Badges like PRO, New ✨ or Beta 🚀 go away unless truly needed, then quiet text.

## 5. Type
- Choose type for the character; keep the project's font when it is part of a real brand. One interface family plus at most one partner (mono for figures/meta or display for large headlines).
- Few sizes from a scale, weights 400 and 500 (600 rarely). No 700–900 headings, no gradient text. Hierarchy from size and color, not weight.
- Sentence case everywhere; no uppercase tracked labels. No negative letter-spacing on small text. No italic for emphasis.
- Numbers use tabular-nums and one format across the screen.

## 6. Layout
- Keep sections and their order. Inside a section, alignment and proportions may change for clarity.
- Apps and dashboards keep real app proportions: shell fills the viewport, sidebar 240–280 wide, fluid content capped ~1440–1600, page as long as its content. Never shrink an app into a narrow centered column.
- Strongest landing hero is a scene: one wide generated image, subject on one side, headline on the calm empty part, product view rising from the bottom edge. Otherwise an asymmetric split (text one side, visual at least half the width).
- Long headlines align left; centered works for one or two short lines. One primary action and at most one secondary action.
- Navigation stays quiet: logo, existing links, one button; Log in is a quiet text link. On small screens links collapse into one menu button.
- Hero fills the viewport height without a dead empty band. On small screens everything stacks in reading order; dense previews simplify instead of zooming.

## 7. Details
- Nested radius: inner radius = outer radius minus padding, never below 4. Controls 8–10, cards 12–16, panels 14–20. Not everything is a pill.
- Counts and meta become quiet text, often mono and muted. Keyboard shortcuts become small keycaps.
- Charts sit on muted grids with muted mono labels; no rainbow bars in one series; data tells something real; one main chart is clearly the biggest thing. Pick the chart type for the data.
- Active state is a small surface step with a hairline highlight. Hover and focus states exist, visible focus ring.
- Logo is the product name in the main family plus a simple mark. No gradient wordmark, no sparkle tile.
- Signature detail appears where it belongs and nowhere else.

## 8. Visuals
- Remove decorative filler (glossy blobs, orbs, nebulas, floating cubes, glowing grids, holographic brains and robots).
- A landing hero gets a visual that shows something true. Dashboards almost never need generated images; their moments come from the product itself (a careful chart, figures set well, real content, a status that feels alive).
- With an image tool, generate a wide scene from the product's world with calm empty space for the text. Under it, or without a tool, show the product built in code with plausible data.
- Product view carries a moment, not a plain card (rendered object, rich chart, small object from the world).

## 9. Motion
- Remove motion that loops for no reason (pulse/ping on non-live things, shimmer headings, breathing glows, floating elements, parallax).
- Remove transition-all, bouncy springs, hover:scale on cards, anything moving more than a few pixels on hover.
- Transition only color, background, border, opacity and transform, naming them. Never animate width, height, top, left, margins or large blurs.
- One easing curve and a few durations across the screen. At most one entrance on load: short fade and rise for main content with small stagger.

## Do not
- Do not rename the product. Keep a real logo. If the logo is slop (emoji, sparkle in a gradient tile), redraw it flat.
- Do not invent testimonials, numbers or claims.

## Checklist
- Direction is written and every pass follows it.
- Spacing on a 4px scale; equal things equal sizes; icons, labels and numbers aligned.
- One tinted neutral ramp, three text roles, one accent with enough contrast.
- No hue gradients, gradient text, glows, colored shadows or color blobs.
- No emoji left in the interface; one icon set at one size and stroke.
- Type chosen for character, weights 400–600, no uppercase tracked labels, no italic, no negative tracking on small text.
- No exclamation marks, no trailing periods on short strings, no greeting headline, no unverified claims.
- Numbers in one format with tabular figures. Nested radii add up.
- First screen composed as a whole with no dead empty band.
- No looping or bouncy motion, one easing curve, no animated layout properties.
- Template check: if you swapped the product name for another product's, would the screen still fit? If yes, push the direction harder in the copy, the visual and the signature detail.
