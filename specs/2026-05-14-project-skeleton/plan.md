# Project Skeleton Plan

## 1. Package Structure

- [ ] Create `pyproject.toml` with project metadata, package discovery, CLI script entry point, and test dependency.
- [ ] Create `src/metric_insight_agent/` with package initialization and version metadata.
- [ ] Add a minimal README or module-level usage note only if needed for local execution.
- [ ] Verify the package can be imported locally.

## 2. CLI Entry Point

- [ ] Implement the `metric-insight` CLI entry point.
- [ ] Add help output.
- [ ] Add version output.
- [ ] Add a placeholder `validate-config` command.
- [ ] Keep command parsing simple and dependency-light.
- [ ] Verify help and version commands run without `OPENAI_API_KEY`.

## 3. Configuration Loading

- [ ] Add configuration code that reads `OPENAI_API_KEY` from the environment.
- [ ] Add basic CLI flag structure for future model or config overrides only where useful.
- [ ] Ensure `validate-config` succeeds when `OPENAI_API_KEY` is present.
- [ ] Ensure `validate-config` fails clearly when `OPENAI_API_KEY` is missing.
- [ ] Avoid making any OpenAI API call in this phase.

## 4. Tests

- [ ] Add `pytest` test structure.
- [ ] Test CLI help behavior.
- [ ] Test CLI version behavior.
- [ ] Test `validate-config` without `OPENAI_API_KEY`.
- [ ] Test `validate-config` with `OPENAI_API_KEY`.
- [ ] Verify tests can be run with `pytest`.

## 5. Final Verification

- [ ] Run the CLI help command.
- [ ] Run the CLI version command.
- [ ] Run `validate-config` with and without `OPENAI_API_KEY`.
- [ ] Run the automated test suite.
- [ ] Confirm the implementation remains limited to Phase 1 scope.
