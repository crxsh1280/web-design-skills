# Web design skills

25 agent skills for coding CLIs: 7 I made from [this Instagram reel](https://www.instagram.com/reel/DhSavKZIutW/) (`moresaraev`, 23 December 2026), and the 18 design and engineering skills installed in my setup. One command installs all 25.

## Install

```bash
npx skills add crxsh1280/web-design-skills                    # all 25, asks which CLI
npx skills add crxsh1280/web-design-skills -a claude-code     # skip the question
npx skills add crxsh1280/web-design-skills --list             # see the skills first
npx skills add crxsh1280/web-design-skills --skill frontend-design -a claude-code   # just one
```

From a cloned copy or this folder, `npx skills add ./skills` does the same. Agent names for `-a` include `claude-code`, `codex`, `cursor`, `gemini-cli` and `github-copilot`. Add `-g` to install for all projects.

### Copy the folders by hand

| CLI | Every project | One project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex CLI | `~/.agents/skills/` | `.agents/skills/` |
| Most other CLIs | `~/.agents/skills/` | `.agents/skills/` |

```bash
git clone https://github.com/crxsh1280/web-design-skills.git
mkdir -p ~/.claude/skills
cp -r web-design-skills/skills/*/ ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/crxsh1280/web-design-skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Get-ChildItem web-design-skills\skills -Directory | Copy-Item -Destination "$HOME\.claude\skills" -Recurse
```

## The 7 skills from the reel (by crxsh)

| Skill | Site | What it does |
|---|---|---|
| `scrolltide-site` | scrolltide.co | Website prompts: pick a build, use the MCP, adapt it to the brand, check the scroll. |
| `scrolltide-background` | scrolltide.co/shaders | Animated backgrounds: MP4, still or React component, readable text, reduced-motion fallback. |
| `realtime-colors` | realtimecolors.com | Five color roles and fonts, a share link, contrast checks, CSS or Tailwind tokens. |
| `scrolltide-parts` | scrolltide.co/components | One interactive component: states, keyboard, touch, motion. |
| `scrolltide-screens` | scrolltide.co/ui | Dashboards and app screens: data that adds up, states, tables, charts. |
| `godly-website` | godly.website | Find 2–3 references, pull out the ideas, write a short design direction. |
| `fontshare-fonts` | fontshare.com | Pick a font pair, check the FFL or OFL licence, load by API or self-host. |

## The 18 installed skills (by their authors)

These are the copies installed in my CLI. The author, source and licence sit in each skill's description. Their full kits (scripts, reference files, datasets) stay in the authors' repos, linked below.

| Skill | Source | Licence | What it does |
|---|---|---|---|
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | Apache 2.0 | Distinctive visual design: palette, type, layout, critique. |
| `skill-creator` | [anthropics/skills](https://github.com/anthropics/skills) | Apache 2.0 | Create, test and improve skills. Instruction file only (see below). |
| `emil-design-eng` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | MIT | UI polish, animation decisions and component craft. |
| `apple-design` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | MIT | Fluid, physical motion and Apple-style interface design. |
| `review-animations` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | MIT | Motion review: Before/After/Why table and a Block or Approve verdict. |
| `unslop` | [heydamir/unslop](https://github.com/heydamir/unslop) | CC BY 4.0 | Removes the AI look in nine passes. By Damir Sokolovsky. |
| `design-taste-frontend` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | MIT | Company-site taste rules: photos, layout, finish gate. |
| `web-design-guidelines` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | MIT | UI review against the Web Interface Guidelines. Includes its reference file. |
| `vercel-react-best-practices` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | MIT | 70 React and Next.js performance rules in 8 categories. |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache 2.0 | Design, critique, audit, polish and animate a frontend. By Paul Bakaus. |
| `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT | UX checklist by priority: access, touch, performance, style. |
| `better-typography` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | MIT | Type scale, line-height, measure, wrapping, tabular numbers. |
| `better-ui` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | MIT | Radius, shadows, icons, hover and overscroll polish. |
| `better-colors` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | MIT | OKLCH ramps, tokens, one color one meaning, contrast. |
| `better-accessibility` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | MIT | Keyboard, focus, ARIA, forms and WCAG 2.2 AA fixes. |
| `better-layout` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | MIT | Grouping, spacing, RTL, container queries, overflow. |
| `frontend-ui-engineering` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT | Accessible, responsive UI: components, states, checks. |
| `security-review` | [getsentry/skills](https://github.com/getsentry/skills) | CC BY-SA 4.0 | Finds exploitable vulnerabilities with high confidence. Instruction file only, plus its licence file (see below). |

### Full versions from the source

Two installed skills are instruction files only here:

```bash
npx skills add anthropics/skills --skill skill-creator      # scripts, eval viewer, agents, schemas
npx skills add getsentry/skills --skill security-review    # 17 reference files, 2 language guides, Docker guide
```

`web-design-guidelines` carries its reference file here (`references/command.md`). Several other skills name extra reference files that stay in their source repos: `better-*` (reference guides), `vercel-react-best-practices` (`rules/`, `REFERENCE.md`), `impeccable` (playbooks), `ui-ux-pro-max` (dataset and search script), `design-taste-frontend` (kit), `unslop` (reference files and scripts). Their source repos above hold them.

## Notes

- Frontmatter: most installed copies had no YAML frontmatter. I added `name` and `description` at the top of each copy so `npx skills add` lists and installs it. The skill text is word for word from my installed copy; most copies are shorter than the upstream versions. I changed only the frontmatter.
- Licences: each copied skill stays under its author's licence. The texts are in [licenses/](https://github.com/crxsh1280/web-design-skills/tree/main/licenses), mapped in [licenses/SOURCES.md](https://github.com/crxsh1280/web-design-skills/blob/main/licenses/SOURCES.md). Credits: anthropics (frontend-design, skill-creator), emilkowalski (emil-design-eng, apple-design, review-animations), heydamir / Damir Sokolovsky (unslop, CC BY 4.0), Leonxlnx (design-taste-frontend), vercel-labs (web-design-guidelines, vercel-react-best-practices), Paul Bakaus / pbakaus (impeccable), nextlevelbuilder (ui-ux-pro-max), jakubkrehel (better-*), addyosmani (frontend-ui-engineering), getsentry (security-review). `security-review` reference material comes from the OWASP Cheat Sheet Series (CC BY-SA 4.0).
- Scrolltide also ships five official free skills: `scrolltide-ai-studio`, `scrolltide-components`, `scrolltide-shaders`, `scrolltide-sections` and `scrolltide-ui`. Where one of them exists, my Scrolltide skills tell the agent to use the official skill first. The names do not clash, so you can install both.
- These skills are instructions only. They do not run code and need no extra packages. The official Scrolltide skills use Playwright for their checks.
- The 7 reel skills are by crxsh and free to use, copy and change. The 18 installed skills belong to their authors; edit them freely, but keep the credit.
- Facts checked on 26 December 2026. Prices and licences can change. The skills link to the source pages instead of quoting numbers.
- Those websites belong to their owners. This repo holds plain instructions and links only; it does not copy their code, fonts or assets.

Made by crxsh.
