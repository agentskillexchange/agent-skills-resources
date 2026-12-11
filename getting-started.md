# Getting Started

This guide is for people who want to understand or create agent skills without
confusing this companion repo with the main ASE catalog.

## Pick Your First Route

If you only have 30 minutes, start from the role path that matches why you are
here:

| Goal | Start with | Leave with |
|---|---|---|
| Understand the idea | [Agent Skills 101](learning/agent-skills-101.md) -> [Beginner Track](learning/beginner-track.md) | One repeated workflow you can distinguish from a prompt, tool, or MCP server. |
| Build a first skill | [Skill Author Starter Kit](starter-kits/skill-author.md) -> [Builder Track](learning/builder-track.md) | A source-backed outline that names setup, permissions, verification, and stop conditions. |
| Review skill quality | [Evaluator Track](learning/evaluator-track.md) -> [First Skill Review Checklist](checklists/first-skill-review.md) | One `Reject`, `Revisit`, or deeper-evaluation decision with its missing evidence named. |
| Plan a team pilot | [Team Lead Track](learning/team-lead-track.md) -> [Team Pilot Readiness](checklists/team-pilot-readiness.md) | A bounded pilot question with an owner, approval boundary, evidence plan, and rollback path. |

For the full map, use the [Docs Index](docs-index.md).

## Finish One Useful First Session

Do not try to read the whole hub on a first visit. Choose one route below,
save its small result, and stop there until you have a real reason to go
deeper.

| If you chose... | Open now | Do this before you leave | Stop when you have... |
|---|---|---|---|
| Understand the idea | [Agent Skills 101](learning/agent-skills-101.md) | Write one repeated job you could describe as a workflow, then name why it is not just a prompt, tool, or MCP server. | One concrete workflow to explore or leave alone. |
| Build a first skill | [Skill Author Starter Kit](starter-kits/skill-author.md#finish-a-first-draft-in-30-minutes) | Choose one real upstream source and fill only the first-draft scaffold. | A source-backed outline, or a recorded gap if you cannot name the source, boundary, or pass signal. |
| Review skill quality | [First Skill Review Checklist](checklists/first-skill-review.md) | Review one draft against source, setup, permission, workflow, and verification evidence. | One `Reject`, `Revisit with fixes`, or `Move to deeper evaluation` decision with the missing proof named. |
| Plan a team pilot | [Team Pilot Readiness](checklists/team-pilot-readiness.md) | Name one low- or medium-risk workflow, its owner, and its rollback boundary. | A bounded pilot question, or a reason not to start one yet. |

Keep the result tied to a real source, draft, or workflow. A useful early
answer can be “not ready”: do not substitute assumed setup details, permissions,
or capabilities for evidence.

## Beginner Path

1. Read [ecosystem-map.md](ecosystem-map.md).
2. Browse the canonical catalog at [Agent Skill Exchange](https://agentskillexchange.com/browse-skills/).
3. Inspect a few source-backed examples in [agentskillexchange/skills](https://github.com/agentskillexchange/skills).
4. Pick one workflow you repeat often.
5. Write a small skill that explains setup, steps, verification, and failure modes.

## Framework-Specific Path

| If you use | Start with |
|---|---|
| Codex | [frameworks/codex.md](frameworks/codex.md) |
| Claude Code | [frameworks/claude-code.md](frameworks/claude-code.md) |
| OpenClaw | [frameworks/openclaw.md](frameworks/openclaw.md) |
| Hermes | [frameworks/hermes.md](frameworks/hermes.md) |
| Cursor | [frameworks/cursor.md](frameworks/cursor.md) |
| Gemini CLI | [frameworks/gemini.md](frameworks/gemini.md) |
| LangGraph | [frameworks/langchain-langgraph.md](frameworks/langchain-langgraph.md) |
| MCP clients | [frameworks/mcp.md](frameworks/mcp.md) |

## ASE Contributor Path

1. Check the live skill already does not exist.
2. Prefer a real upstream repo, package, or API.
3. Use clear `name`, `slug`, `description`, `category`, `framework`, `verification`, and `source` metadata.
4. Include concrete install/setup guidance.
5. Include at least one practical usage flow.
6. Include verification steps.
7. Submit through the ASE workflow or GitHub contribution path.

## Trust And Safety Checklist

- Source URL exists and points to the real upstream project.
- Install steps do not use unsafe pipe-to-shell commands without warning.
- Secrets, tokens, and credentials are handled explicitly.
- The skill avoids fake "official" claims.
- The body includes usage and verification, not only metadata.
- The skill explains when not to use the workflow.
