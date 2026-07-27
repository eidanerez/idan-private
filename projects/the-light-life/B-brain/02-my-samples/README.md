# Your Samples

Paste your real writing here. The system learns your voice from these files.

## How many

3 to 9 samples. More is better. Three is enough.

## What kind

ANY mix. The Learn prompt classifies each one as content, communication, or thinking. You do not need to pre-sort.

Good candidates:
- **Content:** LinkedIn posts, articles, blog posts, newsletters, marketing copy you actually wrote
- **Communication:** real emails (recipient name removed), Slack messages, internal updates, client replies
- **Thinking:** memos, decision briefs, strategy notes, options analyses, OKR write-ups

Mix freely. The system reads each file, classifies it, and learns the voice patterns per domain.

## What works best

- Pieces you wrote, not pieces written for you
- Pieces where you think "this sounds like me"
- Pieces with at least 100 words (very short ones do not give enough signal)
- A mix of topics (the system learns your VOICE, not your topics)

## What to avoid

- AI-generated text (the system would learn ChatGPT's voice, not yours)
- Templates you filled in without changing the language
- Pieces written by a co-author where you cannot tell which lines are yours
- Pieces under 50 words (too thin to learn from)

## ⚠️ Sanitize before pasting

Your samples live in your local files. They also feed into voice-dna.md and the agents' context. Before pasting, replace:
- **Real names** of clients, employees, or anyone not you → `[name]`, `[client]`, `[colleague]`
- **Email addresses, phone numbers** → `[email]`, `[phone]`
- **Confidential numbers** (revenue, equity, salary, deal sizes) → `[$X]` or remove
- **Internal product code names** → `[product]` or the public name
- **Anything covered by NDA or confidentiality**

The voice patterns the system learns are about HOW you write (cadence, phrasing, structure), not about WHO you wrote to or about. Sanitization keeps the signal, drops the hazard.

If you skip sanitization, the Learn prompt will flag samples with sensitive content. Address the flags before running Create. Better: sanitize upfront.

## Naming

`sample-01.md`, `sample-02.md`, ... Order does not matter. Add more files as you want.

Hebrew or English. Either works. Mix is fine.

## What happens next

Run `T-tools/01-prompts/01-setup/01-learn.md`. The Learn prompt reads every file in this folder, classifies each one, and updates your C-core voice files plus the Copywriter agent. At the end, you get a Voice Card you can screenshot.

---

> **© Tom Even**
> Workshops: [www.getagents.today](https://www.getagents.today)
> Newsletter: [www.agentsandme.com](https://www.agentsandme.com)
