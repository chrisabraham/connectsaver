# Security

connectsaver reads job posts written by strangers and feeds them to a model. That makes prompt injection the main risk: a job post that tricks the skill into doing something the user didn't ask for.

If you find a job post (or a crafted one) that makes connectsaver:

- call a tool that writes to Upwork,
- follow instructions hidden in the post,
- read or write files outside `~/.connectsaver/`,
- or put text into a pitch without telling the user,

please report it privately through [GitHub's private vulnerability reporting](../../security/advisories/new) rather than a public issue.
