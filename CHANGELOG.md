# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `citation-tracker` CLI: asks AI answer engines (Google AI Overviews, Bing, Perplexity, ChatGPT, Claude, Gemini) a list of queries in a Chrome you launch yourself and records every cited source to JSONL and CSV.
- `citation-tracker report`: per-engine answer and citation rates, target citation counts, most cited domains and a query-by-engine matrix.
- `report --by-tag` groups citation counts and answer rates by query tag, in Markdown and JSON.
- `--input` accepts literal and shell-expanded lists of JSONL files, including `*.jsonl` on Windows.

### Changed

- CI runs on Windows and macOS as well as Linux.

[Unreleased]: https://github.com/cartiq-ai/cartiq-citation-tracker/commits/main
