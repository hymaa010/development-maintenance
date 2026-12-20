# Development Maintenance Skill

A standalone agent skill for making small, complete, and consistent changes to software projects.

## Contents

- `SKILL.md` — the complete skill instructions and workflow.

## Use

Use this repository as the source for the `development-maintenance` skill. Copy the skill into the skills directory supported by your coding agent, preserving the `SKILL.md` filename and its frontmatter.

The skill is designed to be project-agnostic. It asks the agent to inspect the target project's own conventions and relevant files rather than assuming a particular framework, repository layout, or toolchain.

## Scope

The skill guides agents to:
- Understand the affected code and its callers before editing.
- Check GUI/CLI parity when both interfaces should support a feature.
- Update related configuration, scripts, dependencies, docs, and integrations when needed.
- Prefer the smallest complete solution.
- Verify affected behavior and report what was and was not tested.
