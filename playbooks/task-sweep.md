# Stuck-task sweep

Routine `task-sweep`, daily. One sweep finds stuck work across the fleet and moves it, instead of
one open-tasks run per bot. Fewer runs is the point: do not wake a bot unless its task can move.

## 1. List
    hub task stuck            # optionally --hours N

This returns every active bot's open work that has been untouched for 24 hours and waits on nobody:
no unanswered ask to a person, no open blocker, not a quiet task, and no run queued or running for
that bot. Private bots are never listed. A task a bot filed into a person's private thread can be
listed, but you cannot run or comment on it (the hub answers "This task is private"). Report it in
the finish line for that person to nudge or close; do not retry.

## 2. Decide, one task at a time
- **The bot can simply do it** (clear title and body, bot healthy): `hub task run <id>`. That starts
  a run with the task itself in the prompt.
- **Something keeps it stuck** (bot crashed or quarantined, missing credential, a runner problem,
  a playbook that points the wrong way): fix it if it is in BotOps scope (see `crash-sweep.md`),
  then `hub task run <id>`. Otherwise say what blocks it with `hub task comment <id> "<one line>"`.
- **It should not be done any more** (superseded, duplicate, stale): comment one line to the
  requester saying so. Only the requester closes it.

Never run the same task twice in a day. If the last sweep ran a task and it is still stuck, it is not
a nudge problem: find the cause with `diagnose.md`.

## 3. Finish
Finish the sweep task with one line: how many were stuck, how many you started, anything that needs
a person. Nothing stuck: say so in one line.
