---
name: design-taste-frontend
description: "Taste Skill (tasteskill 2.5) anti-slop frontend skill: build professional company websites at the level of figma.com and x.ai with plain copy, one design system, one section per screen, equal edges, real photographs and real product UI, dealt moments, quiet micro-interactions, and a browser checker and finish gate. Core rules from Leonxlnx/taste-skill (MIT). Full kit with scripts and references lives in the GitHub repo."
---

# tasteskill 2.5

From Leonxlnx/taste-skill (MIT). This is the core rule set. The full kit (assets/, scripts/, references/, starter.html, system.css, layout dealers, browser checkers, finish gate) is in https://github.com/Leonxlnx/taste-skill (skills/taste-skill/). Install with `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"` to get the scripts and references.

Build the website a good company would ship: it says plainly what is sold, shows the real thing on every screen, and looks made for this client, not from a template and not like an art piece. figma.com and x.ai are the bar.

## House rules (these win over everything else)

1. No caption or description under any image, render or visual. Licence credits go in one footer line.
2. Every visual renders, never an empty ground, at 1440, 1024, 768 and 390.
3. One section per screen: the hero alone on the first screen, every section exactly one or two screens tall at 1440x900, no second section heading peeking in. Exception: a live photo-chapters section, three or four screens.
4. Equal left and right content edges.
5. Hover micro-animations: a linked card lifts 2px, a photo zooms 1.02–1.03 inside its frame, buttons step on hover and press on click, underlines draw, card loops cycle in 2.5–4 s and restart on hover. No tilt, carousels or timed tabs. Every hero enters once on load, and every page carries one dealt moment, two on a long page.
6. More and better real photographs where they fit; nicer backgrounds; better heroes, layouts and fonts.
7. Real full-colour icons (a known product's real icon, never a drawn one); small diagram visuals in cards.
8. Creative moments are part of the skill, but shader effects and scenes only where the trade has a technical subject (tech, AI, developer tools, gaming, fintech, hardware), never on a local cafe, bakery, guesthouse or shop: those get photographs.
9. Addresses: street and district only (no house number, postcode or coordinates); no register or VAT numbers; no phone in a real format; contacts on .example.

## 1. The kind of business decides everything

Write the kind on the plan's first line and declare it on the page: `<html data-type>`, `<meta name="page-type">`, `<meta name="site-kind">`; a place adds `<meta name="page-kind" content="place">`.

| Brief | page type | site-kind | kind |
|---|---|---|---|
| App, SaaS, AI, developer tool, fintech or banking app, a studio selling its own software | software | software | software |
| A game, a studio launching its game | software | gaming | gaming |
| Hardware or a tech device (drone, robot arm, keyboard) | product | tech | tech |
| Any other physical product or brand (chair, bike, coffee beans) | product | other | product |
| People are hired: clinic, law firm, agency, creative studio, trade | service | other | service |
| People come to it: cafe, bar, bakery, restaurant, guesthouse, small hotel, shop, florist, bike shop, gym, local studio | place | other | place |

A maker that also opens its door or teaches is a place; its web shop becomes the goods section. "Tech" means software, gaming or tech site-kind; "other" is everything else. Effects, scenes, loops, counts, CSS grounds, dark pages and dark heroes are tech only. An other page is photographs, flat colour, type, real icons, the hero's entrance, its dealt moment (photo- or type-led) and the hover layer.

## 2. The page plan by kind

- Place (cafe, bakery, guesthouse, shop): photographs lead. 12 to 20 on the full page, 8 to 12 compact, under 8 frames a 3-screen short page. No client photographs: draft path and a live search, then count. Hero is a photograph whenever a frame fits (a remote place: its region's landscape); the visit block on screen two, the offer, the place, orders or booking. Variety without effects: the offer and the place deal different compositions, never two sections round one picture; one type moment (address or name set large); one main action a screen; list text 16px. Flat grounds, square photographs, one button style, the phone bar; no effect, ground, loop, fragment, diagram or tab.
- Product and service (site-kind other): photographs lead. The product, the people, the rooms, the work; two or more a screen on a product page. Real icons for tools a studio uses; one still diagram at most; flat grounds and one brand band. No shader effect, print, grain, gradient, scene or loop. A physical product with no photographs is shown in stand-in photographs of the same kind of thing, each listed in the report; a render only when the brief asks for 3D or a render; never a drawing, mood stock or set of props.
- Every product page: the product big where it stands whole (most of its frame or on the ground at anchor scale), never mid-size in a grey rounded panel on a grey ground; a different picture each section, never one view twice; every headline promise pictured; dealt compositions, no structure twice, one contrasting ground; the swatch changes the picture, every colour shown once; no fact twice; buttons step and press.
- Tech (software, gaming, hardware): the client's own subject leads at true size. Software: its own UI as live HTML showing what it works on (a code-review tool: a red and green diff with its Accept action) in one app-frame, never a generic dashboard or only fragments on panels; cards: fragments on lit panels, pulsing diagrams, real icons. Hardware: its photographs, else stand-in photographs of its kind (render only on a 3D ask), never a split hero of only an order form or a drawn SVG. A game: its name in the h1, a launch line, its world as full-bleed key art (else its name set large over stand-in photographs of its setting), an effect never in its place. 60 to 80 words a screen outside UI mocks. By deal: one effect and one or two moments in their own sections; four live WebGL contexts at most; no card moves with the scroll.
- One object never carries the page: the product or hero object whole leads the hero and two more sections at most.
- The client's own assets get slots: trailer, key art, screenshots, CAD renders or motion video each get a frame that reads finished now, named in a comment for the client's file, never empty.

## 3. What serves which page

Open the reference of every asset family the page uses first. Read the repo's references: copy.md, copy-voice.md, system.md, layout-v4.md, sections.md, cards.md, photos.md, motion.md, gate.md and the others.

## 4. The run

0. The stack: an empty folder builds a static page from the repo's starter.html and assets; an existing React, Vue, Svelte, Astro or Tailwind project builds in its own stack. A Next.js brief builds a static export.
1. Read the brief: write down the kind, what is sold, who buys it, the one main action (Book a room, Order a cake, Start a free trial; a place with neither: Get directions) and the real material: logo, screens, photographs, prices, address, hours.
2. Write all the copy first: h1 names the category and the buyer or the place; one hard fact on the first screen; a noun in every heading; buttons as a verb and an object. Nothing is invented but a coined brand name (searched first) and, on a place, plausible hours and prices marked data-assumed.
3. Plan the page as screens: line 1 the kind; line 2 the deal with one sentence on why the palette fits the trade; then one line per section (id, one idea, its picture and kind, screens, the moment and why it moves).
4. Deal, never choose by taste: use the repo's deal scripts (layout deal, palette and font pairing deal, moments pick) so pages differ. Take the first palette and pairing printed (the next only when the first clashes with the client's logo or photographs). Never violet: deal again. Radius: sharp for fintech and developer tools, soft by default, round for consumer apps, square on a place. On tech only: the lit ground, CSS grounds and one effect. Write every result on plan line 2 and the top-of-body comment, and build exactly that.
5. Build: one `main > section` per section with one `.wrap`, its h2 first, 1 or 2 screens tall. Build each to its recipe with the system's classes and tokens. Paste UI fragments and rewrite every name, number and logo to the client's. Run icon scanning last so every icon is a local file. Mount effects, objects, moments and scenes exactly as their reference says. Credits: one footer line. Copy the hero's tile beside the page as share.jpg.
6. Check and look: use the repo's scripts (copy-lint, consistency, layout check, shoot, perf, then gate) in headless Chrome over HTTP at 1440, 1024, 820, 768 and 390. Fix every FAIL; run the gate again until its last line is GATE: PASS or GATE: OPEN, three rounds at most. Never edit the kit's files or hide anything from the checker.
7. Report: the GATE line first, then every waiver and open FAIL; the kind, the deal (palette and why it fits, pairing, hero, grounds, effect, moments, scene); the voice card; the checker, layout and perf results; what you could not check; every assumed fact; stand-in frames; every client slot.

## 5. Checklist

- First screen: says what is sold, for whom or where, with one hard fact; hero fills it alone at every width; its main button inside it.
- One section per screen: every section 1 or 2 screens, its h2 first and top-aligned, no neighbour's heading in its tile, nothing sparse.
- Equal edges: every block on the wrap lines or grid columns, nothing out to one side, no sideways scroll.
- Every visual draws at 1440, 1024, 768 and 390; a refused effect shows its still fallback.
- No caption explains or labels a picture; credits in one footer line; no placeholder text or printed .example address.
- The right things for the kind: outside tech no effect ground, print or scene, only the dealt photo- or type-led moments; the subject itself shows (product big, whole in three sections at most, a new picture each); real photographs where they fit, none twice; real icons in their own colours; flat grounds on other.
- Motion: every button, link, linked card and linked photograph visibly answers the pointer, nothing tilts; the hero enters once on load; one or two dealt moments; card loops cycle in 2.5–4 s; nothing moves because the page scrolled except a dealt moment in its own section or the big scene; anything moving past 5 s has a pause button; under reduced motion everything rests and nothing stays hidden; at most four live contexts.
- Contacts: street and district only, no house number, postcode, coordinates, company number, or real-format phone; contacts on .example.
- Accessibility: skip link, focus ring, focus-visible, menu toggle says its state, lang, title, description and share tags, heading order, img alt, field labels.
- One system: one button pair, one card style, one radius scale, one link look; two boxes deep at most; one heading scale; text contrast.
- Copy and links: headings name things, buttons a verb and an object, at most two hero actions; one action twice a screen at most; one fact, one wording.
- Layout: nothing lies on anything else or under a fixed bar; every link and control outside running text 44px tall; nothing past the screen at 320; splits stack text first; one column at 390, buttons full width, a full-screen menu; the place action bar.
- Your eyes: beside figma.com and x.ai frames it reads as a professional company site; nothing tilted, staggered, cut or overlapping; the hero is the work, not a mood.

## 6. Never

- A card, row or tile that fades in on scroll; a fade-in on every section; parallax on text; scroll-jacking; random blinking.
- Stock photographs passed off as the client's product, people or place (a stand-in is listed as one); a product page that never shows the product.
- A drawn look-alike of a real logo; invented reviews, quotes, customers or figures.
- Violet or lavender in the page's own design: accent, ground, gradient, effect colour or tint.
- Copying a reference site's code, copy, pictures or signature effect.
- Deleting or editing the kit's own files to clear a check.
