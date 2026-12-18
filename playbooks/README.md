# Adoption Playbooks

These playbooks help teams evaluate skill-based agent workflows without treating
the companion repo as the canonical catalog. Use
[agentskillexchange/skills](https://github.com/agentskillexchange/skills) for
the full skill source of truth.

## Choose A First Playbook

Start with the work context you need to make safer or more repeatable. Each
route opens one team-specific playbook with a bounded first evaluation; it is
not a recommendation to deploy a catalog skill unchanged.

| If your first workflow involves | Start here | First boundary to confirm |
|---|---|---|
| PR review, implementation planning, or code changes | [Engineering Teams](engineering-teams.md) | A low-risk repo, review owner, and test evidence |
| Approvals, dependency risk, or generated-code safety | [Security Teams](security-teams.md) | A human approval owner and reproducible sandbox evidence |
| Incidents, alerts, or production diagnosis | [SRE And Platform Teams](sre-platform-teams.md) | Read-only diagnosis and an on-call owner for actions |
| SQL, databases, or internal-data analysis | [Data Teams](data-teams.md) | Read-only access and safe handling of query results |
| Cited research, documentation, or publishing prep | [Content And Research Teams](content-research-teams.md) | A source audit and human editorial review |

## Browse By Team

| Team | Start here |
|---|---|
| Engineering teams | [Engineering Teams](engineering-teams.md) |
| Security teams | [Security Teams](security-teams.md) |
| SRE and platform teams | [SRE And Platform Teams](sre-platform-teams.md) |
| Data teams | [Data Teams](data-teams.md) |
| Content and research teams | [Content Research Teams](content-research-teams.md) |

## Rollout Pattern

1. Sandbox: run with sample repos, fixtures, or read-only systems.
2. Limited team: use real work with narrow permissions and human approval.
3. Production: require logging, verification evidence, ownership, and rollback.

Use the [Adoption Matrix](../adoption-matrix.md) to compare starting points.
