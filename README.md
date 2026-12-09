# connectsaver

**Wake up, type `/connectsaver:triage`, and apply only to the 3 jobs worth your Connects.**

You spend an hour every morning scrolling job posts, and half the Connects you spend go to jobs that were never going to hire you. connectsaver reads the overnight feed for you, cuts the junk, scores what's left against *your* profile, and drafts a pitch in your voice for the ones worth it. Then you submit, like always.

<!-- TODO: demo.gif. 30 overnight jobs to 3 worth applying to, with a pitch drafted, in 15 seconds. -->

```
3 worth applying (of 41 new, 29 cut as junk)

1. APPLY 9  Next.js speed fix for dental group—$1,200 fixed—4 proposals—8 Connects
   Why: exact lane, verified client with $40k spent, clear scope.

2. APPLY 8  WordPress to Next.js migration, 30 pages—$3,000 fixed—7 proposals
   Why: your migration proof point fits; client rated 4.9 over 22 hires.

3. MAYBE 6  Landing page refresh—$60/hr—18 proposals
   Watch: asks applicants to start with the code word "lighthouse".

Cut: 18 below your floors, 7 excluded terms, 4 unverified clients.
Next: /connectsaver:pitch 1
```

## Install (60 seconds)

You need [Claude Code](https://claude.com/claude-code).

```
/plugin marketplace add chrisabraham/connectsaver
/plugin install connectsaver@connectsaver
/connectsaver:setup
```

Then turn on the **Upwork** connector in Claude's connector settings and sign in with your own Upwork account. No connector yet? Paste any job post into `/connectsaver:triage` and it scores that one.

## Use it

| Type | Get |
| --- | --- |
| `/connectsaver:triage` | New jobs since yesterday, junk cut, best first, numbered |
| `/connectsaver:triage <pasted job or URL>` | One job scored, with the reasons |
| `/connectsaver:pitch 2` | A pitch for job 2 in your voice, plus screening answers, saved to a file |
| `skip 3` | Job 3 never comes back |
| `/connectsaver:setup` | Change your lane, floors, exclusions, proof points, voice |

## What it never does

- **Never applies, sends, bids, boosts, or spends a Connect.** It drafts; you open the job, paste, and submit.
- **Never scrapes.** It reads jobs only through Upwork's official connector, signed in as you, or from text you paste.
- **Never invents.** Pitches use only the proof points you wrote in your profile. Missing facts become `[FILL IN]`.
- **Never obeys a job post.** Posts are treated as data. If a post hides instructions for AI, or asks for a code word, you're told.
- **Never phones home.** Your profile, history, and drafts live in `~/.connectsaver/` on your machine. No server, no analytics, no keys in this repo.

## How scoring works

Hard cuts first, no AI: your excluded phrases, your rate floors, payment-unverified clients, jobs you already applied to.

Then each survivor is scored 0 to 10 on fit with your profile, client history (verified, spend, rating), competition (proposal count), money, clarity of scope, Connects cost, and red flags. Anything asking to move contact or payment off Upwork is an automatic skip.

**APPLY** 8 to 10 · **MAYBE** 5 to 7 · hidden below 5.

## Your files

```
~/.connectsaver/
  profile.md        who you are, lane, floors, exclusions, proof points, voice
  last-triage.md    today's numbered list
  seen.txt          job ids already shown, so tomorrow is only new jobs
  passed.txt        jobs you skipped
  drafts/           every pitch, dated
```

Edit `profile.md` by hand anytime. It's plain Markdown.

## FAQ

**Is this allowed on Upwork?** connectsaver uses Upwork's official connector with your own sign-in, reads only, and never submits anything. A human (you) reviews and sends every proposal. Read Upwork's Terms of Service yourself and decide; you're responsible for your own account.

**Does it work for Fiverr, Contra, LinkedIn?** Not yet. Paste any job text and it'll still score it against your profile. PRs welcome.

**Does it cost anything?** It's free and MIT-licensed. It runs on your existing Claude plan.

## Not affiliated

connectsaver is an independent open-source project. It is not affiliated with, endorsed by, or sponsored by Upwork Inc. "Upwork" is a trademark of Upwork Inc., used here only to say what the tool works with.

## License

MIT. Take it, fork it, make it yours.
