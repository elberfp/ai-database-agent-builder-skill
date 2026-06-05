# Oracle AI Database 26ai Execution Runbook

Use this runbook before generating implementation steps or starter SQL. Keep scripts as reviewable skeletons unless the user provides an actual schema and environment.

## Implementation Package Structure

Recommend this local structure for generated assets:

```text
[agent-name]-26ai-package/
  README.md
  sql/
    00_prereq_checks.sql
    01_tables.sql
    02_seed_sample_data.sql
    03_vector_indexes.sql
    04_agent_views.sql
    05_agent_package.sql
    06_audit_tables.sql
    07_validation_queries.sql
  prompts/
    agent-system-instructions.md
    approval-policy.md
  runbook/
    execution-runbook.md
```

## Prerequisite Checks

Generate checks that help the customer confirm:

- Connected database user and service.
- Required privileges for creating tables, views, packages, indexes, and network/API integrations.
- Whether vector search, graph queries, ORDS, Select AI, or model credentials are configured in the target environment.
- Which objects are examples versus objects mapped to the customer's real schema.

Do not assume cloud credentials, model credentials, ORDS modules, or production schemas exist.

## Starter SQL Skeleton Pattern

Use SQL skeletons with explicit placeholders:

```sql
-- Replace schema, table, column, credential, profile, and endpoint names before execution.

select user as connected_user from dual;

-- Example audit table. Adapt naming and retention policy.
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

## Vector Search Placeholder

Use this only as a pattern. The customer must map it to actual document tables and embedding configuration.

```sql
-- Placeholder pattern for evidence retrieval.
-- Replace VECTOR_DISTANCE inputs with the embedding column and query embedding used in the target environment.
select
  document_id,
  title,
  source_type,
  excerpt,
  vector_distance(embedding, :query_embedding, cosine) as distance
from customer_evidence_documents
order by distance
fetch first 5 rows only;
```

## Graph Or Relationship Query Placeholder

Use standard SQL or graph syntax based on what is configured in the environment. When unsure, keep the relationship query as SQL over relationship tables.

```sql
-- Placeholder relationship query for dependency or impact analysis.
select
  parent_entity_id,
  child_entity_id,
  relationship_type,
  criticality
from customer_entity_relationships
where parent_entity_id = :source_entity_id
order by criticality desc;
```

## Agent Package Skeleton

Use PL/SQL package skeletons for deterministic orchestration when appropriate:

```sql
create or replace package customer_agent_pkg as
  procedure run_agent(
    p_source_record_id in varchar2,
    p_agent_run_id out varchar2
  );

  procedure record_human_decision(
    p_agent_run_id in varchar2,
    p_decision in varchar2,
    p_reason in varchar2
  );
end customer_agent_pkg;
/
```

Implementation bodies should be generated only when the customer schema and tool choices are known.

## Execution Order

1. Review assumptions and replace placeholders.
2. Run prerequisite checks.
3. Create example or mapped tables.
4. Load safe sample data or map existing customer data.
5. Create indexes, views, and helper packages.
6. Configure retrieval, scoring, and action tools.
7. Run validation queries.
8. Run one controlled agent scenario.
9. Review audit records and human approval workflow.
10. Decide whether to extend, connect to production-like data, or stop.

## Validation Scenarios

Always generate at least three:

- Happy path: clear evidence, high confidence, normal human approval.
- Escalation path: missing data, low confidence, or conflicting evidence.
- Control path: agent recommendation requires human approval before any external action.

## Final Safety Statement

Every generated package should include:

```text
This package is a starter implementation. Review all placeholders, privileges, data mappings, model credentials, network access, security policies, and approval controls before running in a shared or production environment.
```
