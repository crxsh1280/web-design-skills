---
name: realtime-colors
description: "Use when choosing, checking or fixing a website's color palette and font pairing with realtimecolors.com — before a new build, a redesign, or when colors feel off or fail contrast. Produces five color roles, a shareable preview link, contrast checks and CSS or Tailwind token values."
---

# Realtime Colors

<https://www.realtimecolors.com> shows a palette and a font pairing on a sample website before you build. It checks contrast, has light and dark themes, and exports CSS, Tailwind, SCSS and presets for shadcn, DaisyUI, Bootstrap and more. It is free. Nothing is saved on a server: the whole palette lives in the URL.

## When to use

- The user has no brand colors, or wants to try new ones.
- The user wants to pair a heading font with a body font.
- You need WCAG contrast checks for text on the chosen background.
- A client wants to see how their colors would look on a real page.

## Steps

1. Decide in one line: brand colors (if any), mood (3 words), and light or dark default.
2. Set five roles in this order (it is the order the URL uses): text, background, primary, secondary, accent.
   - Start with 2 neutrals: text and background.
   - Primary = main buttons and key sections. Secondary = quieter buttons and cards. Accent = highlights, links, small details.
   - 3 colors is fine. Stay under 6. Follow 60-30-10: the neutral dominates, the secondary supports, the accent only punctuates.
3. Build a share link and give it to the user:

   `https://realtimecolors.com/?colors=TEXT-BG-PRIMARY-SECONDARY-ACCENT&fonts=Headings-Body`

   Use 6-digit hex values without `#`. Example:
   <https://realtimecolors.com/?colors=1c1c1c-f7f4ee-1f5c4d-d9e6df-c2410c&fonts=Manrope-Inter>

   Font names must be on Google Fonts or installed on the device. Inside the tool: Ctrl/⌘+S copies the share link, Ctrl/⌘+E opens Export, Alt+T (Option+T on a Mac) flips light and dark.
4. Check contrast. WCAG AA needs 4.5:1 for body text and 3:1 for large text (24 px and up, or 18.6 px bold). In the tool: red = fails AA, yellow = passes AA for large text only, green = passes AA and AAA. Open the link if you have a browser. If not, compute the ratios from the hex values with a small script and report them.
5. Fonts: pick a heading font and a body font. For a small business site, one family with 2–3 weights, plus a second family if it helps, is enough. Type scales from 1.125 to 1.333 fit most sites. For Fontshare fonts, use the `fontshare-fonts` skill.
6. Export tokens: press Export and pick CSS (`:root` variables), Tailwind, or SCSS, in HEX, OKLCH or another format. Prefer OKLCH for new design tokens. Put the values into the project's token file. Never hard-code hex values in components.
7. Verify: test text, buttons, links, disabled states and borders in light and dark. Fix any pair below 4.5:1 for body text, or below 3:1 for large text.

## Output to show the user

- The five roles with hex values.
- The share URL, so they can tweak it on a phone.
- The contrast ratio for text on background, and for button text on primary.
- The CSS or Tailwind token block you wrote.

## Rules

- If the client has brand colors, keep them. Change lightness for contrast; do not invent new hues.
- Never use color alone to mean something (errors, success, links). Add text or an icon.
- Do not add more than 6 colors to a site without a clear reason.

More docs: <https://www.realtimecolors.com/docs/contrast-checker>, <https://www.realtimecolors.com/docs/exporting>, <https://www.realtimecolors.com/docs/sharing>.
