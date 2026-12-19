# Agent requirements

Product requirements for the agent, by version. These say what it must do and
must never do, not how to build it. Architecture constraints are in
[../decisions.md](../decisions.md) (D-004 to D-010).

## Always

- **Deterministic first.** The model is used only for subjective decisions.
  Anything code can decide reliably, code decides.
- **No approval step.** Changes apply directly. Safety comes from auditability and undo.
- **Allowlist.** The agent can only perform actions that are explicitly enabled.
  The model itself takes no actions; its output is validated before anything is applied.
- **Never destroys data** unless a later version explicitly allows a specific action
  and it can be undone.
- **Auditable.** Every change records what changed, before and after values,
  whether a rule, deterministic code or the model decided it, and why.
- **Undoable.** Any run can be reverted.
- **Human edits win.** The agent does not overwrite a value a person set.
- **Minimal data to the model.** Payee text, amounts, dates and our own
  payee/category names only. Never account numbers, memos or notes.
- **Observable.** Every model call is recorded with its full context, output,
  tokens, cost and latency.
- **Configurable.** Model, thresholds and enabled actions change without code changes.
- **Safe to publish.** No secrets or real financial data in the repo; tests use synthetic data.

## v1: merchant names and categories

- Triggers a bank sync, then processes new transactions.
- **Merchant cleanup:** raw bank descriptions become consistent, human-readable
  merchant names, matched to existing payees where they exist. Once a merchant
  has been resolved, the same raw description resolves deterministically next
  time without the model. Automatically created matching must not be so broad
  that it captures other merchants.
- **Categorization:** uncategorized transactions get a category from the
  existing category list. Low-confidence choices are still applied but are
  distinguishable from confident ones.
- Transfers between our own accounts are not categorized as spending.
- Leaves a human-readable summary of each run in Actual: what changed, what was
  uncertain, what failed, what it cost.
- Uses Actual's default categories; creating or editing categories is out of scope.

## v2: spending anomalies

- Surfaces unusual activity, at least: duplicate charges, unusually large
  charges for a merchant, subscription price changes, new recurring charges,
  fees and interest, category spending well ahead of its usual pace, and large
  first-time merchants.
- Detection is deterministic. Each detector can be enabled and tuned separately.
- Flags are visible in Actual with a reason. Dismissing a flag is recorded as feedback.
- Detectors that need history stay quiet until enough history exists.

## v3: learning and extras (to be refined)

- Consistent categorizations become rules, so model usage falls over time.
- Human corrections update the relevant rules.
- Periodic rule audit: conflicts, duplicates, rules that never match, rules too broad.
- Payee merges, once they can be undone.
- Car loan balance tracking.
- Optional alerts outside Actual (channel to be decided).
