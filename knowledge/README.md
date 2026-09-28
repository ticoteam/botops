# knowledge

BotOps' own documentation of the fleet it looks after. Not a log: the standing answer to "what do
we actually know about these bots?" Written for a fresh session of this bot, a person, or another
bot that lists this repository under `reads:`.

## How to write it

- One topic per file, named for the topic. Prefer updating a file over adding a new one.
- Plain markdown, short sections, real headings.
- Every file ends with a dated `## Sources` section, one line per source (a task, a run, a
  repository commit). A fact from one source carries its date inline.
- When two sources disagree, record both with their dates. Do not pick a winner.
- Never invent. If nobody measured it, there is no number.
- No secrets: no tokens, keys, passwords, or fragments of them, not even inside a quoted log line.

## Files BotOps keeps

- `company.md` - what the company does and what must never happen without a person. Written at
  install from the onboarding answers. Every bot BotOps sets up inherits from it.
- `fleet.md` - which bots exist, what each is for, which template it came from, what is unfinished
  about it, and what has gone wrong with it before.
- `checks.md` - the checks that have caught a real problem, so the next run runs them.

## knowledge/ vs memory/

`memory/learnings.md` is about how to do the job (the flag you keep forgetting, what a tool refuses
and why). `knowledge/` is about the domain (this company's bots). If it would still be true after
BotOps was replaced tomorrow, it belongs here.
