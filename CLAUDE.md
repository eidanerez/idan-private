# Project Instructions (v12 — private, Idan)

Core operating rules for any AI agent in this folder. Full architecture: see `the-system-shared/CLAUDE-doctrine.md`.

This is Idan's **private** repo. Yaeli has no access to it.

---

## Folder Structure

Projects live in `projects/`:
```
projects/
  the-light-life/    (private: Idan)
```
Each project has: `B-brain/` `C-core/` `M-memory/` `O-output/`

Shared infrastructure comes from the sibling shared repo (`the-system-shared`, cloned from GitHub) via local folder junctions (Windows): `A-agents/` → `../the-system-shared/A-agents`, `T-tools/` → `../the-system-shared/T-tools`. Both repos must sit side by side on disk for these to resolve. See `README.md` in this folder for the one-time setup.

Mobile session summaries and quick captures for this private project go into `MEMORY-INBOX.md` in this repo. Shared-project (shine-on / chiang-mai-list) captures go in the shared repo's own inbox instead.

---

## Session Start

At session start, first check `MEMORY-INBOX.md` for new entries and sync them if found. Then read three files from the project folder:
1. `projects/the-light-life/C-core/snapshot.md` (who the user is)
2. `projects/the-light-life/M-memory/snapshot.md` (what we've learned. Skip if missing.)
3. `projects/the-light-life/M-memory/feedback-system.md` (apply entries tagged `[all]` + your own name.)

Then load **only the deep files your role demands** (each agent file's Required Reading section lists them). Do not load everything.

---

## The Three Setup Prompts

| Prompt | Does | When |
|---|---|---|
| `01-setup/01-learn.md` | Reads context + samples, fills the 5 core files, writes `C-core/snapshot.md` | Once at setup, re-run on new samples |
| `01-setup/02-create.md` | Interviews the user, routes to the agent chain, team builds the output | Every build |
| `01-setup/03-close-the-loop.md` | Learns from edits, updates memory, rebuilds `M-memory/snapshot.md` | After sessions with corrections |

(These prompts live in the shared repo's `T-tools/`, reachable here through the symlink above.)

---

> **© Tom Even** · [getagents.today](https://www.getagents.today) · [agentsandme.com](https://www.agentsandme.com)
