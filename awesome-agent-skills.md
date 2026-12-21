# Awesome Agent Skills

A concise, source-backed guide to agent skills, MCP tools, coding agents, agent
frameworks, evaluation, safety, deployment, and rollout playbooks.

This is the shareable front door for the independent
[agent-skills-resources](README.md) guide. It is not the full catalog. Browse
the canonical skill catalog in [agentskillexchange/skills](https://github.com/agentskillexchange/skills)
or on [Agent Skill Exchange](https://agentskillexchange.com/).

New here? [Choose your role and leave with one useful artifact](#leave-with-one-useful-artifact)
before browsing the wider guide.

## Start Here

| Need | Link |
|---|---|
| Learn the concept | [Agent Skills 101](learning/agent-skills-101.md) |
| Compare skills, tools, MCP, agents, and workflows | [Skills vs Tools vs MCP](learning/skills-vs-tools-vs-mcp.md) |
| Compare framework surfaces | [Framework Comparison](framework-comparison.md) |
| Review official/source-backed resources | [Resource Index](generated/resource-index.md) |
| Evaluate skill quality and safety | [Quality Checklist](examples/quality-checklist.md) |
| Plan a team pilot | [Playbooks](playbooks/) |

## Leave With One Useful Artifact

This companion guide is most useful when a first visit ends with a small,
reviewable outcome—not a longer list of skills to browse. Pick the outcome that
matches your role, then follow its first artifact before exploring the broader
resource map.

| If you are a... | Open this first | Leave with |
|---|---|---|
| Learner | [Agent Skills 101](learning/agent-skills-101.md) | One candidate workflow you can distinguish from a prompt, tool, or MCP server. Then turn it into a reviewable [first evaluation](templates/skill-evaluation-worksheet.md). |
| Builder | [Skill Author Starter Kit](starter-kits/skill-author.md) | A source-backed skill outline with setup, permissions, verification, and stop conditions. |
| Reviewer | [First Skill Review Checklist](checklists/first-skill-review.md) | A clear `Reject`, `Revisit`, or deeper-evaluation decision with the missing evidence named. Then compare a [completed evaluator outcome](examples/completed-evaluations/compact-evaluator-outcome.md). |
| Team lead | [Team Evaluation Starter Kit](starter-kits/team-evaluation.md) | A bounded pilot question, owner, evidence plan, and risk boundary. Then use the [post-pilot decision handoff](learning/team-lead-track.md#after-the-pilot-communicate-one-defensible-decision). |

## Choose Your Use Case

Open the artifact that matches why you landed here, then use the next page only
if you need more depth.

| Use case | Open first | Then use |
|---|---|---|
| Understand the idea | [Agent Skills 101](learning/agent-skills-101.md) | [Beginner Track](learning/beginner-track.md) |
| Draft one skill | [Skill Author Starter Kit](starter-kits/skill-author.md) | [Builder Track](learning/builder-track.md) |
| Review a skill | [First Skill Review Checklist](checklists/first-skill-review.md) | [Quality Checklist](examples/quality-checklist.md) |
| Evaluate team fit | [Skill Evaluation Worksheet](templates/skill-evaluation-worksheet.md) | [Completed Evaluation Examples](examples/completed-evaluations/) |
| Plan a pilot | [Team Pilot Readiness](checklists/team-pilot-readiness.md) | [How To Use Templates](templates/how-to-use-templates.md) |

## Choose The Right Depth

Take the quick route when you need one reviewable artifact today. Choose the
deeper route when the workflow, evidence, or rollout boundary is still
unclear. This keeps a first visit focused without hiding the guidance needed
for a defensible next step.

| If you need to... | Start with the quick route | Go deeper when you need... |
|---|---|---|
| Understand one workflow | [Agent Skills 101](learning/agent-skills-101.md) | [Beginner Track](learning/beginner-track.md) for concepts and examples before choosing a workflow. |
| Draft one skill | [Skill Author Starter Kit](starter-kits/skill-author.md) | [Builder Track](learning/builder-track.md) for patterns, setup, permissions, and framework choices. |
| Make a review decision | [First Skill Review Checklist](checklists/first-skill-review.md) | [Skill Evaluation Worksheet](templates/skill-evaluation-worksheet.md) when a checklist cannot resolve fit or risk. |
| Decide whether to pilot | [Team Pilot Readiness](checklists/team-pilot-readiness.md) | [Team Lead Track](learning/team-lead-track.md) for owner, evidence, approval, and post-pilot decision guidance. |

## Choose Your Builder Route

Use the quick route when you want to draft one reviewable skill from a known
workflow. Use the deeper track when you are still choosing patterns,
permissions, setup evidence, or framework boundaries.

| Route | Start with | Use when |
|---|---|---|
| Quick first draft | [Skill Author Starter Kit](starter-kits/skill-author.md) | You already know the source workflow and need a practical skill outline. |
| Deeper builder track | [Builder Track](learning/builder-track.md) | You need design patterns, setup clarity, permission checks, and framework guidance before drafting. |

## Build Your First Skill In 15 Minutes

Use this path when you are new to skills and want a concrete first pass before
you browse the wider ecosystem.

| Minute | Do this | Outcome |
|---|---|---|
| 0-3 | Read [Agent Skills 101](learning/agent-skills-101.md) and [Skills vs Tools vs MCP](learning/skills-vs-tools-vs-mcp.md) | Know what belongs in a skill instead of a prompt, tool, or MCP server. |
| 3-6 | Pick one source-backed workflow from the [Resource Index](generated/resource-index.md) | Start from official docs, a repo, or a credible implementation source. |
| 6-10 | Sketch the workflow with [Skill Design Patterns](learning/skill-design-patterns.md) and the [Skill Author Starter Kit](starter-kits/skill-author.md) | Capture purpose, setup, permissions, steps, and stop conditions. |
| 10-13 | Check it against [Annotated Examples](examples/annotated-skill-examples.md) and the [Quality Checklist](examples/quality-checklist.md) | Spot missing setup, safety, evidence, and verification details. |
| 13-15 | Choose the right next step: local prototype, [Team Evaluation Starter Kit](starter-kits/team-evaluation.md), or [Playbooks](playbooks/) | Leave with a bounded path for testing or team rollout. |

## Build, Review, Evaluate Path

Use this path when you want to turn a first skill idea into evidence a reviewer
or team lead can trust.

| Step | Use | Good stopping point |
|---|---|---|
| Draft | [Skill Author Starter Kit](starter-kits/skill-author.md) | The skill has a source, setup path, permissions, workflow, and verification signal. |
| Review | [First Skill Review Checklist](checklists/first-skill-review.md) | A reviewer can choose reject, revisit with fixes, or move to deeper evaluation. |
| Evaluate | [Skill Evaluation Worksheet](templates/skill-evaluation-worksheet.md) | The team has workflow fit, setup, permissions, verification, risks, and a pilot decision. |

## Use Examples To Decide Faster

If you are unsure whether a draft is ready for review, pilot, or repair, open a
completed example before writing a new plan.

| Visitor question | Example route | Next move |
|---|---|---|
| What does lightweight evidence look like? | [Completed Evaluation Examples](examples/completed-evaluations/) | Copy the closest evidence shape into the worksheet. |
| What if the result is `Revisit`? | [Repair A Revisit Outcome](examples/completed-evaluations/#repair-a-revisit-outcome) | Repair the draft before opening a pilot plan. |
| What if the workflow is not safe to evaluate yet? | [Carry Non-Pilot Decisions Forward](examples/completed-evaluations/#carry-non-pilot-decisions-forward) | Record the blocker, owner, proof needed, and revisit trigger. |

## What Are Agent Skills?

Agent skills are reusable instructions, scripts, examples, and workflow notes
that help an agent do repeatable work. A useful skill explains the source
project, setup steps, safe usage, verification evidence, and when to stop for
human review.

Skills sit between broad prompts and raw tools:

- prompts tell an agent what you want
- tools give an agent callable capabilities
- MCP connects tools and context
- skills describe when and how to use those capabilities for a repeatable
  workflow

## Official Skill, Runtime, And Framework Docs

| Resource | Why it matters |
|---|---|
| [OpenAI Codex docs](https://developers.openai.com/codex) | Primary setup and workflow guidance for Codex-based coding-agent work. |
| [Claude Code docs](https://code.claude.com/docs) | Anthropic's primary reference for Claude Code workflows and configuration. |
| [GitHub Copilot agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | GitHub's skill model for Copilot surfaces. |
| [Adding agent skills for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) | Creating, adding, managing, and reviewing Copilot skills. |
| [GitHub Copilot CLI skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) | Skill usage in terminal-native Copilot CLI workflows. |
| [Cursor Agent Skills](https://cursor.com/docs/context/skills) | Cursor's skill model for IDE agent workflows. |
| [Hermes Skills Feature Docs](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/skills.md) | Hermes Agent skill behavior and boundaries. |
| [OpenClaw Docs](https://docs.openclaw.ai/) | Runtime, provider, tool, and cron concepts for OpenClaw workflows. |
| [Gemini CLI repository](https://github.com/google-gemini/gemini-cli) | Google's primary source and documentation route for Gemini CLI workflows. |
| [OpenAI Agents SDK guide](https://developers.openai.com/api/docs/guides/agents/sdk) | Primary guide for tool-using agent apps, handoffs, guardrails, and tracing. |

## Coding-Agent Skill Surfaces

| Surface | Start here | Good fit |
|---|---|---|
| Codex | [Codex guide](frameworks/codex.md) | Terminal-first repo work, tests, patch review, and implementation loops. |
| Claude Code | [Claude Code guide](frameworks/claude-code.md) | Project workflows, headless automation, MCP, and coding-agent operations. |
| GitHub Copilot | [GitHub Copilot guide](frameworks/github-copilot.md) | GitHub-native issues, PRs, code review, Copilot CLI, and SDK sessions. |
| OpenClaw | [OpenClaw guide](frameworks/openclaw.md) | Runtime ops, crons, channels, provider routing, and scheduled automation. |
| Hermes | [Hermes guide](frameworks/hermes.md) | Self-improving agent workflows, memory, and persistent skill usage. |
| Cursor | [Cursor guide](frameworks/cursor.md) | IDE context, rules, background agents, and project-local coding workflows. |
| Gemini CLI | [Gemini guide](frameworks/gemini.md) | Google-backed terminal-agent workflows. |

## MCP And Tool-Context Resources

| Resource | Why it matters |
|---|---|
| [Model Context Protocol Docs](https://modelcontextprotocol.io/) | Core protocol for connecting tools and context to agents. |
| [Model Context Protocol Repository](https://github.com/modelcontextprotocol/modelcontextprotocol) | Source-backed MCP specification and documentation repository. |
| [GitHub Copilot MCP Docs](https://docs.github.com/en/copilot/concepts/context/mcp) | MCP support across Copilot IDE, CLI, app, cloud agent, and code review surfaces. |
| [Claude Code MCP Docs](https://docs.anthropic.com/en/docs/claude-code/mcp) | Anthropic-owned Claude Code MCP guidance. |
| [LangChain MCP Adapters](https://github.com/langchain-ai/langchain-mcp-adapters) | LangChain ecosystem adapter reference for MCP. |

## Skill Quality And Verification

- Start with a real upstream source, not a category idea.
- Include install/setup steps that help users install the upstream tool, not
  only copy a Markdown folder.
- Explain permissions, secrets, local files, network access, and write actions.
- Include verification steps with observable output.
- Avoid stale stars, download counts, or "official" claims unless they are
  source-backed.
- Use [ASE Verification](https://github.com/agentskillexchange/skills/tree/main/verification)
  and the [quality checklist](examples/quality-checklist.md) for review.

## Team Rollout And Adoption

| Need | Start here |
|---|---|
| Pick a first workflow, signal, and stop boundary | [Adoption Matrix](adoption-matrix.md) |
| Run a bounded pilot | [Playbooks](playbooks/) |
| Record evidence | [Evaluation Templates](templates/) |
| Review risks | [Security Review Template](templates/security-review.md) |
| Compare surfaces | [Framework Comparison](framework-comparison.md) |

### Choose A Safe First Pilot Boundary

Do not start by widening access to the most valuable workflow. Pick one
repeatable task whose boundary makes the result easy to review, then leave with
one decision recorded in the [Team Pilot Readiness](checklists/team-pilot-readiness.md)
checklist.

| If the first workflow... | Start with this boundary | Leave with |
|---|---|---|
| Reads familiar, non-sensitive material | A sandbox, fixture repository, or read-only copy | A named owner, one representative task, and a success signal. |
| Could write, deploy, approve, or affect customers | A non-production target with an explicit human approval gate | The approver, denied-action behavior, rollback path, and review date. |
| Needs production-like evidence before wider use | A limited-team pilot after the worksheet and readiness checklist are complete | A `Do not start`, `Start sandbox pilot`, or `Start limited-team pilot` decision with its evidence. |

If the team cannot name the owner, boundary, evidence, and rollback path yet,
keep the workflow in evaluation rather than calling it a pilot. Copy the chosen
decision into the [pilot plan](templates/pilot-plan.md) before adding users.

## Representative ASE Examples

These are examples, not a catalog dump:

- [`staff-engineer-mode`](https://agentskillexchange.com/skills/staff-engineer-mode/)
- [`run-terminal-native-coding-agent-workflows-with-github-copilot-cli`](https://agentskillexchange.com/skills/run-terminal-native-coding-agent-workflows-with-github-copilot-cli/)
- [`postgresql-mcp-server`](https://agentskillexchange.com/skills/postgresql-mcp-server/)
- [`route-risky-coding-agent-work-through-human-approval-checkpoints-with-humanlayer`](https://agentskillexchange.com/skills/route-risky-coding-agent-work-through-human-approval-checkpoints-with-humanlayer/)
- [`investigate-production-incidents-across-kubernetes-and-cloud-signals-with-holmesgpt`](https://agentskillexchange.com/skills/investigate-production-incidents-across-kubernetes-and-cloud-signals-with-holmesgpt/)
- [`run-a-self-improving-personal-agent-with-hermes-agent`](https://agentskillexchange.com/skills/run-a-self-improving-personal-agent-with-hermes-agent/)

## Browse The Full Catalog

- [Agent Skill Exchange](https://agentskillexchange.com/)
- [Browse skills](https://agentskillexchange.com/browse-skills/)
- [Canonical skills repo](https://github.com/agentskillexchange/skills)
- [Representative mapping index](generated/ase-skill-mapping-index.md)
