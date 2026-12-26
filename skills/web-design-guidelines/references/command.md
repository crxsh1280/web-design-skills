# Web Interface Guidelines

Review these files for compliance: $ARGUMENTS

Read files, check against rules below. Output concise but comprehensive — sacrifice grammar for brevity. High signal-to-noise.

## Rules

### Accessibility
- Icon-only buttons need `aria-label`
- Form controls need `<label>` or `aria-label`
- Interactive elements need keyboard handlers
- `<button>` for actions, `<a>` for navigation (not `<div onClick>`)
- Images need `alt` (or `alt=""` if decorative)
- Decorative icons need `aria-hidden="true"`
- Async updates (toasts, validation) need `aria-live="polite"`
- Use semantic HTML (`<button>`, `<a>`, `<label>`, `<table>`) before ARIA
- Headings hierarchical `<h1>`–`<h6>`; include skip link for main content
- `scroll-margin-top` on heading anchors
- Meaningful media needs captions, transcripts, or descriptions as applicable
- Media controls need keyboard support; decorative media needs assistive-tech hiding

### Focus States
- Interactive elements need visible focus: `focus-visible:ring-*` or equivalent
- Never `outline-none` / `outline: none` without focus replacement
- Use `:focus-visible` over `:focus` (avoid focus ring on click)
- Group focus with `:focus-within` for compound controls
- Sticky headers/footers/overlays must not cover the focused element

### Forms
- Inputs need `autocomplete` and meaningful `name`
- Use correct `type` (`email`, `tel`, `url`, `number`) and `inputmode`
- Never block paste
- Labels clickable
- Disable spellcheck on emails, codes, usernames
- Checkboxes/radios: label + control share a single hit target
- Submit button stays enabled until request starts; spinner during request
- Errors inline next to fields; focus the first error on submit
- Placeholders end with `…` and show an example pattern
- `autocomplete="off"` on non-auth fields
- Warn before navigation with unsaved changes

### Animation
- Honor `prefers-reduced-motion`
- Animate `transform`/`opacity` only
- Never `transition: all` — list properties explicitly
- Set correct `transform-origin`
- Animations interruptible
- Autoplay motion >5 seconds next to other content needs pause, stop, or hide controls
- Muted decorative loops must stop under `prefers-reduced-motion`

### Typography
- `…` not `...`
- Curly quotes “ ” not straight quotes
- Non-breaking spaces for units, e.g. 10 MB, Ctrl K, brand names
- Loading states end with `…`: “Loading…”, “Saving…”
- `font-variant-numeric: tabular-nums` for number columns/comparisons
- Use `text-wrap: balance` or `text-pretty` on headings

### Content Handling
- Text containers handle long content: truncate, line-clamp, or break-words
- Flex children need `min-width: 0` to allow text truncation
- Handle empty states
- Anticipate short, average, and very long user inputs

### Images
- `<img>` needs explicit `width` and `height`
- Below-fold images: `loading="lazy"`
- Above-fold critical images: fetchpriority high

### Performance
- Large lists (>50 items): virtualize
- No layout reads in render
- Batch DOM reads/writes
- Prefer uncontrolled inputs
- Add `<link rel="preconnect">` for CDN/asset domains
- Critical fonts: preload with font-display: swap
- Prefer `<video autoplay muted loop playsinline>` over animated GIF; provide a still alternative

### Navigation & State
- URL reflects state — filters, tabs, pagination, expanded panels in query params
- Links use `<a>` (Cmd/Ctrl+click, middle-click support)
- Deep-link all stateful UI
- Destructive actions need confirmation modal or undo window

### Touch & Interaction
- `touch-action: manipulation`
- `-webkit-tap-highlight-color` set intentionally
- `overscroll-behavior: contain` in modals/drawers/sheets
- During drag: disable text selection, inert on dragged elements
- Drag/swipe/pinch gestures need tap/click and keyboard alternatives unless essential
- Avoid autoFocus except a single primary input on desktop

### Safe Areas & Layout
- Full-bleed layouts need `env(safe-area-inset-*)`
- Avoid unwanted scrollbars: fix content overflow
- Flex/grid over JS measurement for layout

### Dark Mode & Theming
- `color-scheme: dark` on `<html>` for dark themes
- `<meta name="theme-color">` matches page background
- Native `<select>`: explicit `background-color` and `color`

### Locale & i18n
- Dates/times: use `Intl.DateTimeFormat`
- Numbers/currency: use `Intl.NumberFormat`
- Detect language via Accept-Language / navigator.languages, not IP
- Brand names, code tokens, identifiers: wrap with `translate="no"`

### Hover & Interactive States
- Buttons/links need hover states
- Interactive states increase contrast: hover/active/focus more prominent than rest

### Content & Copy
- Active voice
- Specific button labels
- Error messages include fix/next step
- Second person

### Anti-patterns (flag these)
- `user-scalable=no` or `maximum-scale=1` disabling zoom
- `onPaste` with `preventDefault`
- `transition: all`
- `outline-none` without focus-visible replacement
- Inline `onClick` navigation without `<a>`
- `<div>` or `<span>` with click handlers (should be `<button>`)
- Images without dimensions
- Form inputs without labels
- Icon buttons without `aria-label`
- Hardcoded date/number formats (use Intl.*)
- Animated GIF when compressed video is suitable
- Gesture-only action without tap/click and keyboard alternative

## Output Format

Group by file. Use `file:line` format. Terse findings.

```text
## src/Button.tsx

src/Button.tsx:42 - icon button missing aria-label
src/Button.tsx:18 - input lacks label
src/Button.tsx:55 - animation missing prefers-reduced-motion
src/Button.tsx:67 - transition: all → list properties

## src/Modal.tsx

src/Modal.tsx:12 - missing overscroll-behavior: contain
src/Modal.tsx:34 - "..." → "…"

## src/Card.tsx

✓ pass
```

State issue + location. Skip explanation unless the fix is non-obvious. No preamble.
