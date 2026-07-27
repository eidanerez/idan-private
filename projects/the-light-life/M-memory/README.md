# M-memory: Your System's Memory

This is where the system learns. Every session adds to it. Every Loop closure improves it.

When you first open the workshop pack, **every file in this folder is empty.** That is intentional. The system has not yet learned anything about you. Memory fills as you use the system. After your first Loop closure, you will see content appear here.

---

## The 5 Files

| File | What goes in | Who writes | Empty until |
|---|---|---|---|
| `snapshot.md` | Memory Snapshot: top 5 active corrections + recent decisions + audience signals + routing rules | Auto-written by `01-setup/03-close-the-loop.md` | First Loop closure |
| `learning-log.md` | What worked, what didn't, patterns discovered, Gatekeeper rejection notes | Gatekeeper after every review. Loop after every session. | First Create + Loop |
| `feedback-audience.md` | Audience reactions, comments, engagement signals | You, after publishing content | You log it manually OR Loop captures from session |
| `feedback-system.md` | The user's standing corrections to ANY agent (tagged by agent target) | Loop classifies every correction you give during sessions | First session with corrections |
| `decisions.md` | Strategic choices and why you made them | You or any agent when a decision is made | First decision logged |

Plus an `archive/` subfolder for entries older than 90 days.

---

## How Memory Gets Populated

1. **Run `01-setup/02-create.md`.** Build an output. Give feedback during the session ("shorter," "not my voice," "skip this section," "be sharper").
2. **Run `01-setup/03-close-the-loop.md`.** The Loop prompt:
   - Categorizes every correction by which agent it targets (all / copywriter / researcher / etc.)
   - Writes corrections to `feedback-system.md` with tags
   - Logs execution patterns to `learning-log.md`
   - Captures decisions to `decisions.md`
   - Captures audience signals to `feedback-audience.md`
   - Rebuilds `snapshot.md` with the top 5 active corrections + recent decisions + audience signals
3. **Next Create runs sharper.** Every agent reads `snapshot.md` at start. Each agent loads the deep memory file its job demands (Copywriter + Gatekeeper read feedback-system; Strategist reads decisions; etc.).

This is The Loop. Every closed loop makes the next output sharper.

---

## The Empty-Slate Principle

These files ship empty so you start with a clean canvas. No example data. No fake corrections. No "this is what good looks like" placeholder content that pollutes your real signal.

The trade-off: on day one, agents have no memory to apply. That is fine. Memory is a compounding asset, not a starting requirement. By week 4 you will have meaningful corrections. By week 10 the system feels like it knows you.

If an agent reads an empty memory file (or `snapshot.md`), it falls back to "no memory yet, proceed using Identity Snapshot only." Nothing breaks. The system handles the empty-slate state gracefully.

---

## The Archive (Memory Decay Protocol)

> **Mandatory rule.** Every agent reads memory files at session start. Long files = expensive sessions. Decay keeps the system fast.

### The 90-Day Rule

Entries older than 90 days move to `archive/[YYYY-MM].md`. Active files stay under ~500 lines.

### How Decay Works

1. **Monthly sweep.** At the start of each month, archive entries from 4+ months ago. Example: on June 1, archive everything from before March 1 to `archive/2026-02.md`.
2. **Promote first, then archive.** Before moving an entry to archive, ask: "Did this pattern repeat 3+ times?" If yes, promote it to `C-core/voice-dna.md` (or another C-core file) so every agent knows it permanently. Then archive the original entry.
3. **Keep a marker.** At the top of the active file, note: "Entries before [DATE] are in `archive/[YYYY-MM].md`." Future you (or future agents) can find old context if needed.

### Why This Matters

The system reads these files at the start of EVERY task. A 5,000-line learning-log costs significantly more per session than a 300-line one. Same outputs, less cost.

### What to Promote vs. Archive

| Pattern | What to Do |
|---|---|
| Repeated 3+ times | Promote to `C-core/voice-dna.md` (or appropriate C-core file) |
| Repeated 3+ times in one agent's work | Promote AND keep target-tagged in feedback-system.md |
| One-time observation | Archive after 90 days |
| Decision that no longer applies | Archive (do not delete) |

---

## Tips

- **Be specific.** "The hook worked" is useless. "Opening with a personal failure story got 3x more engagement than opening with a statistic" is gold.
- **Log immediately.** Run Loop after sessions where you gave real feedback. The insight fades fast.
- **Promote aggressively.** If the same pattern appears 3 times, it is a rule. Move it to C-core.

---

> **© Tom Even**
> Workshops & future dates: [www.getagents.today](https://www.getagents.today)
> Newsletter: [www.agentsandme.com](https://www.agentsandme.com)
