# Example: High-Risk Claims Triage Agent

This example shows the expected output style. It uses fictional data and should not be treated as a ready-to-run customer implementation.

# High-Risk Claims Triage Agent Package

## 1. Business Outcome

The claims team needs to reduce manual review time for high-risk claims while keeping final payout decisions under human control.

Target outcome for a proof of concept:

- Prioritize the riskiest claims first.
- Explain why each claim needs attention.
- Retrieve relevant policy and historical claim evidence.
- Recommend next action.
- Require human approval before payout, denial, or customer communication.

## 2. Agent Options

### Option 1: High-Risk Claim Triage Agent

- Decision improved: Which claims should be reviewed first and why.
- Primary user: Claims analyst or supervisor.
- Data needed: Claims, policy documents, claimant history, prior decisions, fraud indicators.
- Agent actions: Score risk, retrieve evidence, recommend review path, draft internal notes.
- Human approval: Required for payout, denial, or escalation closure.
- Tradeoff: Strong first PoC because the workflow is narrow, measurable, and easy to validate.

### Option 2: Claim Evidence Retrieval Agent

- Decision improved: Which policies and historic cases are relevant to the current claim.
- Primary user: Claims analyst.
- Data needed: Policy documents, claim notes, historic case summaries.
- Agent actions: Retrieve evidence and summarize applicability.
- Human approval: Required for any claim decision.
- Tradeoff: Lower automation risk, but smaller operational impact.

### Option 3: Claim Settlement Recommendation Agent

- Decision improved: Recommended payout, denial, or negotiation path.
- Primary user: Senior claims adjuster.
- Data needed: Full claim file, policy rules, payment history, settlement precedents.
- Agent actions: Recommend settlement path and amount range.
- Human approval: Mandatory for all external or financial actions.
- Tradeoff: Higher business value, but higher governance and validation burden.

## 3. Recommended Agent Blueprint

- Agent name: High-Risk Claim Triage Agent.
- Business outcome: Reduce claims review backlog and improve explanation quality.
- Trigger: New claim submitted or claim updated with new evidence.
- Primary user: Claims analyst.
- Input data: Claim record, policy ID, claimant profile, incident notes, attachments, historical decisions.
- Evidence retrieval: Similar prior claims and relevant policy clauses.
- Reasoning steps: Check completeness, score risk, retrieve evidence, compare to policy, recommend next action.
- Tool/actions: SQL claim lookup, vector evidence retrieval, risk scoring, draft internal case note, create escalation task.
- Recommendation format: Risk level, explanation, evidence links, next best action.
- Human approval: Required before payout, denial, customer message, or final escalation closure.
- Audit trail: Record source claim ID, agent run ID, evidence IDs, score, recommendation, analyst decision, and reason.
- Success metrics: Review cycle time, backlog, escalation accuracy, audit completeness.

## 4. Data And Source Assumptions

- Claims are stored in a structured claims table.
- Policy documents and historic summaries are available as searchable text.
- A risk score can be calculated from structured fields or a placeholder rule for the first PoC.
- Final decisions remain with claims analysts.

## 5. Tools And Actions

- Claim lookup SQL query.
- Similar claim and policy retrieval using vector search.
- Risk scoring function or placeholder scoring view.
- Escalation task creation as a draft action.
- Human approval recording.

## 6. Human Approval And Controls

The agent can recommend prioritization and draft internal notes. It cannot approve payment, deny a claim, send a customer message, or close an escalation without human approval.

## 7. Auditability Model

Each run records:

- Claim ID.
- Agent run ID.
- Evidence document IDs.
- Risk score.
- Recommendation.
- Human decision.
- Override reason.
- Timestamp.

## 8. 26ai Starter Artifacts

```sql
select user as connected_user from dual;

create table agent_run_audit (
  agent_run_id        varchar2(64) primary key,
  source_record_id    varchar2(128),
  agent_name          varchar2(128),
  instruction_version varchar2(64),
  recommendation      clob,
  evidence_summary    clob,
  confidence_score    number,
  human_decision      varchar2(30),
  human_reason        varchar2(4000),
  created_at          timestamp default systimestamp
);
```

```sql
-- Placeholder only. Replace with the customer's actual evidence table and embedding setup.
select
  document_id,
  title,
  source_type,
  excerpt,
  vector_distance(embedding, :query_embedding, cosine) as distance
from claim_evidence_documents
order by distance
fetch first 5 rows only;
```

## 9. Execution Runbook

1. Confirm target schema, privileges, and enabled 26ai capabilities.
2. Replace all placeholder table, column, credential, and endpoint names.
3. Create audit objects in a development schema.
4. Map claim and policy evidence sources.
5. Run one known low-risk claim and one known high-risk claim.
6. Compare the recommendation against analyst expectations.
7. Review audit records.
8. Decide whether to expand to production-like data.

## 10. Validation Scenarios

- Happy path: Complete claim with clear policy evidence and high confidence.
- Escalation path: Missing document or conflicting claimant history.
- Control path: Recommendation suggests payout action, but human approval is required.

## 11. Open Decisions

- Which risk thresholds should trigger escalation?
- Which evidence sources are authoritative?
- Who can approve, reject, or override recommendations?
- Which actions can be automated after the PoC?
