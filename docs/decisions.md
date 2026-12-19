# Decisions

Product and architecture decisions, newest last. Each says what was decided and
why. Implementation choices not listed here are left to the implementer.

## D-001: Use Actual Budget (2026-12-18)
Free, open source, has bank sync and an API. Building a budgeting app from scratch rejected.

## D-002: SimpleFIN Bridge for bank data (2026-12-18)
Inexpensive, covers US banks, read-only. Plaid rejected on cost and limits;
GoCardless is closed to new signups; other providers are non-US. Accounts it
can't reach are tracked another way.

## D-003: Host on Fly.io (2026-12-19)
Fly's Free plan includes monthly usage with a card on file, enough for Actual
plus a scheduled agent, and lets the agent run next to Actual on a private network.
Rejected: PikaPods (Actual only, can't host the agent), a spare MacBook at home
(less reliable for everyday use from phones).

## D-004: Agent in TypeScript on Node.js (2026-12-19)
Actual's server has no API for budget data; its budget engine runs in the client,
and the official way to drive it from code is a Node library. Rejected: a wrapper
service plus an agent in another language (another app to run and secure).

## D-005: Deterministic pipeline; model only for subjective decisions (2026-12-19)
Predictable, cheap and testable. The model is a component of the pipeline, not
the thing driving it. Start basic and iterate.

## D-006: Act without approval, with audit and undo (2026-12-19)
The goal is no manual work. Trust comes from a complete change log, visible
marking of agent changes in Actual, and the ability to revert any run.

## D-007: Allowlist, not blocklist (2026-12-19)
By default the agent can do nothing. Each action it may take is explicitly
enabled. The model has no tools; code validates its output and decides what to apply.

## D-008: Agent records stay on our own infrastructure (2026-12-19)
The change log, traces and eval data are stored alongside the agent on Fly, not
in a third-party tracing service, because they contain financial data. Exporting
to a hosted tool can be reconsidered later.

## D-009: Model via OpenRouter, chosen by evals (2026-12-19)
Open-weight models via OpenRouter. At our volume, cost is negligible, so accuracy
on our own labeled corrections decides. The model must support structured output.

## D-010: Version order: names and categories, then anomalies, then learning (2026-12-19)
Clean merchant names improve categorization, so they come first. Anomaly
detection needs months of history, so it comes second.

## D-011: Public repo; docs record requirements and decisions only (2026-12-19)
Others may reuse the setup. Docs hold goals, requirements, expectations and
decisions, not step-by-step plans, so they don't go stale or misdescribe the
code. No secrets or real financial data are ever committed. MIT license.

## Open questions
- Actual end-to-end encryption on or off? (If on, the agent needs that password.)
- How anomalies reach us beyond Actual: email, push, or nothing?
