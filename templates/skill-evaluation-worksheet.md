# Skill Evaluation Worksheet

Use this worksheet to decide whether one skill should be rejected, revisited, or
piloted.

## Compare A Nearby Example First

Before filling the blank worksheet, open the completed evaluation that most
resembles your workflow and copy only the evidence shape, not the decision:

| Your workflow looks like | Compare against |
|---|---|
| Cited content or research review | [Content Research](../examples/completed-evaluations/content-research-evaluation.md) |
| Coding-agent review or PR feedback | [Staff Engineer Mode](../examples/completed-evaluations/staff-engineer-mode-evaluation.md) |
| Human approval for risky actions | [HumanLayer Approval Workflow](../examples/completed-evaluations/humanlayer-approval-workflow-evaluation.md) |
| Read-only MCP or database inspection | [MCP Database Inspection](../examples/completed-evaluations/mcp-database-inspection-evaluation.md) |
| Day-2 operations or runtime checks | [OpenClaw Runtime Ops](../examples/completed-evaluations/openclaw-runtime-ops-evaluation.md) |

## Carry First-Review Evidence In Order

If the first review says `Move to deeper evaluation`, carry its evidence into
this worksheet in this order. It keeps the evaluation tied to a specific,
reviewable workflow instead of turning a promising skill into a broad product
assessment.

| First evidence to carry | Put it here | Do not proceed when |
|---|---|---|
| Reachable source, named owner, and the exact workflow to test | `Source URL`, `Framework/runtime`, and `Target workflow` | You cannot say which upstream source supports the workflow. |
| Minimum access, write/production boundary, and approval point | `Permissions Needed` and `Risks` | Access or approval depends on an unstated assumption. |
| Named check, pass/failure signal, and artifact or log to save | `Verification Steps` | There is no observable result to review after trying it. |
| Remaining risk and why a bounded pilot is justified | `Mitigation` and `Decision reason` | The only evidence is that the skill sounds useful. |

If any row is incomplete, return to the
[First Skill Review Checklist](../checklists/first-skill-review.md) and record
the missing proof before selecting `Pilot`. Do not use a completed example to
fill an evidence gap with someone else's conclusion.

## Skill

- Skill slug:
- Skill page:
- Source URL:
- Framework/runtime:
- Evaluator:
- Date:

## If You Started From A Resource

If you arrived from the
[`Resource Index`](../generated/resource-index.md) or
[`Framework Comparison`](../framework-comparison.md), turn that discovery into
one reviewable skill or workflow before filling the rest of the worksheet:

| Discovery signal | Copy into this worksheet |
|---|---|
| Framework page or resource row that matched your use case. | `Framework/runtime`, `Source URL`, and the specific workflow you want to test. |
| Official docs explain setup, tools, permissions, or runtime behavior. | `Required tools`, `Required accounts/API keys`, and `Permissions Needed`. |
| Evaluation, tracing, approval, or deployment docs describe observable evidence. | `Verification Steps`, `Expected pass signal`, and `Logs or artifacts to save`. |
| The resource is community-maintained, experimental, or broader than your workflow. | `Risks`, `Mitigation`, and any reason to choose `Revisit later` instead of `Pilot`. |

Keep the worksheet scoped to one repeatable workflow. Do not evaluate a whole
framework, resource list, or vendor category as if it were a single skill.

## Workflow Fit

- Target workflow:
- Team/user:
- Trigger for using the skill:
- Expected output:

Checklist:

- [ ] The skill maps to a real repeated workflow.
- [ ] The workflow is narrow enough for a first pilot.
- [ ] The skill is not only a category label or generic prompt.

Evidence:

```text

```

## Install And Setup Clarity

- Required tools:
- Required accounts/API keys:
- Setup steps are:
  - [ ] clear
  - [ ] incomplete
  - [ ] not applicable

Evidence:

```text

```

## Permissions Needed

- Repo access:
- Data access:
- Network access:
- Production access:
- Human approval needed:

## Verification Steps

- Tests/checks to run:
- Expected pass signal:
- Logs or artifacts to save:

## Risks

- Main risk:
- Data/security concern:
- Operational concern:
- Mitigation:

## Decision

- [ ] Reject
- [ ] Revisit later
- [ ] Pilot

Decision reason:

```text

```

## Non-Pilot Decision Handoff

Complete this when the decision is `Reject` or `Revisit later`, so the evidence
still turns into a useful next action.

| Decision | Use when | Next action |
|---|---|---|
| `Reject` | The workflow is not repeated, the source cannot be trusted, or safe evaluation would require production access first. | Record the blocker, stop the evaluation, and keep the skill out of pilot planning until the blocker changes. |
| `Revisit later` | The workflow is useful, but setup, owner, approval, verification, or risk evidence is incomplete. | Name the missing evidence, assign an owner, and reopen this worksheet after the proof is available. |

- Blocking reason or missing evidence:
- Owner for the follow-up:
- Evidence needed before another review:
- Date or trigger to revisit:

## Pilot Planning Handoff

Complete this only when the decision is `Pilot`, then open
[`pilot-plan.md`](pilot-plan.md) and carry forward the evidence below.

Use this map so the pilot plan starts from evaluated evidence instead of a new
blank page:

| Worksheet evidence | Pilot plan field |
|---|---|
| Target workflow, team, and expected output | `Pilot Basics` and `Starting Skill Examples` |
| Required tools, accounts, permissions, and approvals | `Evaluation Worksheet Handoff` and `Sandbox Scope` |
| Verification checks, pass signal, and saved artifacts | `Success Criteria` and `Pilot Notes` |
| Main risk, mitigation, and operational concern | `Sandbox Scope`, `Rollback Path`, and the pilot guardrail |
| Decision reason for `Pilot` | `Evaluation Worksheet Handoff` |

- Workflow and team from `Workflow Fit`:
- Required tools, accounts, and approvals from `Install And Setup Clarity` and
  `Permissions Needed`:
- Verification signal to reuse as pilot success evidence:
- Risk that must become a pilot guardrail:

Pilot-plan next step:

- [ ] Convert this worksheet into a bounded sandbox, limited-team, or production-candidate pilot plan.
