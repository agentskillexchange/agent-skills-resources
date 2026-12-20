# Adoption Matrix

Use this matrix to choose a small first workflow. It is intentionally narrower
than the canonical [agentskillexchange/skills](https://github.com/agentskillexchange/skills)
catalog.

## Choose Your First Pilot

Start with a workflow that is easy to observe, easy to reverse, and valuable
even before it touches production. A good first pilot has one owner, one
repository or dataset, one review checkpoint, and a written stop condition.

| If your team needs... | Start with this pilot | Keep it small by... | Evidence to collect |
|---|---|---|---|
| Faster code review follow-through | Re-run an archived PR review workflow on a non-critical repo | Limiting the agent to comment mapping and patch suggestions | Review comments addressed, tests run, diff summary |
| Safer agent tool use | Route one risky action through a human approval checkpoint | Using fixture data and denying production writes | Approval transcript, denied-action log, policy notes |
| Better incident triage notes | Replay one historical incident in read-only mode | Using saved logs or staging signals first | Commands run, timeline, human-approved next steps |
| More reliable data work | Validate one SQL translation or inspection workflow | Using sample schemas and row limits | Query text, dialect checks, result bounds |
| Source-backed research drafts | Produce one cited internal brief from public sources | Requiring unsupported-claim review before sharing | Source list, claim checks, editor notes |

If none of these fit, pick the lowest-risk workflow that still creates a useful
artifact. Avoid starting with production credentials, broad repo access, or
autonomous scheduled runs.

## Choose The First Signal And Stop Boundary

Before opening a plan, write one observable signal and one condition that stops
the pilot. The signal tells the team what it can learn in the first run; the
boundary keeps a promising draft from quietly becoming a broader deployment.

| Operating context | First measurable signal | Stop or rollback boundary |
|---|---|---|
| PR review follow-through | A reviewer can trace each proposed change to an archived comment and passing test | Stop if the agent changes files without review or cannot produce the comment-to-diff mapping |
| Approval-gated actions | Every simulated risky action is either approved or denied by the named owner | Stop if an action can execute without an approval record or the policy cannot explain a denial |
| Incident triage | A human can verify the timeline and recommended next step against saved logs | Stop if the workflow needs production write access, invents a command result, or lacks an on-call owner |
| SQL or data inspection | The returned rows stay within the declared schema, query, and row limit | Stop if access exceeds read-only scope, sensitive results leave the approved boundary, or a query has no reviewer |
| Cited research | An editor can trace each material claim to a source and flag unsupported claims | Stop if a material claim lacks a source, a source cannot be opened, or editorial review is bypassed |

Use the smallest signal that would change the next decision. A useful first
pilot can stop after finding a gap; it does not need to prove that the workflow
should scale.

## After You Choose

Move from the matrix into the smallest review artifact that matches the next
decision:

| If the pilot is... | Open next | Use it to decide |
|---|---|---|
| Still being shaped | [Team Pilot Readiness Checklist](checklists/team-pilot-readiness.md) | Whether the workflow is narrow, observable, reversible, and ready for a sandbox run |
| Approved for a bounded sandbox or limited-team trial | [Pilot Plan](templates/pilot-plan.md) | How to run the trial with a defined scope, signal, rollback, and review date |
| A completed pilot is being considered for expansion | [Rollout Readiness](templates/rollout-readiness.md) | Whether sandbox or limited-team evidence supports a broader rollout |
| Already completed | [Post-Pilot Review](templates/post-pilot-review.md) | Whether the workflow should continue, change, pause, or be retired |

If the evidence is thin, stay in the readiness checklist and write the next
action before opening rollout readiness.

| Team type | Example use case | Suggested starting skills | Risk level | Recommended rollout path | Validation evidence expected |
|---|---|---|---|---|---|
| Engineering | PR review and comment follow-through | `staff-engineer-mode`, `address-github-pr-review-comments-from-the-current-branch-with-gh-address-comments` | Medium | Archived PR to one repo to production PRs with reviewer approval | Test commands, changed files, review-comment mapping |
| Security | Approval-gated agent actions | `route-risky-coding-agent-work-through-human-approval-checkpoints-with-humanlayer`, `run-agent-generated-code-in-local-microvm-sandboxes-with-microsandbox` | High | Fixture to internal repo to gated production workflow | Approval records, sandbox logs, denied risky actions |
| SRE / Platform | Incident triage and remediation drafts | `investigate-production-incidents-across-kubernetes-and-cloud-signals-with-holmesgpt`, `tail-multi-pod-kubernetes-logs-by-label-during-incidents-with-stern` | High | Historical incident to staging to read-only production triage | Commands run, timestamps, affected service, human-approved next steps |
| Data | SQL validation and database inspection | `query-and-inspect-postgres-databases-through-mcp-with-pgedge-postgres-mcp`, `translate-and-validate-sql-across-dialects-with-sqlglot` | Medium | Sample schema to staging read-only to production read-only | Query text, dialect, row limits, validation results |
| Content / Research | Cited research draft | `draft-cited-research-reports-with-storm`, `run-autonomous-deep-research-workflows-with-gpt-researcher` | Medium | Public-source draft to internal brief to editorial-reviewed publication | Citation list, unsupported-claim review, source labels |
| Runtime Ops | OpenClaw day-2 operations | `run-day-2-openclaw-operations-with-production-runbooks-and-reusable-prompt-patterns-from-openclaw-runbook`, `back-up-and-restore-an-openclaw-workspace-to-synology-nas-with-verification-and-rollback-safety-using-synology-backup` | High | Dry-run runbook to backup verification to scheduled operations | Runbook diff, backup restore evidence, rollback notes |

## Reading The Risk Level

- Low: read-only, fixture-based, or documentation-only work.
- Medium: real repo or data work with bounded permissions and human review.
- High: production, security, runtime, incident, or privileged access workflows.

When in doubt, start one level lower and require more evidence before expanding.
