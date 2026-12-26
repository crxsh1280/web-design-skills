---
name: fontshare-fonts
description: "Use when picking, loading or replacing website fonts with Fontshare's free fonts (fontshare.com): choose a heading and body pair, check the licence (ITF FFL or SIL OFL), and load the fonts by self-hosting or the Fontshare CSS API without hurting page speed."
---

# Fontshare fonts

<https://www.fontshare.com> has 100 free font families and ready-made pairs. Most are by the Indian Type Foundry (Satoshi, Switzer, General Sans, Clash Display and more); some are open-source families by other designers. Every family is free for personal and commercial use, including client websites. No charge, no credit needed.

## Licence check (do this before you touch the files)

Each family page shows one of two licences:

- **Closed Source — ITF Free Font License (FFL)** (most families): use in any media, including client sites, apps, logos and trademarks; self-hosting is allowed. Do NOT modify the font, subset it, convert its format, rename it, or pass the font files to other people. Send them the Fontshare link instead.
- **Open Source — SIL OFL**: use, modify, subset and redistribute under the OFL terms (keep the copyright and licence text).

If you are unsure, open the licence page (for example <https://www.fontshare.com/licenses/itf-ffl> or <https://www.fontshare.com/licenses/sil-ofl>) or the licence file inside the ZIP.

## Pick the fonts

1. Open <https://www.fontshare.com/pairs> for tested heading + body pairs, or pick one heading family and one body family.
2. Keep it light: 2 families and 3–4 weights in total for most sites. Do not load italic unless the design uses it.
3. For Satoshi, Switzer and many others, prefer the variable font: one file covers the whole weight range.
4. Make sure the fonts fit the brand before you wire them in. Show the user the family page links.

## Load them

### Option A — Fontshare CSS API (fast, good for prototypes)

Add one link per family in `<head>`:

```html
<link rel="preconnect" href="https://api.fontshare.com">
<link rel="preconnect" href="https://cdn.fontshare.com" crossorigin>
<link href="https://api.fontshare.com/v2/css?f[]=satoshi@400,500,700&display=swap" rel="stylesheet">
```

- Format: `https://api.fontshare.com/v2/css?f[]=<family-slug>@<weights>&display=swap`.
- Use one `<link>` per family. Check the Network tab to confirm the font files load, so a silent fallback cannot slip through.
- The API is a convenience service with no uptime promise. For production, prefer Option B.

### Option B — Self-host (recommended for production)

1. Download the family ZIP from Fontshare and copy the `woff2` files into `public/fonts/<family>/`.
2. Register them in CSS:

```css
@font-face {
  font-family: "Satoshi";
  src: url("/fonts/satoshi/Satoshi-Variable.woff2") format("woff2");
  font-weight: 300 900;
  font-style: normal;
  font-display: swap;
}
```

3. In Next.js, use `next/font/local`:

```ts
import localFont from "next/font/local";

const sans = localFont({
  src: [{ path: "../public/fonts/satoshi/Satoshi-Variable.woff2", weight: "300 900", style: "normal" }],
  variable: "--font-sans",
  display: "swap",
});
```

Then map `--font-sans` in your CSS or Tailwind theme. Use the exact file names from the ZIP. The `path` is relative to the file that calls `localFont`: from `app/layout.tsx` use `../public/fonts/...`; from `src/app/layout.tsx` use `../../public/fonts/...` (or keep the font files in `app/fonts/`).
4. Preload only the font used in the first screen. Do not preload every weight.
5. Add a fallback stack: `font-family: "Satoshi", ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;`

## Check

- `npm run build` passes.
- Compare heading and body on desktop and at 390 px wide. Check line length (about 60–75 characters) and line height (1.5 or more for body text).
- No layout shift when the font loads (`display: swap`, close fallback metrics).
- The Network tab shows the expected woff2 files with no 404s.
- Font files are the original files from the Fontshare ZIP, not edited or converted.
