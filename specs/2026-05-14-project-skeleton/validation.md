# Project Skeleton Validation

## Expected Behavior

- `metric-insight --help` displays usage information and exits successfully without OpenAI credentials.
- `metric-insight --version` displays the package version and exits successfully without OpenAI credentials.
- `metric-insight validate-config` checks local runtime configuration.
- `metric-insight validate-config` fails with a clear message when `OPENAI_API_KEY` is not set.
- `metric-insight validate-config` succeeds when `OPENAI_API_KEY` is set.

## Acceptance Checks

- A standard Python project skeleton exists with `pyproject.toml`.
- Source code lives under `src/metric_insight_agent/`.
- The CLI command is named `metric-insight`.
- The CLI does not require OpenAI credentials for help or version output.
- The validation command does not contact the OpenAI API.
- Error messages are clear enough for a support engineer to fix missing configuration.

## Automated Tests

Run:

```bash
pytest
```

The test suite should cover:

- CLI help exits successfully.
- CLI version exits successfully.
- `validate-config` exits unsuccessfully without `OPENAI_API_KEY`.
- `validate-config` exits successfully with `OPENAI_API_KEY`.

## Manual Checks

Run:

```bash
metric-insight --help
metric-insight --version
metric-insight validate-config
OPENAI_API_KEY=test-key metric-insight validate-config
```

If the package is not installed, run the equivalent module command or use the project tooling defined in `pyproject.toml`.

## Regression Risks

- Accidentally requiring credentials for help or version output.
- Overbuilding configuration support before file ingestion or OpenAI analysis exists.
- Introducing a CLI structure that makes later subcommands difficult to add.
- Adding dependencies that are unnecessary for a small skeleton.

## Merge Readiness

- The feature spec requirements are implemented without expanding into Phase 2.
- Automated tests pass.
- Manual CLI checks pass or have a documented local-environment reason they could not be run.
- The worktree contains only intentional project skeleton changes.
