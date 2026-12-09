# Contributing to connectsaver

Thanks for helping freelancers waste fewer Connects.

## The most useful contribution: scoring misses

When triage scores a real job wrong, [open a scoring miss](../../issues/new?template=scoring-miss.md). Include what it said, what it should have said, and why. Remove the client's name and anything identifying first.

## Changing the skills

connectsaver is three Markdown files: `skills/triage/SKILL.md`, `skills/pitch/SKILL.md`, `skills/setup/SKILL.md`. There's no code to build.

1. Fork, branch, edit.
2. Test locally: `claude --plugin-dir /path/to/your/fork`, then run the skill on a few real jobs.
3. Run `claude plugin validate .`
4. Open a PR describing the before and after on a real (anonymized) job.

## Lines we won't cross

PRs that do any of these will be closed:

- Submit proposals, send messages, spend or bid Connects, boost, or edit profiles.
- Scrape Upwork pages or drive a browser.
- Ask users for API keys, passwords, or tokens.
- Send user data anywhere off their machine.
- Invent claims in pitches, or promise guaranteed results.

## Style

Plain, direct English. Short sentences. Examples over explanations.
