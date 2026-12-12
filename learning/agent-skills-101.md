# Agent Skills 101

An agent skill is a reusable package of instructions, setup notes, constraints,
and verification steps for a repeatable agent workflow. It teaches an agent how
to perform a specific kind of work instead of making every user restate the same
process from scratch.

Skills are useful when the work has a stable shape:

- A coding agent should run the same review checks before opening a pull request.
- A research agent should cite sources and separate evidence from inference.
- A support agent should classify tickets before drafting replies.
- A data agent should inspect schema, sample rows, and query costs before writing a report.

## What A Skill Usually Contains

| Part | Purpose |
|---|---|
| Name and description | Make the workflow easy to discover |
| When to use it | Prevent accidental use outside the right context |
| Inputs and assumptions | Clarify what the agent needs before acting |
| Steps | Encode the repeatable workflow |
| Tools and permissions | Show what systems the agent may touch |
| Verification | Define evidence that the result worked |
| Safety notes | Capture approval, secrets, data, or execution risks |

## When Skills Help

Skills help most when the workflow is repeated, reviewable, and bounded. They
are less useful for one-off creative exploration, unclear goals, or tasks where
the agent should ask clarifying questions before following a fixed process.

## A Simple Mental Model

```mermaid
flowchart LR
  Goal["User goal"] --> Skill["Skill instructions"]
  Skill --> Tools["Tools and context"]
  Skill --> Checks["Verification checks"]
  Tools --> Work["Agent work"]
  Checks --> Evidence["Reviewable evidence"]
  Work --> Evidence
```

## First Exercise

Pick one workflow your team repeats weekly. Write down:

- What triggers the workflow?
- What tools are involved?
- What should never happen without approval?
- What evidence proves the workflow succeeded?

If those answers are clear, the workflow may be a good skill candidate.

## Classify The Job Before You Draft

Use the same repeated job from the exercise. Pick the smallest accurate label
before creating a skill; a label is a useful outcome even when the job should
not become a skill yet.

| If the job is mostly... | Treat it as... | Do this next |
|---|---|---|
| One request with no stable trigger, steps, or proof | A prompt | Keep it as a prompt and record the outcome you want before making it reusable. |
| One action an agent needs to call, such as a CLI, API, or browser capability | A tool | Document the input, permissions, and result; add workflow guidance only when the surrounding decisions repeat. |
| A way to expose tools or context consistently to an agent | An MCP server | Define its data and permission boundary, then read [Skills vs Tools vs MCP](skills-vs-tools-vs-mcp.md). |
| A repeated outcome with ordered checks, tool choices, an approval boundary, and observable evidence | A skill candidate | Open the [Skill Author Starter Kit](../starter-kits/skill-author.md) and draft only the source-backed, lowest-risk path. |
| Still changing, unowned, or missing a safe pass signal | Ordinary documentation or a learning note | Record the gap and revisit after the team has observed the job enough to bound it. |

Do not promote a job to a skill because it sounds useful. Promote it only when
you can name the trigger, the first safe action, the boundary that needs
approval, and the evidence that the outcome happened. Otherwise, stopping with
a documented gap prevents a vague workflow from looking review-ready.
