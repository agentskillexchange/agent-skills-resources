# MCP Database Inspection Evaluation

This is an illustrative completed worksheet, not a certification claim.

## Skill

- Skill slug: `postgresql-mcp-server`
- Workflow: read-only database inspection through MCP
- Source of example: representative mapping in `data/ase-skill-mapping.json`
- Decision: pilot in staging with data-owner review

## Workflow Fit

The skill fits data, platform, and analytics teams that want agents to inspect
schemas, explain table relationships, and draft bounded SQL questions without
granting write access or live production privileges.

## Permissions Reviewed

- Repo access: not required for a read-only inspection pilot.
- Data access: staging or sample database only, with table allowlist and row
  limits.
- Network access: limited to the reviewed MCP server and approved database host.
- Production access: not approved for the first pilot.
- Human approval: required from a data owner before sharing query findings.

## Verification Evidence Example

```text
Pilot database: staging analytics replica
Allowed actions: schema inspection, EXPLAIN, SELECT queries with row limits
Expected evidence: MCP config, credential scope, query log, SQL validation,
sample result checks, data-owner decision
```

## Completed Read-Only Scaffold

Use this as a small, source-backed shape for a first database-inspection skill;
adapt it to the reviewed server and data owner rather than copying its access
claims. The protocol reference is the
[official Model Context Protocol documentation](https://modelcontextprotocol.io/);
the representative skill is
[`postgresql-mcp-server`](https://agentskillexchange.com/skills/postgresql-mcp-server/).

```markdown
# Inspect Staging Analytics Through MCP

## Use When

- A data owner needs schema or bounded query findings from a staging replica.
- The reviewed MCP server and database host are already approved.

## Before You Start

- Use a staging-only, read-only credential with a table allowlist and row limit.
- Inspect the MCP configuration and allowed database host before connecting.
- Stop and ask the data owner before any production connection, unlisted table,
  export, or write-capable command.

## Workflow

1. List only the approved schemas and tables.
2. Validate a bounded `SELECT` or `EXPLAIN` query before running it.
3. Save the query log and a redacted sample result for owner review.

## Verification

- Pass: the saved config, credential scope, query log, validation output, and
  sample result match the approved staging boundary.
- Block: scope cannot be proved read-only, a query exceeds the row/table limit,
  or the data owner has not reviewed the findings.
```

This is complete enough for a first review because a reviewer can trace one
official protocol source, one inspected configuration, the no-write boundary,
and the concrete pass or block evidence. It does not establish that any MCP
server configuration is read-only by itself.

## Copy This Into A First Pilot

If the team's own worksheet reaches `Pilot`, carry this completed example into
the [Pilot Plan](../../templates/pilot-plan.md) as a starting packet. Replace
the representative names and evidence below with the team's reviewed values;
they are not approval to reuse this example's access boundary.

| Pilot-plan field | Copyable starting value from this evaluation |
|---|---|
| `Pilot Basics` | Staging-only database inspection for one named analytics workflow, owned by the data owner. |
| `Sandbox Scope` | Approved schemas/tables only; `SELECT` and `EXPLAIN` with row limits; no production host, export, or write-capable command. |
| `Success Criteria` | Saved MCP config and credential scope, query log, SQL validation, redacted sample result, and data-owner review all match the approved boundary. |
| Pilot guardrail | Stop if the read-only scope cannot be proved, a query exceeds the table or row limit, or owner review is missing. |
| `Rollback Path` | Revoke the staging credential, disconnect the MCP server, and retain only the approved redacted review record. |

Before adding a user, name the actual staging host, table allowlist, credential
owner, and stop authority in the plan. If any of those cannot be supplied,
return to the [Skill Evaluation Worksheet](../../templates/skill-evaluation-worksheet.md)
as `Revisit later` rather than treating this example as a pilot approval.

## Risk Review Summary

- Main risk: read credentials or MCP tools expose more tables than the workflow
  needs.
- Mitigation: start with a staging database, table allowlist, row limits, and
  saved query logs before any broader access.
- Open question: which tables should be excluded because sample rows may reveal
  sensitive customer, employee, or transaction data.

## Why A Team Might Pilot It

- The workflow is useful before write or migration work is considered.
- The permission boundary can be reviewed from config and query logs.
- A data owner can compare generated SQL against expected table semantics.

## Why A Team Might Reject It

- The MCP server configuration cannot prove read-only access.
- Query logs, row limits, or validation output are missing.
- The data owner cannot review the schema, sample output, or sharing decision.
