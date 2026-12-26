# Web design skills

Seven small agent skills for coding CLIs. Each one turns a website from [this Instagram reel](https://www.instagram.com/reel/DhSavKZIutW/) (`moresaraev`, 23 December 2026) into a skill your CLI can use.

| Folder | Skill | Site | What it does |
|---|---|---|---|
| `skills/scrolltide-site/` | `scrolltide-site` | scrolltide.co | Website prompts: pick a build, use the MCP, adapt it to the brand, check the scroll. |
| `skills/scrolltide-background/` | `scrolltide-background` | scrolltide.co/shaders | Animated backgrounds: MP4, still or React component, readable text, reduced-motion fallback. |
| `skills/realtime-colors/` | `realtime-colors` | realtimecolors.com | Five color roles and fonts, a share link, contrast checks, CSS or Tailwind tokens. |
| `skills/scrolltide-parts/` | `scrolltide-parts` | scrolltide.co/components | One interactive component: states, keyboard, touch, motion. |
| `skills/scrolltide-screens/` | `scrolltide-screens` | scrolltide.co/ui | Dashboards and app screens: data that adds up, states, tables, charts. |
| `skills/godly-website/` | `godly-website` | godly.website | Find 2–3 references, pull out the ideas, write a short design direction. |
| `skills/fontshare-fonts/` | `fontshare-fonts` | fontshare.com | Pick a font pair, check the FFL or OFL licence, load by API or self-host. |

## Install

### The skills CLI (any CLI)

```bash
npx skills add crxsh1280/web-design-skills                       # all seven, asks which CLI
npx skills add crxsh1280/web-design-skills -a claude-code        # skip the question
npx skills add crxsh1280/web-design-skills --list                # see the skills first
```

Agent names for `-a` include `claude-code`, `codex`, `cursor`, `gemini-cli` and `github-copilot`. Add `-g` to install for all projects.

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

## Notes

- Scrolltide also ships five official free skills: `scrolltide-ai-studio`, `scrolltide-components`, `scrolltide-shaders`, `scrolltide-sections` and `scrolltide-ui`. Where one of them exists, these skills tell the agent to use the official skill first. The names do not clash, so you can install both.
- These skills are instructions only. They do not run code and need no extra packages. The official Scrolltide skills use Playwright for their checks.
- Facts checked on 26 December 2026. Prices and licences can change. The skills link to the source pages instead of quoting numbers.
- Those websites belong to their owners. This repo holds plain instructions and links only; it does not copy their code, fonts or assets.

Made by crxsh.
