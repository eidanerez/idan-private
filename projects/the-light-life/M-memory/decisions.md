# Decisions

## 2026-09-29: Plus & Minus Coach app, MVP scope

- **Roles:** Idan develops coach content with GPT. Claude (Adam) builds the app.
- **Audience:** broad, English and Hebrew. Both languages from day one (LTR/RTL switching, coach replies in the user's language).
- **First users:** small invited test group (10 to 30 people), access by invite link or code.
- **Model:** Claude powers the coach.
- **Payments:** none in MVP. Free for testers.
- **Safety:** crisis protocol enforced in code, emergency info by user's country, never invented numbers (see playbook section 9).

## 2026-09-29: Coach content decisions (on GPT master playbook, Sep 26)

- **Source of truth:** `B-brain/03-projects/plus-minus-coach-master-playbook.md`.
- **Personal details:** Idan's real examples (Shine On, SIPSONG, the sign, employees) are anonymized in the coach prompt. Keep structure and tone, swap the details.
- **Profanity:** the coach never swears. It may quote the user's own words.
- **Opening:** keep GPT's canonical opening as is (without "I won't always be right"). Revisit after testing.
- **Plus Bank and Morning Plus:** out of MVP. Coach remembers only within a single conversation. Build in phase 2.

## 2026-10-14: Distribution via Custom GPT first

- API cost felt too high for something Idan wants to give freely (Opus 5 is about $0.22 per 10-message conversation).
- Decision: launch the coach as a ChatGPT Custom GPT (zero cost to Idan, users use their own ChatGPT account). Files in `O-output/02-plus-minus-gpt/`.
- The web app (`C:\Users\Idan Erez\dev\plus-minus-coach`) is paused, not deleted. If resumed, consider Sonnet 5 and usage limits to cut cost.
- Keep the GPT guide and the app's `prompts/coach-system.md` in sync.
