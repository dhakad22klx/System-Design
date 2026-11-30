# Learnings: Uber’s Skills at Enterprise Scale

[Original blog: How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/in/en/blog/optimizing-ubers-agent-skills/) — November 23, 2026.

## What Is a Skill?

A **skill** is a reusable package of instructions that teaches an AI agent how to complete a specific workflow. It captures a team's process or an expert's runbook—for example, creating a pull request, retrieving metrics, or investigating a production incident. [Source: Uber Engineering](https://www.uber.com/in/en/blog/optimizing-ubers-agent-skills/)

On disk, a skill is a directory containing:

- **`SKILL.md`**: The skill's name, a description of when to use it, and instructions for carrying out the workflow.
- **Optional scripts**: Code used to perform parts of the workflow.
- **Optional references**: Supporting documentation the agent can consult when needed.

Uber describes three stages of loading a skill:

| Stage | What the agent loads | Purpose |
| --- | --- | --- |
| Always loaded | Name and description, about 100 tokens | Decide whether the skill applies to the task. |
| When invoked | The instruction body, kept under 500 lines | Follow the workflow. |
| On demand | Scripts and reference files | Access supporting material only when a step needs it. |

This **progressive loading** lets an agent discover thousands of skills without putting every workflow's full instructions into its context upfront.
