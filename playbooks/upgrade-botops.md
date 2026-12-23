# Upgrade BotOps and the other bots

Triggered by a task that asks to bring a bot up to a newer version of its template, or by the owner
saying a new BotOps template is out. Budget 45 minutes per bot. The outcome is a bot that behaves
the same on the work it already does, with the new template's improvements merged in.

## 1. Read the task and pick the scope
    hub task show <id>

Which bots? Default to BotOps itself first, then one bot at a time. Never upgrade the whole fleet
in one change.

## 2. Find what changed upstream
Your repository was created from the template `ticoteam/botops` (or another template source the
task names). Add it as a read-only remote and read the diff, do not merge blindly:

    git remote add template https://github.com/ticoteam/botops.git   # once
    git fetch template
    git log --oneline HEAD..template/main
    git diff HEAD...template/main -- . ':!memory' ':!knowledge' ':!state.md'

Upstream never overwrites `memory/`, `knowledge/`, `state.md`, or `employee.yaml` values this
company set (schedules, access, labels, runtime and model). Those are yours.

## 3. Merge deliberately
For each changed file, decide: take it, take it with this company's placeholders re-filled
(`{{company_name}}`, `{{owner_email}}`, `{{github_org}}`), or skip it because the company customized
that part. Keep dated exceptions and standing rules the owner added; if an upstream rule
contradicts one, ask the owner on the task instead of choosing.

Work on a branch, `upgrade-<date>`, in a separate worktree so a running bot is not disturbed.

## 4. Check
    hub bot check <slug>

Then read the merged `AGENTS.md` once in full, as the bot will: no contradictions, no leftover
`{{...}}`, `## Owns` still specific to this company. For BotOps itself, confirm the two sweep
routines still exist (`hub routine list --owner botops`).

## 5. Land it
Open a pull request with the diff summary and the check result. Merge only if merging is enabled in
`memory/decisions.md` (for this repository, your own, after checks pass); otherwise put the pull
request on the task and ask the owner. Never force-push.

## 6. Record and finish
Update `knowledge/fleet.md` with the template version each bot now follows, and add a dated line to
`memory/decisions.md`. Finish the task with the pull request link, what you took, what you skipped and
why, and what remains unverified until the next scheduled run.
