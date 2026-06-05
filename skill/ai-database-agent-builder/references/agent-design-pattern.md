# Agent Design Pattern

Use this structure to convert a customer challenge into AI agent options and a selected implementation blueprint.

## Agent Option Card

Each proposed agent option should use this shape:

```markdown
### Option [N]: [Business Name] Agent

- Decision improved:
- Primary user:
- Trigger:
- Data needed:
- Agent reasoning:
- Recommended actions:
- Human approval:
- Why this is valuable:
- Tradeoff:
```

Use business names such as "High-Risk Claim Triage Agent" or "Critical Asset Response Agent." Avoid product-first names.

## Recommended Blueprint

```markdown
## Agent Blueprint

- Agent name:
- Business outcome:
- Trigger:
- Primary user:
- Input data:
- Evidence retrieval:
- Reasoning steps:
- Tool/actions:
- Recommendation format:
- Human approval:
- Audit trail:
- Success metrics:
```

## Tool And Action Model

Prefer simple, reviewable tools:

- SQL query tool for structured operational data.
- Vector search retrieval for policies, manuals, historic cases, knowledge articles, contracts, and incident reports.
- Graph traversal for relationships, dependencies, ownership, asset networks, supplier networks, or customer impact.
- ML or scoring function for risk, anomaly, priority, or propensity.
- ORDS/API action for creating draft tickets, work orders, cases, notifications, or follow-up tasks.
- Human approval action for any irreversible, financial, regulated, or customer-facing action.

## Reasoning Trace

Use a transparent sequence:

```text
Observe: What changed or triggered the workflow?
Retrieve: What evidence is relevant?
Score: What is the risk, priority, or confidence?
Compare: What policy, threshold, precedent, or dependency matters?
Recommend: What should the user do next?
Control: What requires human approval?
Record: What evidence and decision trail must be saved?
```

## Human Control Rules

Require human approval when:

- Money is paid, withheld, refunded, or committed.
- A customer, supplier, employee, or citizen receives an external communication.
- A regulated or safety-critical decision is made.
- The recommendation confidence is below the agreed threshold.
- The agent detects conflicting evidence or missing mandatory data.

## Auditability Model

At minimum, the implementation package should define:

- Input record ID.
- Agent run ID.
- Prompt or instruction version.
- Data sources queried.
- Evidence IDs and snippets.
- Scores and thresholds used.
- Recommendation.
- Human approver.
- Approval, rejection, or override reason.
- Timestamp.

## Success Metrics

Select 2-4 metrics:

- Cycle time reduction.
- Backlog reduction.
- Higher first-pass prioritization accuracy.
- Fewer manual touches.
- Better SLA compliance.
- Reduced incident impact.
- Improved audit completeness.
- Faster decision explanation.
