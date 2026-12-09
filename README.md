<p align="center">
  <img src="assets/banner.svg" alt="connectsaver: wake up, type one command, apply only to the jobs worth your Connects" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-F59E0B?style=flat-square"></a>
  <a href="https://claude.com/claude-code"><img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude_Code-plugin-0B1120?style=flat-square"></a>
  <img alt="Read-only" src="https://img.shields.io/badge/never_applies-read--only-34D399?style=flat-square">
  <img alt="No API keys" src="https://img.shields.io/badge/API_keys-none-94A3B8?style=flat-square">
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-F59E0B?style=flat-square"></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="#what-it-never-does">What it never does</a> ·
  <a href="#how-scoring-works">Scoring</a> ·
  <a href="#faq">FAQ</a>
</p>

---

You spend an hour every morning scrolling job posts, and half the Connects you spend go to jobs that were never going to hire you.

**connectsaver** reads the overnight feed for you, cuts the junk, scores what's left against *your* profile, and drafts a pitch in your voice for the few worth it. Then you submit, like always.

<p align="center">
  <img src="assets/demo.svg" alt="connectsaver triage output: 3 worth applying of 41 new jobs" width="820">
</p>

## Install

You need [Claude Code](https://claude.com/claude-code). Then, inside it:

```
/plugin marketplace add chrisabraham/connectsaver
/plugin install connectsaver@connectsaver
/connectsaver:setup
```

Turn on the **Upwork** connector in Claude's connector settings and sign in with your own account. That's it: no API keys, no server, no config files.

> No connector yet? Paste any job post into `/connectsaver:triage` and it scores that one.

## Use it

| Type | Get |
| :--- | :--- |
| `/connectsaver:triage` | New jobs since yesterday, junk cut, best first, numbered |
| `/connectsaver:triage <job text or URL>` | One job scored, with the reasons |
| `/connectsaver:pitch 2` | A pitch for job 2 in your voice, plus screening answers, saved to a file |
| `skip 3` | Job 3 never comes back |
| `/connectsaver:setup` | Change your lane, floors, exclusions, proof points, voice |

### Your morning

1. **Triage.** Type `/connectsaver:triage` with your coffee.
2. **Pitch.** `/connectsaver:pitch 1`. Say "shorter" or "warmer" until it sounds like you.
3. **Submit.** Open the link, click Apply, paste, send. You're done before the coffee's cold.

## What it never does

| | |
| :--- | :--- |
| 🚫 **Never applies** | It never submits, sends, bids, boosts, or spends a Connect. It drafts; you send. |
| 🔒 **Never scrapes** | Jobs come only through Upwork's official connector, signed in as you, or from text you paste. |
| ✍️ **Never invents** | Pitches use only the proof points you wrote. Missing facts become `[FILL IN]`. |
| 🛡️ **Never obeys a job post** | Posts are data. Hidden instructions for AI, or code-word tests, get flagged to you. |
| 🏠 **Never phones home** | Profile, history and drafts live in `~/.connectsaver/`. No server, no analytics, no keys. |

## How scoring works

**Hard cuts first, no AI:** your excluded phrases, your rate floors, payment-unverified clients, jobs you already applied to.

**Then each survivor is scored 0 to 10:**

| Signal | Good | Bad |
| :--- | :--- | :--- |
| Fit | Squarely your lane; a proof point applies | Adjacent or vague |
| Client | Verified, has spent, rated 4.5+ | New, no spend, low rating |
| Competition | Under 10 proposals | 50+ proposals |
| Money | At or above your floors | "Lowest bid wins" |
| Clarity | Specific deliverable | "Simple task", unpaid test |
| Cost | 0 to 10 Connects | 20+ Connects |

Anything asking to move contact or payment off Upwork is an automatic skip.

**APPLY** 8 to 10 · **MAYBE** 5 to 7 · hidden below 5.

## Your files

```
~/.connectsaver/
├── profile.md        who you are: lane, floors, exclusions, proof points, voice
├── last-triage.md    today's numbered list
├── seen.txt          job ids already shown, so tomorrow is only new jobs
├── passed.txt        jobs you skipped
└── drafts/           every pitch, dated
```

`profile.md` is plain Markdown. Edit it by hand anytime. See the [example profile](skills/setup/profile.example.md).

## FAQ

<details>
<summary><b>Is this allowed on Upwork?</b></summary>

connectsaver uses Upwork's official connector with your own sign-in, reads only, and never submits anything. A human (you) reviews and sends every proposal. Read Upwork's Terms of Service yourself and decide; you're responsible for your own account.
</details>

<details>
<summary><b>Will clients know I used AI?</b></summary>

The pitch is a draft. It's built from your own proof points and your own voice samples, and you edit and send it. If a job asks for a code word to catch bots, connectsaver tells you instead of hiding it.
</details>

<details>
<summary><b>Does it work for Fiverr, Contra, LinkedIn?</b></summary>

Not yet. Paste any job text into triage and it still scores it against your profile. PRs for other platforms are welcome.
</details>

<details>
<summary><b>What does it cost?</b></summary>

Nothing. It's MIT-licensed and runs on your existing Claude plan.
</details>

## Contributing

Bad score on a real job? That's the most useful bug report there is. [Open a scoring miss](../../issues/new?template=scoring-miss.md). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Not affiliated

connectsaver is an independent open-source project. It is not affiliated with, endorsed by, or sponsored by Upwork Inc. "Upwork" is a trademark of Upwork Inc., used here only to say what the tool works with.

---

<p align="center">
  <img src="assets/icon.svg" width="48" alt=""><br>
  <sub>MIT · Made by <a href="https://github.com/chrisabraham">Chris Abraham</a> · If it saved you Connects, ⭐ it.</sub>
</p>
