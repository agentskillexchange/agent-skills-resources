# Annotated Skill Examples

These examples are representative public ASE skills. They are not copied here in
full; the goal is to show what each one teaches future skill authors.

## Use Annotations As Review Evidence

When an example looks relevant, turn the bullets below into a first-pass review
before copying the pattern:

- Treat **Why it is a good example** as the source-backed reason to keep
  inspecting.
- Treat **Workflow encoded** as the repeated task the skill should make easier.
- Treat **Setup/usage/verification pattern** as evidence for the
  [First Skill Review Checklist](../checklists/first-skill-review.md).
- Treat **What authors can copy** as a narrow implementation choice, not a
  license to mirror the whole skill.

## Coding And Review

**Source:** [`staff-engineer-mode`](https://agentskillexchange.com/skills/staff-engineer-mode/)

- **Why it is a good example:** It turns broad engineering judgment into a
  reusable routing skill instead of a vague persona prompt.
- **Workflow encoded:** Design review, delivery planning, reliability,
  security, operations, and maintenance routing.
- **Strong metadata:** `Developer Tools`, `Multi-Framework`,
  `security_reviewed`.
- **Setup/usage/verification pattern:** Useful as a review-mode skill where the
  agent should classify the engineering problem before acting.
- **What authors can copy:** Start with the decision surface, then route to
  specialized guidance instead of mixing every concern into one flat checklist.

## MCP Tool Connection

**Source:** [`postgresql-mcp-server`](https://agentskillexchange.com/skills/postgresql-mcp-server/)

- **Why it is a good example:** It connects a concrete tool surface to agent
  access through MCP.
- **Workflow encoded:** Database access and query workflows through an MCP
  server.
- **Strong metadata:** `Data Extraction & Transformation`, multi-framework
  compatibility including `MCP`, `security_reviewed`.
- **Setup/usage/verification pattern:** A strong MCP skill should name the
  server, the client context, and how to verify connectivity.
- **What authors can copy:** Treat MCP as a tool bridge, not the whole workflow.

## SRE And Incident Ops

**Source:** [`investigate-production-incidents-across-kubernetes-and-cloud-signals-with-holmesgpt`](https://agentskillexchange.com/skills/investigate-production-incidents-across-kubernetes-and-cloud-signals-with-holmesgpt/)

- **Why it is a good example:** It is framed around an on-call investigation
  loop, not just a tool name.
- **Workflow encoded:** Pull alerts, logs, metrics, and infrastructure context
  into an incident investigation.
- **Strong metadata:** `Runbooks & Diagnostics`, `Custom Agents`,
  `security_reviewed`.
- **Source evidence:** The listing calls for the HolmesGPT CLI or Kubernetes
  operator, a supported LLM provider, and connected observability toolsets. It
  describes a likely root-cause path and remediation direction, not a verified
  diagnosis.
- **What authors can copy:** Name the required integrations and separate
  collected signals from hypotheses and proposed remediation. Have an operator
  check the evidence and approve any action under the incident process before
  applying changes.

## Security And Guardrails

**Source:** [`route-risky-coding-agent-work-through-human-approval-checkpoints-with-humanlayer`](https://agentskillexchange.com/skills/route-risky-coding-agent-work-through-human-approval-checkpoints-with-humanlayer/)

- **Why it is a good example:** It encodes a safety boundary for high-risk
  coding-agent work.
- **Workflow encoded:** Pause, collect a human decision, then resume or block
  risky work.
- **Strong metadata:** `Security & Verification`, `Multi-Framework`,
  `security_reviewed`.
- **Setup/usage/verification pattern:** The approval checkpoint is part of the
  workflow, not an afterthought.
- **What authors can copy:** Put approval rules close to the risky action.
  Name the approver and the action that requires approval, then test in a
  non-production environment that rejection or no response does not execute
  the action. Record the result for the target deployment; a `security_reviewed`
  label does not replace environment-specific testing. See ASE’s
  [verification limitations](https://agentskillexchange.com/how-we-verify-ai-agent-skills-safety-reliability/).

## Data Platform

**Source:** [`query-and-inspect-postgres-databases-through-mcp-with-pgedge-postgres-mcp`](https://agentskillexchange.com/skills/query-and-inspect-postgres-databases-through-mcp-with-pgedge-postgres-mcp/)

- **Why it is a good example:** It scopes database work to schema discovery,
  safe querying, and inspection.
- **Workflow encoded:** Postgres inspection and query assistance through MCP.
- **Strong metadata:** `Data Extraction & Transformation`, `MCP`,
  `security_reviewed`.
- **Source evidence:** The listing names PostgreSQL, a Python or Docker
  environment, and an MCP client as prerequisites; its setup calls for database
  connection and feature configuration. It points to upstream documentation for
  verification, but does not itself establish a read-only deployment.
- **What authors can copy:** Name prerequisites and the verification source. For
  a read-only workflow, separately verify database permissions and enabled tools
  in the target environment; the `security_reviewed` label is not that proof.

## Content And Research

**Source:** [`draft-cited-research-reports-with-storm`](https://agentskillexchange.com/skills/draft-cited-research-reports-with-storm/)

- **Why it is a good example:** It centers cited research and human review.
- **Workflow encoded:** Research a topic, build a multi-perspective outline, and
  draft a cited report.
- **Strong metadata:** `Research & Scraping`, `Multi-Framework`,
  `security_reviewed`.
- **Source evidence:** The listing names Python, `knowledge-storm`, an LLM
  provider, and a search or retrieval backend as prerequisites. It asks the
  operator to review generated citations before use and points to the
  [upstream STORM project](https://github.com/stanford-oval/storm) for
  verification.
- **What authors can copy:** Name the dependencies and the human review step.
  A cited draft is a starting point: check each citation and its support for the
  associated claim before relying on or publishing it.

## OpenClaw Runtime Ops

**Source:** [`run-day-2-openclaw-operations-with-production-runbooks-and-reusable-prompt-patterns-from-openclaw-runbook`](https://agentskillexchange.com/skills/run-day-2-openclaw-operations-with-production-runbooks-and-reusable-prompt-patterns-from-openclaw-runbook/)

- **Why it is a good example:** It treats runtime operations as repeatable
  runbooks, not one-off troubleshooting.
- **Workflow encoded:** Stabilize long-running deployments, tune worker
  patterns, and apply monitoring/security prompts.
- **Strong metadata:** `Runbooks & Diagnostics`, `OpenClaw`,
  `security_reviewed`.
- **Setup/usage/verification pattern:** Runtime skills should include health
  checks and recovery guidance.
- **What authors can copy:** Include operational success criteria, not just
  commands.

## Hermes / Emerging Runtime

**Source:** [`run-a-self-improving-personal-agent-with-hermes-agent`](https://agentskillexchange.com/skills/run-a-self-improving-personal-agent-with-hermes-agent/)

- **Why it is a good example:** It shows a persistent agent workflow with memory,
  scheduled work, and skill learning.
- **Workflow encoded:** Deploy Hermes Agent as a personal agent that learns from
  experience and coordinates work.
- **Strong metadata:** `Templates & Workflows`, `Multi-Framework`,
  `security_reviewed`.
- **Source evidence:** The listing requires Hermes Agent and a model provider
  or compatible endpoint, with messaging gateways optional. It points to the
  [upstream documentation](https://hermes-agent.nousresearch.com/docs/) for
  setup and verification and describes persistent memory and scheduled work.
- **What authors can copy:** Name the runtime, provider and any enabled gateway.
  Specify what may persist, who can access it, and which tasks may run on a
  schedule; verify those choices in the target deployment before relying on
  them. The listing alone does not establish those deployment settings.
