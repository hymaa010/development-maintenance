# ASDLA Development Maintenance

A project-aware coding skill for maintaining the Application-Specific Deep Learning Accelerator Designer (ASDLA). It combines disciplined, minimal implementation practices with explicit safeguards for portability, environment independence, and consistency across the project's interfaces and workflow stages.

## Contents

- `SKILL.md` — the complete skill instructions.

## What it enforces

- **Portable by design:** no machine-specific paths or assumptions; use runtime/project-root discovery, path utilities, and explicit configuration.
- **Cross-platform correctness:** account for supported operating-system differences and verify portability boundaries rather than fixing only the current machine.
- **ASDLA consistency:** consider Electron, CLI, agent orchestration, MCP integrations, and relevant ML/accelerator workflow stages when changing shared behavior.
- **Small, complete changes:** understand the real execution path, reuse existing code and dependencies, avoid speculative abstractions, and fix root causes.
- **Meaningful verification:** test non-trivial logic and every affected interface; report checks and limitations honestly.

## Use

Install this skill in the skills directory supported by your coding agent, preserving the `SKILL.md` filename and its frontmatter. The instructions are intended for work in the ASDLA project repository and should be used with the project's own source, configuration, and conventions.

## Inspiration and attribution

The minimal-change decision process and emphasis on reading before editing were informed by [Ponytail](https://github.com/DietrichGebert/ponytail), by Dietrich Gebert. This repository does not include or redistribute the Ponytail skill; it independently expresses selected practices in an ASDLA-specific workflow.
