# Actual Budget + SimpleFIN + an AI agent, on Fly.io

A self-hosted household budget for two people:

- **[Actual Budget](https://actualbudget.org)** sync server, hosted on [Fly.io](https://fly.io).
- **[SimpleFIN Bridge](https://bridge.simplefin.org)** pulls transactions from US banks into Actual.
- **A small, mostly deterministic agent** runs nightly. It cleans merchant names,
  categorizes transactions, and logs every change it makes. It calls a language
  model (via [OpenRouter](https://openrouter.ai)) only for subjective decisions.

Target cost: SimpleFIN's yearly fee, with hosting inside Fly.io's Free plan.

> Status: planning. Nothing is deployed yet. See [docs/phases.md](docs/phases.md).

## Docs

| Doc | What it covers |
|---|---|
| [docs/phases.md](docs/phases.md) | Phases: goals, requirements and verifiable expectations |
| [docs/decisions.md](docs/decisions.md) | Product and architecture decisions, and why |
| [docs/requirements/agent.md](docs/requirements/agent.md) | Agent product requirements by version |

Docs record requirements and decisions only. How each phase is built is up to
its implementer; see the code for that.

## Using this for your own budget

This repo is public so others can reuse the setup. It must never contain secrets
or budget data. App names, URLs and model choices are configuration, so a fork
only needs its own values.

## License

MIT, see [LICENSE](LICENSE).
