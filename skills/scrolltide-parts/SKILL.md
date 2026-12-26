---
name: scrolltide-parts
description: "Use when building or improving one interactive UI component — a button, card, navigation, input, carousel, loader or slider — with Scrolltide's component prompts (scrolltide.co/components). Covers choosing the component, keeping it drop-in, accessibility states and motion rules."
---

# Scrolltide components

<https://www.scrolltide.co/components> holds interactive React components: buttons, cards, navigation, inputs, carousels, loaders and sliders. Each one is a prompt for one piece. Paste the prompt into Claude, Cursor or v0 and you get a self-contained component.

## First check

- If the official `scrolltide-components` skill is installed, use that skill. It carries tested patterns, a house style and a `componentcheck` script.
- If the Scrolltide MCP is connected, search with `search_library` ("card hover", "liquid button", "snap carousel", "glass tabs") and open the single best match with `get_prompt`. One item per call; a daily limit applies.

## Working from a component prompt

1. Name the one interaction in a sentence. Example: "a pricing card that tilts toward the cursor and lifts on hover".
2. Build it in the project's stack. Keep the component drop-in:
   - one class prefix or a CSS module, no global selectors;
   - it fills its parent and does not assume a page layout;
   - no new dependency unless the prompt needs it. If it adds one, tell the user.
3. Use the project's colour, radius and font tokens. If it has none, use the `realtime-colors` skill.
4. Put real HTML under any canvas: a real `<button>` or `<a>`, a real form field, a real list. Canvas and WebGL are decoration only.
5. Use springs or short transitions (about 150–450 ms). No long delays. Respect `prefers-reduced-motion: reduce`.

## States to test

- rest, hover (only on devices that can hover), press, focus-visible, drag (where it applies), disabled;
- keyboard: Tab reaches it, Enter or Space activates it, the focus ring is visible;
- phone: tap target at least 24 × 24 px (44 × 44 px is better), no sticky hover, no page zoom on double tap;
- reduced motion on;
- WebGL context loss on a canvas or WebGL component (show the fallback, not a blank box);
- no layout shift when it loads or when its state changes.

## Check

- `npm run build` passes. Run lint and the TypeScript check if the project has them.
- Try the component at 320–400 px wide and on desktop.
- If it adds a framework or a 3D engine, say so and ask before you keep it.
