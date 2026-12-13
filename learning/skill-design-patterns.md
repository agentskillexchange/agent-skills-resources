# Skill Design Patterns

Good skills usually follow a small number of repeatable patterns. Pick the
pattern that matches the work instead of starting from a blank page.

## Choose A Pattern Before You Draft

Start only after you have classified the repeated job as a skill candidate in
[Agent Skills 101](agent-skills-101.md#classify-the-job-before-you-draft). Pick
the smallest pattern that explains the job's main work; a skill can add another
pattern later when its source and boundary require it.

| If the job mainly asks an agent to... | Start with | Carry into the [Skill Author Starter Kit](../starter-kits/skill-author.md) |
|---|---|---|
| Check whether work meets named criteria | [Checklist Skill](#pattern-1-checklist-skill) | The ordered checks, the evidence for each check, and the first stop rule. |
| Set up or safely use a CLI, API, database, or MCP tool | [Tool Setup Skill](#pattern-2-tool-setup-skill) | The least-privilege prerequisite, first read-only action, and proof that the connection works. |
| Move through a repeatable sequence from intake to result | [Guided Workflow Skill](#pattern-3-guided-workflow-skill) | The stages, what each stage may read or write, and the verification step. |
| Compare options or pause for approval before a consequential action | [Decision Skill](#pattern-4-decision-skill) | The options, evidence needed for the choice, and the approval or hold boundary. |
| Pass a bounded result to another person or agent | [Handoff Skill](#pattern-5-handoff-skill) | The current state, evidence, unresolved risk, and next safe action. |

Do not combine patterns just to make a draft look complete. If you cannot name
the first safe action or the evidence the selected pattern needs, return to the
job classification and record the gap instead of filling the scaffold with an
assumption.

## Pattern 1: Checklist Skill

Use when the workflow is mostly review or validation.

| Section | Include |
|---|---|
| Trigger | When the checklist should run |
| Checks | Ordered review points |
| Evidence | Logs, files, screenshots, tests, citations |
| Stop rules | Conditions that require human approval |

Example workflows: security review, release readiness, data quality review.

## Pattern 2: Tool Setup Skill

Use when a tool is powerful but easy to misuse.

| Section | Include |
|---|---|
| Prerequisites | Accounts, permissions, local dependencies |
| Minimal install | One clear path before alternatives |
| First safe command | A read-only or sandboxed command |
| Validation | How to prove the tool is installed and scoped |

Example workflows: CLI setup, MCP server connection, browser automation.

## Pattern 3: Guided Workflow Skill

Use when the agent should move through stages.

```mermaid
flowchart LR
  Scope["Scope"] --> Prepare["Prepare"]
  Prepare --> Act["Act"]
  Act --> Verify["Verify"]
  Verify --> Report["Report"]
```

Each stage should say what the agent reads, what it may write, and when to stop.

## Pattern 4: Decision Skill

Use when the agent must choose between options.

| Decision | Evidence to collect |
|---|---|
| Use managed service or self-host | Data sensitivity, ops capacity, cost |
| Use browser automation or API | Stability, auth model, rate limits |
| Publish or hold | Verification result, safety flags, approval status |

## Pattern 5: Handoff Skill

Use when one agent or person hands work to another.

Include the current state, evidence gathered, decisions made, unresolved risks,
and next safe action. Avoid hidden assumptions.

## A Good Skill Is Boring In The Right Places

The steps should be predictable, the permissions should be explicit, and the
verification should be easy to inspect.
