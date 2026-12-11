# Repost skills

Agent skills for building on [Repost](https://repost.sh). They teach a coding agent to design, plan, build and verify a Repost Send integration: the webhooks your product sends to its customers.

This repository is a read-only mirror. The source of truth is the Repost monorepo, and every change lands here from there.

## Install

With the Repost CLI, which asks which agents to install into and at which level:

```bash
repost skills install
```

Or directly with the `skills` installer:

```bash
npx skills add repost-sh/skills
```

## Skills

| Skill | Use it |
|---|---|
| `send-design` | First. Maps the state changes in your codebase, interviews you, and writes the design: events, payloads, publish sites, portal pages |
| `send-plan` | After the design is approved. Turns it into an ordered implementation plan |
| `send-implement` | Builds the plan task by task |
| `send-verify` | Proves the integration against its design, with real deliveries |
| `repost-send` | Reference for the `.repost` schema language and its commands |

## License

MIT
