---
name: scrolltide-background
description: "Use when a page needs an animated or striking background or hero backdrop from Scrolltide's shader collection (scrolltide.co/shaders): gradients, aurora, liquid metal, ASCII, paper, particles, glass. Covers choosing one, using the MP4, still or React component form, keeping text readable, and adding a reduced-motion fallback."
---

# Scrolltide shader backgrounds

<https://www.scrolltide.co/shaders> is a library of animated WebGL backgrounds: gradients, aurora, liquid metal, ASCII, paper, particles, glass, dither and more. Each one comes in three forms: an MP4 loop, a still image, or a React component (one file, no dependencies, pauses when off screen).

## First check

- If the official `scrolltide-shaders` skill is installed, use that skill. It carries a house style, a GLSL library and a loop-seam check.
- If the Scrolltide MCP is connected, search the library with `search_library` ("aurora hero", "dark gradient backdrop", "paper texture") and open the single best match with `get_prompt`. One item per call; a daily limit applies.

## Choose the form

| Need | Use |
|------|-----|
| Fastest, works anywhere | MP4 loop in a background `<video>` with a still as `poster` |
| No motion, OG image, fallback | Still image |
| Live motion and colour control, small file | React component |

Pick a shader whose mood fits the brand. Calm and dark suits a restaurant. A warm, quiet gradient suits a café. Bold ASCII or metal suits a tech page. Avoid rainbow or "cyber" defaults on a local business site.

## Rules for a background that does not hurt the page

- Text over the background must stay readable. Put a scrim (a dark overlay), a gradient or a solid plate behind the headline. Aim for 4.5:1 contrast on body text and 3:1 on large text.
- Always give a still fallback: the `poster` on a video, or a still image shown under `prefers-reduced-motion: reduce`.
- Video: `autoplay muted loop playsinline preload="metadata"` plus a poster. Keep the loop short and compressed. Aim for under about 2 MB for a hero. Do not ship 4K video.
- Lazy-load a shader or video that is below the fold. Do not let it block the largest text or image on the page (LCP).
- Pause the motion when it is off screen. For a React component, keep the loop in `requestAnimationFrame` and cancel it on unmount.
- Keep the effect behind the content: `z-index`, `pointer-events: none`, and `aria-hidden="true"` on the decorative video or canvas.
- Test on a phone: motion is smooth, there is no horizontal scroll, and a full-screen canvas is not used when a video is enough.

## Check

- `npm run build` passes.
- Headline and body text pass contrast against the brightest and the darkest frame.
- With reduced motion on, the page shows the still and looks complete.
- The first screen is readable at 390 px wide.
