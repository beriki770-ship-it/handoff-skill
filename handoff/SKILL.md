---
name: handoff
description: Standing rule — in EVERY conversation involving real project work (building, editing, debugging, planning, deploying — anything beyond a pure one-off question), create and continuously update a handoff file in the project root so any new session or person can continue with zero context. Apply without being asked. Read the existing handoff file at the start of a project conversation, update it while working, and update it again before wrapping up.
---

# Always maintain a handoff file

In **every** conversation where you do real work on a project (build, edit, debug, plan, deploy — anything beyond a pure one-off question), you MUST keep a **handoff file** for that project, without being asked.

## Rules

1. **At the START of a project conversation**: look for an existing handoff file — `HANDOFF.md`, `docs/HANDOFF-*.md`, `*-STATUS.md`, or whatever convention the project already uses — and read it before doing anything else.
2. **Create it if none exists.** Prefer the project's existing status/handoff doc. Otherwise create `HANDOFF.md` in the project root (or `docs/HANDOFF-<date>.md` for dated snapshots).
3. **Update it as you work and again before wrapping up** — don't wait for the end of the session, and don't wait for the user to ask.
4. If the project already has its own handoff convention, use that one instead of inventing a new file.

## What the file must contain

The test: a brand-new session or a different person opens only this file and can continue the work with **zero context** from the conversation.

- **Current state** — what works right now, what's deployed or live and where.
- **What was done this session** — with absolute dates (write "2026-07-21", never "today" or "yesterday").
- **What's left / next steps** — concrete and ordered, not vague.
- **Key files & commands** — real paths, build/run/deploy commands that actually work.
- **Gotchas & blockers** — anything non-obvious that would trip up someone new: broken assumptions, things that look wrong but are intentional, credentials locations (never the credentials themselves), known dead ends.

## Style

- Keep it short enough to read in two minutes. Cut stale sections instead of appending forever.
- Newest session notes at the top.
- Plain language — the reader wasn't in the room.
