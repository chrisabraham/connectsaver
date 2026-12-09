---
name: setup
description: First-run setup for connectsaver. Interviews the freelancer and writes their profile to ~/.connectsaver/profile.md. Use when the user runs /connectsaver:setup, or when triage or pitch finds no profile.
---

# connectsaver setup

Goal: in under three minutes, write `~/.connectsaver/profile.md` so triage and pitch know who this freelancer is. Keep it conversational. Ask one short batch of questions at a time.

## Rules

- Never ask for a password, API key, token, or payment detail. connectsaver needs none.
- Everything stays in `~/.connectsaver/` on the user's machine.
- If a profile already exists, show it and ask what to change. Do not overwrite it without saying so.

## Steps

1. Check for the Upwork connector. If tools named like `upwork__find_jobs` are available, call `upwork__list_accounts` to confirm the account and note the freelancer `org_uid`. If they are not available, say: "No Upwork connector found. Turn it on in Claude's connector settings to triage your feed automatically. Until then, paste any job post and I'll score it." Then continue setup anyway.

2. If the connector works, offer to read the user's Upwork profile (`upwork__get_profile` action `get`) and draft the profile from it. Show the draft and let them correct it. Otherwise ask:
   - What do you do, in one sentence? What are you best at?
   - Search terms that find your kind of work (3 to 8).
   - Jobs you never want (words or phrases to exclude).
   - Lowest hourly rate and lowest fixed budget you'll consider.
   - Countries or client types you avoid, if any.
   - Two or three proof points you can cite in a pitch: results, clients you may name, numbers. Only real, checkable facts.
   - Paste one or two pitches or messages you wrote that worked, so drafts sound like you.

3. Write `~/.connectsaver/profile.md` using the template `profile.example.md` in this skill's folder. Fill in only what the user said. Mark anything unknown as `(not set)`. Do not invent proof points.

4. Finish with: "Done. Run /connectsaver:triage each morning."
