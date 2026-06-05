# AI Database Agent Builder Skill

Public skill package for helping customers design and generate executable AI agent starter assets for Oracle AI Database 26ai.

This package is intentionally customer-challenge-first. It helps a customer describe an operational problem, compare agent options, choose an agent pattern, and generate a practical implementation package that can be reviewed and adapted for a real 26ai environment.

## What This Skill Produces

When invoked in Codex or Claude, the skill guides the assistant to produce:

- Discovery questions for the business challenge.
- 2-3 candidate AI agent options with tradeoffs.
- A selected agent blueprint.
- Data and source assumptions.
- Tool/action design.
- Human approval points.
- Auditability model.
- SQL/script skeletons or clearly marked placeholders for Oracle AI Database 26ai.
- Execution and validation runbook.

The skill does not claim that an agent was deployed unless the assistant has actually connected to, executed against, and validated the target database environment.

## Install In Codex

1. Download or clone this repository.
2. Copy the skill folder into your local Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skill/ai-database-agent-builder ~/.codex/skills/
```

3. Restart Codex.
4. Start a new chat and use a prompt like:

```text
Use the ai-database-agent-builder skill to create AI agents for my Oracle AI Database 26ai environment. My business challenge is reducing manual review time for high-risk insurance claims while keeping human approval for final payouts.
```

## Install In Claude

Claude skill support can vary by client and workspace setup. Use the local skill/project mechanism available in your Claude environment and add the folder:

```text
skill/ai-database-agent-builder
```

Then start a new conversation and explicitly reference the skill:

```text
Use the ai-database-agent-builder skill to design and generate starter assets for an Oracle AI Database 26ai agent. My business challenge is...
```

If your Claude environment does not support local skills directly, paste the contents of `skill/ai-database-agent-builder/SKILL.md` into the project instructions and keep the `references/` files available to load when requested by the instructions.

## Recommended Customer Prompt Template

```text
Use the ai-database-agent-builder skill to create AI agents for my Oracle AI Database 26ai environment.

My business challenge is:
[Describe the operational pain, decision, backlog, risk, or manual process.]

The decision the agent should improve is:
[Describe who makes the decision today and what slows it down.]

The data available is:
[Tables, documents, tickets, sensor data, transactions, policies, logs, APIs, or files.]

Human approval is required when:
[Describe approvals, thresholds, compliance rules, or exceptions.]

A successful proof of concept would show:
[Describe the measurable outcome, such as cycle-time reduction, fewer escalations, better prioritization, or auditability.]
```

## Example Use Cases

- Claims triage and payout recommendation.
- Maintenance work-order prioritization.
- Fraud investigation routing.
- ESG exception detection and supplier follow-up.
- Supply-chain disruption response.
- Customer-service case resolution assistance.

## Repository Layout

```text
skill/
  ai-database-agent-builder/
    SKILL.md
    agents/openai.yaml
    references/
      discovery-template.md
      agent-design-pattern.md
      26ai-execution-runbook.md
    examples/
      customer-agent-example.md
```

## Public Content Note

This repository contains public customer-facing guidance only. It does not include restricted internal Oracle material, private credentials, customer data, or environment-specific scripts.
