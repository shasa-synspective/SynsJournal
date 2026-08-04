# SynsJournal — Article Posting Automation

Internal newsletter article posting workflow, powered by the `synsjournal-article-poster` agent.

## Purpose

Simplifies SynsJournal (Synspective's internal portal) article submissions by automating:
- Login & navigation guidance
- Language selection (Japanese or English)
- Title/theme intake
- Category selection
- Content structuring & article length targeting
- Markdown draft generation with revision loop
- Image, reference & gallery linking
- Live form entry & drafting
- Multi-language (machine-translated) publication
- Save & await approval

All agent prompts to the user are provided in both Japanese and English.

## Quick Start

### Using the agent

Invoke `/synsjournal-article-poster` or use the Agents panel to start the workflow.

The agent walks through the following steps:
0. **Login & Navigation** — Log in to SynsPortal, open My Page, click "Create Article" (「記事を作成」)
0.5. **Language selection** — Japanese or English?
1. **Title / theme** — What's the article about?
2. **Category + bullets + length** — Which category fits? What points to cover? Target length (default 500 characters for Japanese)?
3. **Draft** — Generates a polished Markdown draft saved locally
4. **Review & Revision** — Confirm the draft is good, or request edits (repeats until satisfied)
5. **Images, references & gallery** — Where to add visuals/links/galleries?
6. **Live form entry** — Fills out the article creation page (category, title, summary, body blocks, images, links, gallery)
7. **Multi-language** — Automatically creates a machine-translated counterpart (JP↔EN)
8. **Save & Complete** — Saved as draft, awaiting approval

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
