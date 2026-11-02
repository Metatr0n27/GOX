# GOX Runbook

How to run GOX day to day, and what to do when something goes wrong. Plain steps, one at a time.

## 1. Start of day

1. Open **Cloudroom**, just one window.
2. Open [HANDOVER.md](HANDOVER.md) and read **Open items**.
3. Pick **one** open item. That is your current task.
4. Choose where to run it, using the table in step 2.

## 2. Pick where the work runs

| The job needs... | Run it in |
|---|---|
| Files on the Fedora Desktop | Local Cloudroom thread, or Claude Code in Konsole |
| Your logged-in websites (Whop, Etsy, Upwork) | Claude Code on the Fedora computer, with Claude in Chrome |
| Only the GOX repo (notes, code, plans) | A cloud session or a cloud Cloudroom thread |
| Gmail, Drive, Notion and other connected apps | Either one, because connectors work in both |

## 3. Start Claude Code on the Fedora computer (clean start)

Open a **new** Konsole window. Don't use a tab inside another Claude session, because that causes the "Transcript saving is off" warning.

```bash
cd ~/GOX
```

```bash
claude
```

To let a cloud session read a Desktop folder, start Remote Control inside that folder and leave the window open:

```bash
cd "$HOME/Desktop/Extra Income for Vera" && claude remote-control
```

## 4. Hand work from one session to another

1. In the finishing session, ask: **"Write a session note using `handover/templates/session-note.md` and update `handover/HANDOVER.md`."**
2. Make sure the note is saved in `handover/sessions/`.
3. In the new session, say: **"Read `handover/README.md` and `handover/HANDOVER.md`, then continue the top open item."**

If the work only lives on the Fedora computer, copy the Markdown into the GOX repo and push it. Cloud sessions can only see what is on GitHub.

## 5. Save your work (checkpoint)

On the Fedora computer, from the GOX folder:

```bash
./scripts/checkpoint.sh
```

It asks for a name, saves, and asks whether to push to GitHub. Answer `y`.

## 6. End of day

1. Ask the session to write its session note (see step 4).
2. Tick finished items in [HANDOVER.md](HANDOVER.md) and add any new ones.
3. Run the checkpoint and push.

## 7. When something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| Claude says it "can't reach whop.com" | It's a cloud session | Do it on the Fedora computer instead (step 2) |
| "Transcript saving is off — inherited CLAUDE_CODE_CHILD_SESSION marker" | Claude was started inside another Claude | Close it and start fresh (step 3) |
| Cloudroom acts strangely or shows double | Two Cloudroom windows are open | Close all of them, then open one |
| You switched a thread to cloud and it lost your files | Cloud threads can't see the Desktop | Switch the thread back to local |
| A sign-in page says "Signed in to composio" | Composio connected fine | Close the tab |
| Claude asks for login, a code, or a CAPTCHA | Only you can do this step | Do it yourself, then tell Claude "done" |
| You're not sure what's going on | | Send Claude a screenshot and ask "what do I press?" |

## 8. Settings that should stay on

Cloudroom → Settings → **Claude Code**:

- [x] Claude Code provider
- [x] Claude Code memory
- [x] Claude in Chrome
- [x] claude.ai connectors
- [ ] Disable provider subagents: leave **off**
- [ ] Disable Workflow tool: leave **off**
