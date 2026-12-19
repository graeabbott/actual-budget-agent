# Phases

Each phase states a goal, requirements and verifiable expectations. How to meet
them is up to whoever implements the phase. A phase is done when every
expectation can be shown to hold. Architecture decisions are in
[decisions.md](decisions.md).

## Phase 0: Repo and accounts

**Goal:** a public home for the project and the accounts it depends on.

**Expectations**
- [ ] A public GitHub repo holds the phases, decisions and requirements.
- [ ] A Fly.io account with a card on file is on the Free plan.
- [ ] An OpenRouter API key exists and has answered a test request.
- [ ] SimpleFIN Bridge is paid for. *(done)*

## Phase 1: Actual server

**Goal:** both partners use one Actual budget from any device over HTTPS.

**Requirements**
- Runs on Fly.io (D-003) using Actual's official server, pinned to a known version.
- Budget data survives restarts and redeploys, and has automatic backups.
- Reachable by the agent over Fly's private network.
- Fits within the Fly Free plan together with the agent.
- No secrets in the repo. A fork can deploy its own copy by changing configuration only.

**Expectations**
- [ ] The budget loads over HTTPS on both partners' devices.
- [ ] A change made on one device appears on the other.
- [ ] After a machine restart, the budget is unchanged.
- [ ] Memory stays comfortably under the limit in normal use and during a bank sync.
- [ ] A backup exists and restoring it has been tried once.
- [ ] Monthly cost is known and within budget.

## Phase 2: Bank data

**Goal:** bank and card transactions arrive in Actual automatically via SimpleFIN.

**Requirements**
- Bank credentials are entered only on SimpleFIN's site; the SimpleFIN token is stored only in Actual.
- Accounts SimpleFIN cannot reach (expected: the car loan) are tracked without it.

**Expectations**
- [ ] Each linked account's balance matches its institution.
- [ ] Repeated syncs create no duplicate transactions.
- [ ] Which accounts did and did not connect is recorded in the repo, without account numbers.
- [ ] How much history the first sync provided is recorded (affects anomaly detection).

## Phase 3: Agent v1, live

**Goal:** new transactions get clean merchant names and categories every night with
no human work, and every change can be audited and undone.

Requirements: [requirements/agent.md](requirements/agent.md) (v1).

**Expectations**
- [ ] Runs on a schedule without anyone starting it.
- [ ] After a run, new transactions have cleaned payees and categories.
- [ ] Every change in Actual made by the agent is identifiable there and appears in its log, and vice versa.
- [ ] Undoing a run restores every field it changed (tried once on purpose).
- [ ] An action not on the allowlist is refused and logged.
- [ ] Each run's model usage (calls, tokens, cost) can be inspected.
- [ ] Demonstrated against a synthetic budget before touching the real one.

## Phase 4: Observability and evals

**Goal:** we can see what the agent did, why, and at what cost, and compare models
or prompts on real outcomes. Built alongside phase 3.

**Expectations**
- [ ] For any run, the full context sent to the model, its response, tokens, cost and latency can be inspected.
- [ ] Human corrections to agent changes are captured automatically as labeled examples.
- [ ] Alternative models or prompts can be scored against those examples for accuracy and cost without touching the live budget.
- [ ] Trends over runs are visible: correction rate, share of work done by rules / deterministic code / the model, cost per month.

## Phase 5: Agent v2, anomalies

**Goal:** unusual spending is surfaced without us looking for it.
Requirements: [requirements/agent.md](requirements/agent.md) (v2).

**Expectations**
- [ ] Flagged transactions are visible in Actual with the reason.
- [ ] Dismissing a flag is captured as feedback.
- [ ] False-alarm rate is measured and tuned down over time.

## Phase 6: Agent v3, learning and extras

**Goal:** the agent needs the model less over time and keeps the rule set healthy.
Requirements: [requirements/agent.md](requirements/agent.md) (v3).

**Expectations**
- [ ] The share of transactions handled by rules rises over time.
- [ ] Human corrections lead to rule changes so the same mistake does not recur.
