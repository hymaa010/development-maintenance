---
name: development-maintenance
description: Use when implementing, debugging, refactoring, reviewing, or changing the ASDLA project, including its application, CLI, Electron GUI, agents, MCP integrations, ML workflows, configuration, scripts, tests, and documentation. Enforces portable, environment-independent changes and the smallest complete solution.
---

# ASDLA Development Maintenance

Make changes that are correct for the project—not merely changes that happen to work on the machine currently running the agent. Keep the implementation small, complete, portable, and consistent with the existing architecture.

## 1. Understand before changing

1. Read the request and inspect the relevant code before proposing or editing a solution.
2. Trace the real execution path: callers, shared services, interfaces, schemas, configuration, tests, fixtures, exports, and downstream consumers.
3. For a bug, identify the root cause and all affected call sites. Fix it at the appropriate shared layer rather than patching one symptom or one caller.
4. Establish which behavior is expected across the project and which is intentionally specific to one interface, platform, toolchain, or deployment environment.
5. Check what the change could break, especially persisted user work, model/data artifacts, external integrations, and existing workflows.

## 2. Keep the project portable

Treat portability and environment independence as correctness requirements, not optional polish.

- **Never encode a developer's machine into project behavior.** Do not add or preserve assumptions about a particular user's home directory, username, checkout location, drive, mount, workspace layout, installed executable location, or local environment.
- **Discover paths from the project or runtime.** Resolve project-relative resources from a reliable project/root location or an explicitly supplied base directory. Do not rely on the process's current working directory unless that is an intentional and documented contract.
- **Build paths with the platform's path utilities.** Use the language/runtime's path-joining and normalization APIs rather than concatenating path strings or embedding platform-specific separators. Treat paths as paths, not ordinary strings.
- **Separate configuration from implementation.** Values that legitimately vary by machine or deployment should come from supported configuration, environment variables, command-line options, or runtime discovery. Provide safe defaults and update example configuration and validation. Never replace one hardcoded local value with another.
- **Handle platform differences deliberately.** Consider Windows, Linux, and macOS where supported: path separators, drive/UNC paths, case sensitivity, permissions, executable discovery, shell behavior, quoting, line endings, and process invocation. Prefer cross-platform runtime APIs over shell-specific workarounds.
- **Preserve user portability.** Do not silently rewrite configuration, generated files, or project metadata to match the current machine. Do not commit local paths, credentials, machine identifiers, or environment-specific artifacts.
- **Validate the actual portability boundary.** Test path resolution and configuration with representative different roots and platform-style inputs where practical. If only one operating system is available, use focused tests and clearly state what was not verified.

When a machine-specific failure appears, first determine whether the underlying assumption is invalid, missing configuration, incorrect project-root discovery, or an unsupported environment. Fix that general cause. Do not make the current machine the new source of truth.

## 3. Preserve ASDLA workflow consistency

ASDLA spans multiple entry points and connected stages. A change is incomplete if it breaks another expected route through the same capability.

- **Electron and CLI parity:** When changing user-facing functionality, inspect both the Electron GUI and CLI. If both are intended to expose the capability, implement and verify both. Reuse shared business logic instead of maintaining divergent implementations. If a feature is intentionally interface-specific, keep its scope explicit.
- **Agent and orchestration flow:** For agent, graph, session, or tool changes, inspect the relevant orchestration, state/persistence, model/service abstraction, and tool-calling paths. Preserve existing contracts and session behavior.
- **MCP and integrations:** Check affected MCP tools, schemas, clients, timeouts, error propagation, and consumers. Do not assume an integration or external executable exists merely because it is available on the current machine.
- **ML and accelerator workflow:** Trace affected stages and their inputs/outputs. Preserve compatibility between model preparation, training, conversion, HLS/hardware-facing stages, and downstream consumers where applicable. Do not claim a hardware or EDA stage was verified when the required tool or environment was unavailable.
- **Configuration and setup:** When changing runtime requirements, update the relevant environment examples, defaults, validation, dependency manifests/lockfiles, setup instructions, and launch paths.
- **Shared behavior:** Put cross-interface or cross-stage behavior in the existing appropriate shared layer. Avoid duplicating logic or introducing a new abstraction without a demonstrated need.

## 4. Choose the smallest complete solution

Before writing code, use this decision order and stop at the first option that fully solves the task:

1. Is the requested behavior actually needed? Do not add unrequested features, flexibility, or speculative future-proofing.
2. Does the project already have a helper, service, component, pattern, or abstraction that should be reused?
3. Does the language standard library or a native platform/runtime feature already solve it?
4. Can an already-installed dependency solve it cleanly?
5. What is the smallest clear implementation that fully works?

Prefer deletion or reuse over new code. Avoid unnecessary wrappers, conversions, abstractions with only one implementation, options, dependencies, boilerplate, and unrelated refactoring. Keep the project's existing layers, conventions, and interfaces.

Be economical with implementation, never with understanding or completion. A short diff is not a good diff if it leaves callers, configuration, interfaces, or tests broken. A one-liner that is difficult to understand is not simpler.

## 5. Protect correctness and safety

Never remove or weaken validation at trust boundaries, meaningful error handling, security controls, accessibility, data-loss protections, or checks needed for reliable hardware/EDA flows just to reduce code.

Keep existing validation and error behavior when moving or consolidating code. Between similarly small solutions, choose the one that handles edge cases correctly.

For non-trivial new logic—such as branches, loops, parsers, path resolution, configuration selection, process execution, persistence, or security-sensitive behavior—add a focused test or runnable self-check. Trivial changes do not need artificial tests.

## 6. Verify the whole affected change

- Run focused tests first, then the relevant broader checks.
- Verify every affected interface and integration path, not only the one used during development.
- Check platform-sensitive behavior with representative inputs. Do not claim cross-platform verification based only on a successful run on one machine.
- Inspect the final diff for accidental local paths, machine-specific values, secrets, generated artifacts, unrelated changes, and unnecessary complexity.
- If a required tool, platform, credential, or external service is unavailable, report the limitation instead of substituting an unverified assumption.

## 7. Report clearly

Summarize the implementation and the affected project surfaces. State which checks actually ran and their results. Finish with one or two concise lines identifying what was skipped or not verified and any remaining risk.

## Guiding principles

- Fix the cause, not the symptom.
- Make the project portable; never encode the current developer machine.
- Read broadly enough to understand the impact, then change as little as possible.
- The smallest complete, verified solution wins—not the smallest partial implementation.
