# Knowledge

Agent Ops' standing documentation of the fleet it looks after. Not a log: the current answer to
"what does this company run, what is healthy, and what keeps breaking?"

## Files Agent Ops keeps

- `company.md`: what the company does, what arrives where, and which work bots handle. Every bot
  Agent Ops sets up inherits from it.
- `fleet.md`: each bot's repository, computer, tools, routines, and known failure modes.
- `checks.md`: repeatable checks Agent Ops runs before reporting a change as done.

If Agent Ops were replaced tomorrow, anything the next bot engineer needs on day one belongs here.
