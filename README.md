# Handoff — never lose context between Claude sessions

> **Grown-up version:** this rule evolved into [paper-trail-skill](https://github.com/beriki770-ship-it/paper-trail-skill) — the same HANDOFF plus a full `docs/` set, an audit that fails when docs go stale, and a password-gated progress page for clients. This repo stays as the minimal one-file version.

A tiny rule that makes Claude keep a `HANDOFF.md` file in every project it works on,
updated automatically — so any new chat (or any other person) can pick up exactly
where the last one stopped, with zero explaining.

There are two ways to install it. **Option A is the reliable one** — use it if you
use Claude Code. Option B (the skill) is a nice extra on top.

---

## Option A — the always-on rule (recommended)

Works in **Claude Code** (CLI, desktop app, or claude.ai/code).

1. Open (or create) the file `~/.claude/CLAUDE.md`
   - Windows: `C:\Users\<you>\.claude\CLAUDE.md`
   - Mac/Linux: `~/.claude/CLAUDE.md`
2. Paste in the block from `PROMPT.txt` (the part below the `---` line).
3. Done. Claude reads this file at the start of every session, in every project.

This is the "always works" version — CLAUDE.md is loaded on every single
conversation, no triggering needed.

## Option B — install as a skill

Also for Claude Code. Skills load when Claude decides they're relevant, so this is
slightly less bulletproof than Option A — but it keeps the instructions organized
and out of your main CLAUDE.md.

1. Copy the `handoff` folder into `~/.claude/skills/` so you end up with:
   `~/.claude/skills/handoff/SKILL.md`
2. (Recommended) Add this one line to your `~/.claude/CLAUDE.md` so it truly
   always applies:

   ```
   # handoff
   ALWAYS follow ~/.claude/skills/handoff/SKILL.md in every conversation that
   does real project work — no need to be asked.
   ```

## Not using Claude Code?

If you use Claude at claude.ai (Projects, regular chats):

- Paste the block from `PROMPT.txt` into your **Project instructions**, or
- Paste it as the first message of a conversation.

---

## What you get

After any working session, every project has a `HANDOFF.md` that answers:
what's the current state, what happened last session (with real dates), what's
next, which files and commands matter, and what will bite you if you don't know
about it. Open a fresh chat tomorrow, say "read the handoff file and continue" —
and it just continues.

## Pairs well with

[dispatch-skill](https://github.com/beriki770-ship-it/dispatch-skill) — makes
your top model orchestrate multi-part tasks through cheaper subagents, and uses
this `HANDOFF.md` as its crash-proof progress ledger. Together: orchestrated
execution + zero context loss between sessions.
