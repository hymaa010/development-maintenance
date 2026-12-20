---
name: development-maintenance
description: Use when implementing or changing project functionality, scripts, dependencies, configuration, environment variables, APIs, integrations, GUI/CLI behavior, build or run workflows, tests, or documentation. Helps deliver the smallest complete change while keeping the repository consistent.
---

# Development Maintenance

Keep changes small, complete, and consistent with the existing codebase. Be economical with new code, not with the work needed to finish the task.

## Workflow

1. **Understand the scope.** Read the requested task and the code it touches. Trace relevant callers, shared services, interfaces, tests, fixtures, configuration, and exports before editing. For bug fixes, search for all callers of the affected function and fix the root cause at the appropriate shared layer.
2. **Check interface parity.** When changing a user-facing feature in the Electron GUI, inspect the corresponding CLI flow, and vice versa. If the capability is expected in both, implement it in both and verify both paths. Reuse shared business logic where the project already has an appropriate pattern; avoid duplicating the implementation. Do not force parity for a feature that is intentionally interface-specific—make that scope explicit.
3. **Check related project files.** Look only where the change could have an effect:
   - **Platform scripts:** Check equivalent `.sh`, `.bat`, or `.ps1` scripts when changing a script.
   - **Dependencies:** Update relevant dependency manifests and lockfiles when dependencies change.
   - **Environment/configuration:** Update applicable `.env.example` files, defaults, validation, and setup instructions when configuration changes.
   - **Documentation:** Update guides and API or architecture docs when their described behavior becomes inaccurate.
   - **Agent context:** Update existing skills or instructions only when the change makes them inaccurate or documents a genuinely recurring workflow.
   - **Integration and quality:** Check affected API/MCP consumers, GUI/CLI paths, schemas, tests, CI, Docker, and deployment configuration.
4. **Choose the smallest complete solution.** Prefer existing helpers, components, dependencies, interfaces, and conventions. Avoid unnecessary abstractions, wrappers, options, dependencies, boilerplate, speculative flexibility, and unrelated refactoring. Keep validation, error handling, security, accessibility, and data-safety protections intact. Do not mistake a small diff for a complete change.
5. **Verify the change.** Add a focused test or self-check for non-trivial new behavior. Run the relevant tests or checks for each affected interface. If something cannot be tested, say so rather than implying it works.
6. **Report clearly.** Summarize what changed, related files updated, and checks actually run. In one or two final lines, state what you intentionally skipped or did not verify, plus any known risk the user should know.

## Guiding principle

The smallest complete change wins—not the smallest partial implementation.
