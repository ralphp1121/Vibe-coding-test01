# Metric Insight Agent Roadmap

## Phase 1: Project Skeleton

Create a minimal Python CLI project structure that can be installed or run locally.

Deliverables:

- CLI entry point.
- Basic argument parsing.
- Configuration loading from environment variables and CLI flags.
- Placeholder command that validates runtime setup.

Verification:

- The CLI runs locally and prints help.
- Missing required configuration produces a clear error.

## Phase 2: First File Ingestion

Support one local metrics file end to end, starting with common structured formats.

Deliverables:

- File path input.
- Parsers for CSV and JSON.
- Plain text or log-file ingestion for simple application logs.
- Normalized internal representation for parsed records.

Verification:

- Fixture files parse successfully.
- Malformed files produce actionable errors.

## Phase 3: Local Metric Summaries

Generate deterministic local summaries before calling OpenAI.

Deliverables:

- Basic counts and time range detection where data supports it.
- Error-rate summary.
- Latency summary.
- Model usage and cost summaries when fields are available.
- Simple anomaly and outlier detection.

Verification:

- Unit tests cover representative metrics fixtures.
- Summary output is stable and bounded.

## Phase 4: OpenAI Chat Completions Analysis

Send the prepared metrics context to OpenAI and request concise operational insight.

Deliverables:

- OpenAI Python SDK client wrapper using Chat Completions.
- Prompt template for support-engineering analysis.
- Default model with optional override.
- Error handling for authentication, rate limits, and API failures.

Verification:

- API calls are mocked in tests.
- Manual run succeeds when valid credentials are configured.

## Phase 5: Terminal Summary And Markdown Report

Provide the first useful end-to-end workflow.

Deliverables:

- Short terminal summary.
- Markdown report saved to disk.
- Report sections for key findings, suspected causes, supporting metrics, and recommended next checks.

Verification:

- One command ingests a local file, summarizes metrics, calls OpenAI, prints a short summary, and saves a Markdown report.

## Phase 6: Additional Formats And Configuration

Broaden practical usability after the first end-to-end path works.

Deliverables:

- Additional input formats based on real sample data.
- Optional config file support.
- JSON output for automation.
- Clear configuration precedence documentation.

Verification:

- End-to-end tests cover each supported input and output format.

## Phase 7: Hardening

Improve reliability, safety, and support-engineering ergonomics.

Deliverables:

- Better handling for large files through truncation, sampling, or aggregation.
- Redaction hooks for sensitive values in logs.
- More explicit OpenAI token and context budgeting.
- Better diagnostics for unsupported fields or sparse data.

Verification:

- Large fixture files remain bounded before OpenAI submission.
- Sensitive sample values are redacted in tests.
