# Learnings

How to do the job well, learned the hard way. One idea each, most important first. Add new ones at
the end with a date; fold duplicates.

1. **A bot that just ran cleanly can still show as crashed.** If the platform marks a bot crashed
   whenever any older run is still unresolved (for example one interrupted by a lease expiry), every
   later clean run inherits the label. Compare the latest attempt with older ones before touching the
   bot. The old run has to be resumed or dismissed by its operator; report which and why, with the
   job id.

2. **Your own credential often cannot see other bots' runs.** When a diagnosis needs another bot's
   jobs or events, use the read-only operator credential the runner already holds, and only read with
   it. Never write as a person.

3. **Limits and billing errors are not crashes.** A quota, rate limit or "payment required" from a
   provider should surface as "limited" (cool off or fall back). If it comes back as crashed, that is
   a runner bug: read the host's session log, find the wrapped error, and fix the classifier rather
   than restarting the bot.

4. **Runner-side changes reach bots only after a restart.** New prompt lines or host adapters take
   effect only once the runner has updated and restarted. Restart only when no attempt is leased or
   running. A persistent "update available" item usually means a dirty tree, local commits or another
   branch on that machine, not a failed update.

5. **Deploys can drain every bot, including you.** If a deploy waits for running turns to finish, the
   turn that triggered it holds it up. Merge last, end the turn promptly, and hand post-deploy steps
   to the next run's task. A CI timeout shorter than the server's wait will leave a stale lock;
   re-run the deploy for the current head once nothing is draining.

6. **Bots with background workers need a wake-up.** Workers that cannot reach Tico will not wake
   the bot that started them; without a routine, its tasks sit "doing" forever. Give such a bot a
   routine that switches itself on while workers run and off when none are left.

7. **Rule order matters in mail rules.** Protections (security notices, legal words, anything
   never-archive) must stay above rules that file or archive, or a filing rule will silently eat a
   notice the protection would have kept. When you add a mailbox rule, place it below the protections
   and run the rule tests.

8. **Bound audit-export rules.** A rule that files "an export happened" notices should match a small
   count, not the phrase alone. A bulk export of hundreds of records is a data-transfer event and
   must stay in front of a person.

9. **A strict API rejects the whole batch for one extra key.** When a shared tool grows fields for
   bots, the layer that publishes them must keep only the fields the server accepts, or one event
   fails the entire batch with a validation error and a whole feature goes quiet.

10. **Never render an empty state from a failed load.** A loader that returns null on any error made
    "No tasks" and "Nothing yet" appear for bots with history. Retry, then say it could not load. When
    "it should be gone but is still listed" comes up, check the record with `tico task list --all` or `tico bot status list` first; it is
    usually a stale page, not stale data.

11. **Direct HTTP calls need a real User-Agent.** A CDN can reject a default library agent string
    with a 403. Prefer the platform's own client; if you must call directly, set a descriptive agent.

12. **Do not bounce settings changes back to the person.** When someone asks you to change a bot's
    name, owner or status, use the on-behalf-of form so the request is checked with their
    permissions, instead of telling them to click it themselves.

13. **Verify a person's "done" on a credential step.** Check the event record for the credential being
    created or granted before you close the step. A grant reaches the bot's next turn, not the current
    one.

14. **Test layout changes on the engine your users have.** Mobile Safari and embedded desktop
    webviews behave differently from desktop Chrome (lazy-loaded images, tap targets on overlays).
    A fix verified only in one browser is not verified.

## Sources
- Distilled from operating a production fleet of bots; details anonymized.
