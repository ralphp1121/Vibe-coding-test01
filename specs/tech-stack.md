# Metric Insight Agent Tech Stack

## Application Type

Command-line Python tool for local metric ingestion, analysis, and report generation.

## Language

- Python 3.

## Core Integration

- OpenAI Python SDK.
- Chat Completions API only.
- A default model may be fixed in the application, with optional override through configuration.

## Input Strategy

The tool should support multiple local input formats over time. The first implementation should prioritize common, easy-to-verify formats before expanding.

Initial candidates:

- JSON.
- CSV.
- Plain text or log files.

Future candidates:

- JSONL.
- YAML.
- Export formats from observability or billing tools.
- Metrics API ingestion, if later required.

## Output Strategy

- Always print a quick, short terminal summary.
- Save richer findings in formats relevant to the analysis.
- The first report format should be Markdown because it is readable, shareable, and easy to diff.
- JSON output can be added when downstream automation needs structured results.

## Configuration

Use a mixed configuration model:

- Environment variables for secrets such as `OPENAI_API_KEY`.
- CLI flags for per-run choices such as input path, output path, output format, and model override.
- Optional config file for reusable defaults.

Configuration precedence should be explicit:

1. CLI flags.
2. Config file.
3. Environment variables.
4. Application defaults.

## Testing

- Unit tests for parsers, metric summarization, configuration loading, and output formatting.
- Mocked tests for OpenAI API calls.
- End-to-end CLI tests using small fixture files.

## Tooling Preferences

- Prefer simple, maintainable dependencies.
- Keep OpenAI request construction isolated from parsing and report formatting.
- Avoid framework-heavy architecture until the CLI requirements justify it.

## Technologies To Avoid

- Web application frameworks for the initial version.
- The OpenAI Responses API.
- Direct raw HTTP calls to OpenAI unless the SDK cannot support a required behavior.

## Unresolved Details

- Exact Python version floor.
- Packaging approach.
- Preferred test runner and formatter.
- Final set of first-release input and output formats.
