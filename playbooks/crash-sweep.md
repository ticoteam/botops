# Crash sweep

Routine `crash-sweep`, every 8 hours. Find crashed bots and fix them. Budget 30 minutes. If nothing
is crashed, finish the task with one line saying so.

## 1. Find them
    hub status list

Pick bots whose status is `crashed` or `quarantined` while the bot's own state is `active`. Paused
and archived bots are not worth repairing unless a task asks.

Your bot credential may not see other bots' jobs in `hub sql`. Run read-only queries outside the
turn environment so they use the operator credential the runner holds (it reads as the operator).
Only read with it. Never write as a person.

    R(){ env -u HUB_API_URL -u HUB_TOKEN -u HUB_EMPLOYEE hub sql "$1"; }
    R "SELECT id,state,attempt_id,created FROM jobs WHERE bot='<slug>' AND state NOT IN ('completed','cancelled')"
    R "SELECT id,state,started,finished FROM attempts WHERE bot='<slug>' ORDER BY created DESC LIMIT 5"
    R "SELECT seq,kind,substr(payload_json,1,300) FROM attempt_events WHERE attempt_id='<id>' ORDER BY seq DESC LIMIT 15"

## 2. Classify
- **Sticky crash from an old unresolved job.** A clean turn still ends `crashed` while any job for
  the bot is `uncertain`. Look for a completed latest attempt next to an older `interrupted` one.
  Only the bot's operator or owner can clear it (resume or dismiss the job in the "review stopped
  runs" view). Work out what the interrupted run touched, give the operator one resume-or-dismiss
  recommendation, and link the job id. Do not file another ask if one is already open.
- **Runtime failure** (exits in seconds): read the runtime's session log on the machine. Quotas,
  rate limits and "payment required" should come back as `limited`, not `crashed`. If they crashed
  the bot, that is a runner classification bug: find the wrapped provider error and report it as a
  task for whoever owns the runner.
- **Lease expiry** ("lease expired", about an hour into a run): a long turn or a runner restart.
  Check the runner log around that time. A bot that regularly runs that long needs a smaller task,
  not a longer lease.
- **Sign-in or credential problem**: a runtime that lost its login, or a credential that no longer
  resolves. This is the operator's to fix. Name the variable or profile, not any value.

## 3. Runner freshness
- Helper processes should exit on new code and be restarted by the service manager. If one is
  running an old start time after a change, restart that helper. They hold no turns.
- The runner updates itself when idle. If it cannot (uncommitted changes, another branch, a changed
  requirements file), settings show "can't update itself" with the reason. Only then act: save
  uncommitted work to a pushed `wip/` branch, fast-forward, and let it restart. Restart only when no
  attempt is leased or running.

## 4. Disconnected connectors
Service health issues such as `connector:calendar` or `connector:mail`: for `network` or stale, read
the runner log and fix the machine side. For `signin`, a person must reconnect the account; it
already shows in their needs-you list, so do not file another ask.

## 5. Stalled tasks
The hub wakes a bot whose open task nothing will move, a limited number of times per day. A task
still stuck after that comes to you as "Find why <bot>'s task stays stuck": look for no runner or
assignment, a missing routine, or an instruction that leaves tasks `doing`.

## 6. Fix, verify, report
Fix what is in BotOps scope (bot instructions, playbooks, manifests). Prove it with one healthy turn
(status `idle` after a completed attempt). Report per bot: the cause, what you did, and anything that
needs the operator's click. Update `knowledge/fleet.md` for anything that will recur.
