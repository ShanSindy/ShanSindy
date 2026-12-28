# Agent-assisted development

[Back to profile](README.md)

I use AI tools for a large share of the engineering in my projects. This page says how, so the work can be judged accurately.

## Who does what

- **I** choose the problems, set the scope and limits, and remain responsible for the result. In some repositories I have delegated routine review and merge decisions to Claude Code, within written rules.
- **ChatGPT** helps with architecture planning and technical review.
- **Claude Code** reads and edits code, runs commands, writes tests and documentation, and checks its work.

## The loop

```mermaid
flowchart LR
  A[Scope a change] --> B[Branch] --> C[Test and implement] --> D[Verify locally] --> E[Pull request] --> F[CI and, for some changes, agent review] --> G[Merge]
  F -. problems found .-> C
```

## Agents and skills

| Agent or skill | Used for |
|---|---|
| Claude Code subagents | Research, separate review of a change, and sometimes scoped implementation or tests |
| A read-only CI triage agent | Tried for summarising GitHub Actions results for my portfolio |
| A scoped test-writing agent | Defined for my portfolio, with no recorded use yet |
| Project skills | Test-driven development, systematic debugging, verification before completion, planning, code review, UI and accessibility guidance |

The portfolio's two agents are defined in local project configuration, not published in the repository. Sources for third-party skills are in the [toolkit](TOOLKIT.md).

## Limits I set

- Projects use synthetic data. No patient or employer data goes into them.
- Agents work under written rules, with explicit lists of blocked commands in some projects. Adding a paid service needs my approval.
- Application AI, such as the PharmaCortex assistant, is separate from development agents and is limited to read-only tools.

## Limits of the evidence

Passing tests and an AI review are not an independent human review. None of my projects has had one, and none claims clinical validation or healthcare compliance.
