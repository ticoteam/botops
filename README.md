# Agent Ops (`ticoteam/botops`)

The default bot engineer included in every [Tico](https://tico.dev) install. Agent Ops builds,
places, diagnoses, and maintains the rest of your company's AI employees in Git repositories.

- **Source & server:** [ticoteam/tico](https://github.com/ticoteam/tico) (Apache 2.0)
- **Docs:** [tico.dev/docs/bots](https://tico.dev/docs/bots)

## What Agent Ops does

| Job | Playbook |
| --- | --- |
| Build a new bot from scratch | `playbooks/build-me-a-bot.md` |
| Set up a bot's repository and go live | `playbooks/set-up-a-bot.md` |
| Run a fleet health check | `playbooks/health-check.md` |
| Diagnose a failed run | `playbooks/diagnose-a-failed-run.md` |
| Change a bot's model or computer | `playbooks/change-model-or-computer.md` |
| Connect a tool or share a credential | `playbooks/connect-a-tool.md`, `playbooks/share-a-credential.md` |
| Set up mail or turn on sending | `playbooks/set-up-mail-for-a-bot.md`, `playbooks/turn-on-sending.md` |

## Repository layout

```text
AGENTS.md         operating instructions, approval rules, and run lifecycle
bot.yaml          slug, display name, labels, read access, and declared tools
knowledge/        company context, fleet notes, and recurring checks
memory/           durable decisions and lessons learned
playbooks/        step-by-step procedures and `tico` CLI reference
skills/           reusable skills (instructions, verification, wake-ups)
reports/          published reports and audit outputs
software/         small scripts and checks Agent Ops maintains for itself
```

## Using this repository

Every Tico install sets up Agent Ops automatically as `<your-org>/bot-agent-ops` from Tico's
built-in catalog (`templates/catalog/agent-ops/`). You can also inspect or adapt this repository
directly as a reference, and verify any bot repository with:

```bash
tico bot check agent-ops
```

## License

Apache-2.0. See `LICENSE`.
