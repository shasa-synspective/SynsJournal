# SynsJournal — Article Posting Automation

Internal newsletter article posting workflow, powered by the `synsjournal-article-poster` agent.

## Purpose

Simplifies SynsJournal (Synspective's internal portal) article submissions by automating:
- Title/theme intake
- Category selection
- Content structuring
- Markdown draft generation
- Image & reference linking
- Live form entry & drafting
- Multi-language (machine-translated) publication

## Quick Start

### Using the agent

Invoke `/synsjournal-article-poster` or use the Agents panel to start the workflow.

The agent walks through 6 steps:
1. **Title / theme** — What's the article about?
2. **Category + bullets** — Which category fits? What points to cover?
3. **Draft** — Generates a polished Markdown draft saved locally
4. **Images & references** — Where to add visuals/links?
5. **Live form entry** — Fills out https://info.synspective.com/media/works/v2/articles/new
6. **Multi-language** (optional) — Create a machine-translated companion article

### Hard rules

- **The agent will never publish without explicit user approval.** It defaults to draft saves (`下書き保存`).
- **The agent will never enter passwords or complete SSO logins.** That's always a user action.
- **The agent will never invent content.** It only uses facts and links you provide.

## Project structure

```
SynsJournal/
├── .claude/
│   └── agents/
│       └── synsjournal-article-poster.md    ← The agent definition
├── CLAUDE.md                                  ← This file
└── README.md
```

## Agent location

The agent is defined in `.claude/agents/synsjournal-article-poster.md`.

Any Synspective employee can copy this file into their own `~/.claude/agents/` directory and use it locally — it's self-contained and resolves file paths relative to their home directory.

## Local draft storage

Drafts are saved to `~/.claude/skills/SynsJournal/drafts/{slug}_{YYYY-MM-DD}.md`
(your own home directory, not project-specific).

## Development branch

Development: `claude/synsjournal-posting-ease-6uwlk0`

Commit and push agent updates here. PRs welcome.

## Reference

**Category values** (as of 2026-07-29):

| Subcategory      | JP value | EN value |
|---|---|---|
| Syns Now         | 4        | 6        |
| Shared Learning  | 10       | 11       |
| Behind the Syns  | 14       | 15       |
| CEO's Notes      | 5        | 7        |
| Credo Activities | 12       | 13       |
| New Members      | 8        | 9        |
| Announcement     | 21       | 17       |
| Community        | 18       | 19       |

**Live form:** https://info.synspective.com/media/works/v2/articles/new

**Required SSO:** SynsPortal (Synspective internal portal)
