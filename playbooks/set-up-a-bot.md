# Set up a bot

Triggered by a task that asks for a new bot. One bot per task. Budget 30 minutes. The outcome is a
repository in {{company_name}}'s GitHub organization (`{{github_org}}/emp-<slug>`) that passes its
readiness check, holds instructions the owner recognizes as what they asked for, and a task note
that tells them the one thing to read before they activate it. You never activate it yourself.

## 1. Read the task
    hub task show <id>

The task names the slug, the template, and the display name, and carries the owner's reviewed
instructions and the onboarding answers. If any is missing, ask once with `hub task ask <id>` and
stop. Never invent a slug: it is the repository name, the `name:` in `employee.yaml`, and the label
on every task the bot ever gets. Renaming later is real work.

Check the slug is free: if `emp-<slug>` already exists, stop and ask whether this is a rename, a
second bot, or a mistake. Never overwrite a repository.

## 2. Create the repository
    hub bot create <slug> --template <template> --name "<Display>"

That materializes the repository from the template, fills the company's names into the
placeholders, writes `knowledge/company.md`, and seeds the template's schedules into the hub as the
bot's first routines. Read what it produced before changing anything; the template is a starting
point, not the answer. From here on a routine is changed with `hub routine set`.

## 3. Put the real instructions in
If the task carries the owner's reviewed instructions, replace `AGENTS.md` with them, keeping the
template's section order (`## Role`, `## Owns`, `## Never without approval`) and at least one real
bullet under `## Owns`. If not, tailor the template to the onboarding answers. Three things must be
true and specific: what the company does, what arrives where (the bot's input), and what never
happens without a person, named concretely. Cut every line that is not true for this company. A vague
line left in is worse than a missing one, because the bot will act on it.

Do the same pass over `employee.yaml`: display name, labels, and a schedule only if the owner asked
for one. Leave `outbound_send: false`. Choose nothing for runtime and model that the owner has not
chosen; if the task does not say, ask.

## 4. Declare access, do not create it
List each service the bot needs under `access:` with the narrowest `can:` list (usually
`[read, draft]`), and the *name* of the environment variable that will carry the credential. The
operator puts the value on the machine. A credential that does not resolve is not yours to create:
name the variable on the task and say who supplies it.

## 5. Check it
    hub bot check <slug>

Fix every failure: missing `state.md`, `AGENTS.md` identical to the template, empty `## Owns`, a
`name:` that is not the slug, a schedule that would be refused. A warning may stand if the note says
what it is and why it is acceptable now.

## 6. Commit and push
Commit with a one-line message such as `Set up <slug> from the <template> template`. Nothing in the
commit may contain a credential value. Push the branch; do not merge to the default branch of a
shared repository unless merging is enabled in `memory/decisions.md`.

## 7. Record it and finish
Add the bot to `knowledge/fleet.md` (slug, purpose, template, owner, what is unfinished). Then:

    hub task update <id> --status done --note "..."

The note says, in order: the repository path, what you changed from the template, the readiness
result with anything still warning, and the one thing the owner should read before activating,
usually `## Never without approval`. The bot stays `planned` until the owner activates it.

## When it goes sideways
- **The template does not fit the job.** Set up from the closest one, say which parts you wrote from
  nothing, and suggest what a better template would contain.
- **The check fails on something outside the repository** (a runtime not installed, a profile with no
  sign-in). That is the operator's to fix. Record the exact failing line and finish; do not work
  around it.
