# Examples

These pages show what good skill-shaped resources look like without copying the
full ASE catalog.

- **Draft a skill:** [Annotated Skill Examples](annotated-skill-examples.md) show the shape of a workflow.
- **Improve a weak draft:** [Quality Checklist](quality-checklist.md) shows a worked repair before review.
- **Evaluate a candidate:** [Completed Evaluation Examples](completed-evaluations/README.md) show evidence and decisions; choose a packet below.

## Choose A Review Packet

If you already have a candidate workflow, start with the completed evaluations
before opening a blank template:

### Start With The Boundary You Need To Prove

Choose a packet by the evidence question—not the product name. Open one packet,
copy its *evidence shape*, and then return to the worksheet only after you can
name the missing proof.

| If your first question is... | Start with | The boundary it makes visible |
|---|---|---|
| “Can this narrow workflow be reviewed before a pilot?” | [Staff Engineer Mode](completed-evaluations/staff-engineer-mode-evaluation.md) | Requested checks, changed files, unresolved risks, and reviewer notes. |
| “What must a person approve before a risky action proceeds?” | [HumanLayer Approval Workflow](completed-evaluations/humanlayer-approval-workflow-evaluation.md) | Approval request, approver identity, denied-action behavior, and security-review notes. |
| “Can we trust what a read-only tool reports?” | [MCP Database Inspection](completed-evaluations/mcp-database-inspection-evaluation.md) | Credential scope, query log, SQL validation, and sample-result checks. |
| “What proof is missing before an editorial or operational workflow can move?” | [Content Research](completed-evaluations/content-research-evaluation.md) or [OpenClaw Runtime Ops](completed-evaluations/openclaw-runtime-ops-evaluation.md) | Source, setup, workflow, command, operator, or editorial evidence. |

| Visitor goal | Open first |
|---|---|
| Review cited research without overstating source claims | [Content Research](completed-evaluations/content-research-evaluation.md) |
| See what a pilot-ready review note looks like | [Staff Engineer Mode](completed-evaluations/staff-engineer-mode-evaluation.md) |
| Check how approval evidence changes a security decision | [HumanLayer Approval Workflow](completed-evaluations/humanlayer-approval-workflow-evaluation.md) |
| Validate read-only data inspection before trusting outputs | [MCP Database Inspection](completed-evaluations/mcp-database-inspection-evaluation.md) |
| Compare day-2 operations evidence before expanding access | [OpenClaw Runtime Ops](completed-evaluations/openclaw-runtime-ops-evaluation.md) |
| Turn a filled worksheet into a concise `Revisit` recommendation | [Compact Evaluator Outcome](completed-evaluations/compact-evaluator-outcome.md) |

## Start A Blank Worksheet From A Completed Packet

If you opened the [Skill Evaluation Worksheet](../templates/skill-evaluation-worksheet.md)
first, choose the closest packet above before you begin. Copy its *evidence
shape*—the fields, checks, and boundaries worth recording—into your worksheet;
do not copy its skill recommendation or final decision. Then return here when
you need a second packet to test a different workflow boundary.

## After You Read A Packet

Turn the packet into one review artifact before moving on:

| If the packet shows... | Do this next |
|---|---|
| Missing ownership, setup, approval, or verification evidence | Capture the gap in the [Skill Evaluation Worksheet](../templates/skill-evaluation-worksheet.md) |
| Bounded permissions and reviewable evidence for a narrow workflow | After the required risk and security approvals, draft a [Pilot Plan](../templates/pilot-plan.md); if approvals are missing, pause for a [Risk Review](../templates/risk-review.md) |
| A bounded pilot has finished and measured evidence needs a conservative next decision | Record the result in the [Post-Pilot Review](../templates/post-pilot-review.md) before opening rollout readiness |
| Production secrets, broad writes, or unclear rollback before evidence exists | Pause for a [Risk Review](../templates/risk-review.md) |

Use these examples as review aids, not as a replacement for the canonical
[agentskillexchange/skills](https://github.com/agentskillexchange/skills) repo.
