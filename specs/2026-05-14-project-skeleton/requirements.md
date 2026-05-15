# Project Skeleton Requirements

## Selected Roadmap Phase

Phase 1: Project Skeleton

## Feature Scope

Create the initial Python CLI project structure for Metric Insight Agent. The skeleton should be runnable locally, expose a clear command-line entry point, and validate basic runtime configuration without implementing metric ingestion or OpenAI analysis yet.

## User-Facing Behavior

- A user can run the CLI help command without configuring OpenAI credentials.
- A user can run the CLI version command without configuring OpenAI credentials.
- A user can run a `validate-config` command to check whether required configuration is present.
- If `OPENAI_API_KEY` is missing during `validate-config`, the tool exits with a clear actionable error.
- If `OPENAI_API_KEY` is present during `validate-config`, the tool reports that configuration is valid.

## Important Decisions

- Use a standard Python package with `pyproject.toml`.
- Use a `src/metric_insight_agent/` package layout.
- Expose the CLI command as `metric-insight`.
- Use `pytest` for the initial test suite.
- Do not introduce lint or formatting tools in this phase unless implementation requires them.

## Relevant Context

From `specs/mission.md`:

- The project is a command-line analysis tool for AI support engineers.
- The implementation language is Python.
- OpenAI calls must use the OpenAI Python SDK with Chat Completions.
- Configuration should support a practical mix of environment variables, config files, and CLI flags.

From `specs/tech-stack.md`:

- Environment variables should hold secrets such as `OPENAI_API_KEY`.
- CLI flags should handle per-run choices.
- Configuration precedence should eventually be explicit, but this phase only needs environment variable and CLI basics.

From `specs/roadmap.md`:

- Phase 1 requires a CLI entry point, basic argument parsing, configuration loading from environment variables and CLI flags, and a placeholder command that validates runtime setup.

## Constraints

- Help and version commands must not require OpenAI credentials.
- The placeholder validation command should not call the OpenAI API.
- The implementation should avoid web frameworks and avoid the OpenAI Responses API.
- Keep the structure small enough for later phases to extend without refactoring.

## Non-Goals

- Metric file ingestion.
- Local metric summaries.
- OpenAI API calls.
- Markdown or JSON report generation.
- Config file support beyond planning hooks.
- Full packaging and release automation.

## Dependencies And Assumptions

- Python 3 is available in the local development environment.
- `pytest` is acceptable for test execution.
- A default version string can be defined in the package until release automation exists.

## Open Questions

- Exact minimum supported Python version remains unresolved in the broader tech stack.
