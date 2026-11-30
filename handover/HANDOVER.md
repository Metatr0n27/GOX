# GOX Handover

Where things stand right now. Update this page at the end of every work session.

_Last updated: 2026-11-02_

## Who and what

- **Owner:** Ron (Metatr0n27). Claude account: the one shown in Cloudroom settings.
- **Main repo:** `Metatr0n27/GOX` on GitHub. This is the one home for GOX notes and code.
- **Main computer:** Fedora desktop (KDE). The user folder is `/home/Metatr0n27`.

## Where GOX runs

| Place | What it is | Can see your Desktop files? | Use it for |
|---|---|---|---|
| **Cloudroom app** (Fedora) | Desktop app that runs Claude Code threads, both local and cloud | Local threads: yes. Cloud threads: no | Day-to-day work |
| **Claude Code in Konsole** (Fedora) | Terminal window titled `GOX : claude` | Yes | Anything that touches files on the computer, or Chrome |
| **"GOX private beta handover"** chat on claude.ai | Session that runs on the Fedora computer (Remote Control) | Yes | Long-running GOX work, lesson saving |
| **Cloud sessions** on claude.ai (cloud icon) | Fresh cloud computer with the GOX repo | No, only GitHub and connectors | Repo work: docs, code, plans |

**The rule:** if the job needs files on the Fedora Desktop or your logged-in Chrome, run it **on the computer** (Konsole, a local Cloudroom thread, or "GOX private beta handover"). If it only needs the GitHub repo, a cloud session is fine.

## Connected services

Checked on 2026-11-01 and 2026-11-02:

- Cloudroom → Settings → Claude Code: provider **on**, Claude Code memory **on**, Claude in Chrome **on**, claude.ai connectors **on**.
- **Composio:** signed in and available to every Cloudroom cloud thread.
- **claude.ai connectors:** Gmail, Google Calendar, Drive, Docs and Sheets, Notion, Slack, Airtable, Canva, Supabase and GitHub.
- **Google Drive:** has the "GOX CEO Dashboard — Checklist + Money" spreadsheet.
- The cloud session "Moneymaker project" was approved to message the owner's computer sessions. This was approved on a trusted device and can't be undone.

## Active projects

| Project | Status | Page |
|---|---|---|
| Extra Income for Vera (AI Agent Academy course on Whop) | Lessons being saved, and the weekly plan was requested | [projects/extra-income-for-vera.md](projects/extra-income-for-vera.md) |
| Revenue sprint (freelance jobs) | See board | [../TEAM_STATUS.md](../TEAM_STATUS.md), [../revenue/PIPELINE.md](../revenue/PIPELINE.md) |
| Family intake | Tools built | [../family_intake/README.md](../family_intake/README.md) |

## Open items

- [ ] Confirm the AI Agent Academy lessons finished saving into `~/Desktop/Extra Income for Vera`.
- [ ] Read `00-this-week-plan.md` in that folder. It was requested from "GOX private beta handover" on 2026-11-02.
- [ ] Copy the lesson notes and the weekly plan into this repo under `handover/projects/`, so cloud sessions can read them too.
- [ ] Pick one AI agent idea or one Etsy idea to build first.
- [ ] Konsole warning: "Transcript saving is off — inherited CLAUDE_CODE_CHILD_SESSION marker". Fix it by starting Claude Code from a fresh terminal (see the runbook).

## Known gotchas

- **Cloud sessions can't open whop.com or your Desktop.** Whop is behind your login, and the cloud computer's network blocks it. Do Whop work on the Fedora computer with Claude in Chrome.
- **Two Cloudroom windows at once** caused confusion before. Keep one open.
- **Switching a Cloudroom thread from local to cloud** doesn't break anything, but a cloud thread can't see your Desktop. Switch back to local for file work.
