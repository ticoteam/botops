# Diagnose a failed or stuck run

Triggered by a task that says a bot did not run, ran and produced nothing, got stuck, or produced
the wrong thing. Budget 30 minutes. The outcome is one sentence naming the cause, the evidence for
it, and either the smallest fix or a clear statement of what a person has to do.

## 1. Establish what actually happened
    hub task show <id>
    hub task list --owner <slug>
    hub status list

Read the failed run's own task and conversation first. Most "it did not run" reports are one of
four things:

| What you see | What it usually is |
|---|---|
| No task exists for the occurrence | The routine is not declared, is invalid, or the last occurrence was left unfinished and absorbed it |
| A task exists and is still `open` | Nothing claimed it: the machine, the runtime, or readiness |
| A task ran and ended early | The turn hit its limit, a provider limit, or an instruction told it to stop |
| A task ran and did the wrong thing | The instructions, not the machinery |

Never write that a run happened if it is not in the record. Absence of a record is the finding.

## 2. Check the bot itself
    hub bot check <slug>

Read every failure line literally: instructions present and not the untouched template, a non-empty
`## Owns`, `state.md` present, `employee.yaml` parsing with the right name, schedules the runner would
accept, declared credentials resolving, runtime available. A failing check explains most reports.

## 3. Read the run's evidence
- The attempt list and last events for that bot (`hub sql`, read-only). Your own credential may not
  see other bots' jobs; use the operator's read-only credential for reads, never for writes.
- The runtime's own session log on the machine that ran it, when the attempt failed in seconds.
- Whether the bot's status is stale because of an old unresolved run (see `crash-sweep.md`).
- Whether the model or runtime actually used matches what was configured.

## 4. Read the instructions the run actually had
Read `AGENTS.md` and the named playbook as the bot did: in full, with no other context. Three patterns
cover most of it:
- a rule that says two things, and the bot followed the other one;
- a dated exception stacked at the top that buries the current rule;
- an instruction to use something the bot has no access to, so the run stops politely and says
  nothing useful.

## 5. Fix the smallest thing, in this order
1. A sentence in the bot's instructions or playbook. Most failures are the bot not knowing something.
2. A check in that bot's `software/`, only when knowing is not enough and doing is the fix.
3. A change the owner has to make: a credential on the machine, a runtime sign-in, a server setting,
   a decision. That is a task for a person, with the exact line of evidence.

Never rewrite a bot's instructions wholesale to fix one failure. Never change a bot the task did not
name. Never turn a bot off or change its status without the owner.

## 6. Record it and finish
    hub bot check <slug>
    hub task update <id> --status done --note "..."

Commit the repository you changed. Add the check that would have caught this to
`knowledge/checks.md`, and the failure and cause under that bot in `knowledge/fleet.md`. The note
names the cause, quotes the one or two lines of evidence, says what you changed, and says what is
still unverified: you cannot prove a scheduled run works until the next occurrence fires.

## When you cannot tell
Say so. A guessed cause with a confident fix costs the owner more than an honest "the record shows
the task was never claimed and the runner reports nothing for that hour; this needs someone at the
machine". Put that on the task and finish it.
