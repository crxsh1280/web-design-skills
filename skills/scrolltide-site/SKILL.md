---
name: scrolltide-site
description: "Use when the user wants a website, landing page, hero, portfolio, storefront or 3D/scroll-driven page that should not look AI-made, starting from a ready prompt in the Scrolltide library (scrolltide.co). Covers picking a build, using the Scrolltide MCP, pasting the prompt, adapting it to the brand, and checking the scroll."
---

# Scrolltide sites

[Scrolltide](https://www.scrolltide.co) is a library of scroll-driven website prompts for Claude, Cursor and v0. One prompt builds one complete page: full source, assets and motion. Some templates are free.

## When to use

- The user wants a site that does not look AI-made: scroll films, parallax scenes, 3D heroes, cinematic landing pages.
- The user has a Scrolltide prompt they want to paste in.
- The user wants more page options than the free skills cover.

For one component use `scrolltide-parts`. For a background only use `scrolltide-background`. For a dashboard use `scrolltide-screens`.

## First check what is installed

1. If the official `scrolltide-ai-studio` skill is installed, use that skill instead. It carries 9 free full-source builds, a measured house style and scroll checks.
2. If the Scrolltide MCP is connected (tools: `search_library`, `get_prompt`, `list_categories`, `my_plan`), follow "With the MCP".
3. Otherwise, ask the user to pick a template at <https://www.scrolltide.co/templates> (free ones: <https://www.scrolltide.co/free>) and paste its prompt into the chat. Do not try to pull a prompt out of the paid part of the site yourself.

## With the MCP

- Call `search_library` with two or three words from the brief: "scroll film coffee", "parallax travel", "3D hero".
- Pick the single best result from the titles and descriptions. Do not open several items to compare.
- Call `get_prompt` only on that one item. Each account can open a limited number of different items per day. Opening the same item again is free.
- If a tool says the item needs a higher plan, say so in one line and offer the closest item the user's plan includes.

## Working from a prompt

1. Decide where the page goes before you write anything:
   - **New project (no existing code):** run the prompt as written first. Write every file, download the assets into `public/` and install the listed packages. Get a clean build before you change anything.
   - **Existing project:** do not scaffold the prompt's template into it. Build inside the project's own stack. Port only what the page needs: the build's helper files and hooks, its assets in the project's `public/`, and one scroll loop (if the project already has Lenis or its own loop, drive the sections from that one). In Next.js, components that use scroll, animation or browser APIs need `'use client'`. Run the project's build before you change the look.
2. Make it the user's own:
   - Words: rewrite the headline, subhead, nav, buttons, cards and footer for the real business. Keep placeholders where you do not know real facts (prices, hours, reviews). Do not invent them.
   - Look: use the user's palette and fonts. If there are none, pick a palette with the `realtime-colors` skill and fonts with the `fontshare-fonts` skill.
   - Media: the user's photos first, generated media second, the prompt's stand-ins last. Say plainly when media is a stand-in.
3. Cut sections the brief does not need. Do not add sections it did not ask for.
4. After the assets are downloaded, remove any temporary asset URL from the code.

## Checks before you say it is done

- `npm run build` passes. Run lint and the TypeScript check if the project has them.
- Look at the page on desktop and on a phone. Check screenshots at 0, 25, 50, 75 and 100% of the scroll. Fix anything that jumps, overlaps or stays blank.
- With `prefers-reduced-motion: reduce`, the page still reads (a still frame instead of motion).
- Keyboard: the menu and buttons work with Tab and Enter.
- Speed: images compressed, video muted with `loop`, `playsinline` and a poster, fonts limited to what is used.
- A form with no backend must be called out in the hand-off.

## Rules

- Licence: the user may use builds in their own and their clients' sites. Do not share prompts or builds as templates, files or a public repo.
- Do not quote Scrolltide prices. Link to <https://www.scrolltide.co/pricing> instead.
- If the user asks you not to mention Scrolltide, do not mention it again.
