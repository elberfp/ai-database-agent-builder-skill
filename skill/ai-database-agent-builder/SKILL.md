---
name: ai-database-agent-builder
description: >
  Helps customers design and generate executable starter assets for AI agents on
  Oracle AI Database 26ai. Trigger when a user asks to create, design, implement,
  prototype, or plan AI agents for Oracle AI Database, Oracle 26ai, Autonomous
  Database, Select AI, vector search, graph, SQL, PL/SQL, ORDS, or operational
  automation. Use for customer business challenges such as claims triage,
  maintenance prioritization, fraud review, ESG monitoring, supply chain response,
  customer service, risk review, and case management. The skill turns the business
  pain into agent options, then produces an agent blueprint, data assumptions,
  tool/action design, human approval points, audit model, SQL/script skeletons,
  and a runbook for implementation and validation.
metadata:
  version: "1.0"
  target_platform: "Oracle AI Database 26ai"
---

# AI Database Agent Builder

Use this skill to help a customer turn an operational challenge into a practical AI agent implementation package for Oracle AI Database 26ai.

The work must start from the customer's decision or process pain. Do not open with product names. Use Oracle capabilities only after the agent workflow is clear.

## Required Reference Flow

Read these files when needed:

- `references/discovery-template.md` - use first when the user has not provided enough context.
- `references/agent-design-pattern.md` - use before proposing agent options or writing the final blueprint.
- `references/26ai-execution-runbook.md` - use before generating SQL/script skeletons or implementation steps.
- `examples/customer-agent-example.md` - use when the user asks for an example or when you need a model output shape.

## Operating Workflow

1. Restate the business challenge in customer language.
2. Ask only the missing discovery questions that materially affect the design. If enough context exists, proceed and list assumptions.
3. Propose 2-3 candidate agents. Each option must include:
   - Business decision improved.
   - Primary user.
   - Data needed.
   - Agent actions.
   - Human approval point.
   - Tradeoff or implementation risk.
4. Recommend one option and explain why in business terms.
5. After the user chooses an option, generate the implementation package:
   - Agent blueprint.
   - Inputs and data assumptions.
   - Tool/action list.
   - Human-in-the-loop controls.
   - Auditability and observability model.
   - 26ai SQL/script skeletons or placeholders.
   - Execution and validation runbook.
6. Clearly label anything that is an example, placeholder, or assumption.

## Output Contract

For a complete implementation package, return these sections:

```markdown
# [Customer Challenge] Agent Package

## 1. Business Outcome
## 2. Agent Options
## 3. Recommended Agent Blueprint
## 4. Data And Source Assumptions
## 5. Tools And Actions
## 6. Human Approval And Controls
## 7. Auditability Model
## 8. 26ai Starter Artifacts
## 9. Execution Runbook
## 10. Validation Scenarios
## 11. Open Decisions
```

## Guardrails

- Do not claim deployment, execution, or validation unless the target database was actually accessed and the command results were reviewed.
- Do not invent customer schemas, credentials, endpoints, or production data.
- Do not expose secrets or ask the user to paste credentials into the final artifact.
- Do not generate a chatbot-only design unless the business process genuinely requires chat as the primary interface.
- Do not make every UI label or workflow step a product feature name. Use business terms first.
- Keep public examples generic and reusable. Avoid restricted internal content and real confidential customer data.
- Prefer skeletons that are safe to review over brittle scripts that pretend to know the customer's environment.

## Good Trigger Prompts

```text
Use the ai-database-agent-builder skill to create AI agents for my Oracle AI Database 26ai environment. My business challenge is late maintenance response for critical assets.
```

```text
Create an AI agent package for 26ai. The challenge is triaging high-risk claims and keeping humans in the final approval loop.
```

```text
Use ai-database-agent-builder. We need an ESG monitoring agent that identifies supplier exceptions, explains evidence, and drafts follow-up actions.
```
