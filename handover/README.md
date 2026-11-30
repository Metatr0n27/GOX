# GOX Handover: Start Here

This is the front door for anyone (a person or a Claude session) picking up GOX work.
Everything here is plain Markdown on purpose: easy to read on a phone, easy to search, and easy for agents to update.

## Read in this order

1. [HANDOVER.md](HANDOVER.md): where things stand right now.
2. [RUNBOOK.md](RUNBOOK.md): how to run GOX day to day in Cloudroom and Claude Code, and what to do when something breaks.
3. [projects/](projects/): one page per money project.
4. [sessions/](sessions/): a short note left by each work session when it ends.
5. [templates/](templates/): blank pages to copy.

## Markdown rules for GOX

- **Every note is a `.md` file.** No loose `.txt`, `.docx` or chat-only notes. If it matters, it lives in a `.md` file in this repo.
- **One home per thing:**

  | What | Where |
  |---|---|
  | Current state and handover | `handover/HANDOVER.md` |
  | How to run things | `handover/RUNBOOK.md` |
  | Each money project | `handover/projects/<project-name>.md` |
  | End-of-session notes | `handover/sessions/YYYY-MM-DD-<short-name>.md` |
  | Agent job descriptions | `agents/*.md` |
  | Plans, roadmap, decisions | `docs/*.md` |
  | Sales pipeline and proposals | `revenue/*.md`, `revenue/proposals/*.md` |
  | Research | `research/*.md` |

- **File names** are lowercase-with-dashes, except the existing ALL-CAPS top-level docs.
- **Every page starts with** a `#` title and a one-line purpose.
- **Checklists** use `- [ ]` and `- [x]` so progress shows on GitHub and in any Markdown viewer.
- **Code stays code.** Python and shell scripts stay `.py` and `.sh`, but each code folder has a `README.md` explaining it.

## Map of all Markdown in GOX

| Folder | Files | What it covers |
|---|---|---|
| `/` | `README.md`, `TEAM_STATUS.md` | Portfolio overview, team status board |
| `handover/` | this folder | Handover, runbook, projects, session notes |
| `docs/` | `GOX_SYSTEM.md`, `GOX_ROADMAP.md`, `GOX_MASTER_CHECKLIST.md`, `GOX_DECISIONS.md`, `REVENUE_LAUNCH_GAPS.md` | How GOX is meant to work, plans and decisions |
| `agents/` | 15 agent pages | What each agent team does |
| `revenue/` | `PIPELINE.md`, `PREFLIGHT_TEMPLATE.md`, `proposals/` | Leads, bids, proposals |
| `research/` | `GITHUB_PATTERN_LEDGER.md` | Open-source patterns found |
| `capabilities/` | `PREVIOUSLY_IMPOSSIBLE_MATRIX.md` | What GOX can and can't do yet |
| `browser_stack/` | `README.md` | Logged-in browser automation |
| `family_intake/` | `README.md` | Family profile intake tools |
