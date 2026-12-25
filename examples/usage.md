# Usage examples — OntoRamp Decision Intelligence

Once connected (see [`../llms-install.md`](../llms-install.md)), an agent can call these tools. Inputs are realistic; outputs are described conceptually.

## `find_decision_precedent` *(Free)*

Before making a call, look up what's been decided before.

```jsonc
{ "name": "find_decision_precedent", "arguments": {
  "query": "Choosing a vendor for customer-data storage"
}}
```

Returns prior decisions relevant to the topic — what was decided, by whom, and the context — so an agent doesn't re-litigate settled matters.

## `log_decision` *(paid key with write access)*

Record a consequential decision so it becomes part of the auditable trail.

```jsonc
{ "name": "log_decision", "arguments": {
  "decision_text": "Adopt Postgres (not DynamoDB) for the billing service",
  "decision_type": "architecture_change",
  "context": "Relational integrity + existing ops expertise",
  "authority_claimed": "Platform architecture review"
}}
```

`decision_type` is required here and in `evaluate_decision`. It is one of `architecture_change`, `vendor_selection`, `budget_commitment`, `policy_change`, `system_integration`, `personnel_decision`, `initiative_approval`, `data_access` or `other`.

Returns a confirmation with the logged decision's identity. Each logged decision pre-seeds your governance graph.

## `evaluate_decision` *(Free)*

Check a proposed decision before committing.

```jsonc
{ "name": "evaluate_decision", "arguments": {
  "decision_text": "Grant the data-science team write access to production",
  "decision_type": "data_access"
}}
```

Returns a heuristic, advisory PASS / WARN / BLOCK signal over the authority context you supply, with plain-language hints. You make the final decision. Add `context` and `authority_claimed` to give it more to check.

## `request_assessment` *(all tiers, rate-limit exempt)*

```jsonc
{ "name": "request_assessment", "arguments": {
  "context_summary": "Assessing decision governance for our platform org"
}}
```

Returns a confirmation; the OntoRamp team follows up.

---

**Tiers at a glance:** Free key → `find_decision_precedent` + `evaluate_decision` + `request_assessment`, with a monthly allowance. Paid key with write access → also `log_decision`. Get a free key at [ontoramp.com/mcp](https://ontoramp.com/mcp).
