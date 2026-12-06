# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.4] - 2026-12-06

### Fixed
- `\(a\)\(b\)`, `\(x\)\[y\]` and `\(a\)$5` no longer lose all their math: a space is kept after a converted inline formula that is directly followed by `$` or another bracket pair.

## [0.1.3]

### Changed
- CI: uv is pointed at the interpreter from setup-python (`UV_PYTHON`, no interpreter downloads), steps run with `bash -eo pipefail`, every step keeps its output, and a final step always writes the step results, the versions and the last 60 lines of a failing step to the job summary.

## [0.1.2]

### Changed
- CI: actions that run on Node 24 (`actions/checkout@v5`, `actions/setup-python@v6`), uv pinned to 0.13.9, read-only token, 15-minute job limit, a step that prints the Python and uv versions and the number of checked-out files, and no weekly schedule (dependencies are locked, so it only repeated the same run).
- `uv run pytest -q` now ends with the `N passed` summary line (the extra `-q` in the pytest settings was removed).

## [0.1.1]

### Fixed
- CI: install uv with pip after setup-python and sync with `uv sync --locked`.

## [0.1.0]

### Added
- `normalize()` and `analyze()`: rewrite `\( \)` and `\[ \]` to `$ $` and `$$ $$`, decide every other `$` by its pair, and escape currency and stray dollars as `\$`.
- Protected regions copied byte for byte: fenced code (also inside lists and quotes, also unclosed), indented code, code spans, HTML blocks and tags, autolinks, bare URLs.
- `StreamNormalizer` for token streams: holds a closing `$` at the end of the text until the next character arrives, leaves unclosed code spans alone and settles finished paragraphs and top-level list items whose settled part has no `$` or backslash so they are not processed again.
- Profiles `remark` (default) and `streamlit` (display math on its own lines, list and quote prefixes kept).
- `mathfence` command: `--explain` (table or JSON with a rule id per decision), `--check`, `--profile`, `--format`, `--lang en|ko`.
- English and Korean command line messages (`--lang`, `MATHFENCE_LANG`, `LC_ALL`, `LC_MESSAGES`, `LANG`).
- 94-case corpus, a lenient markdown-it-py judge and `bench/compare.py` comparing mathfence with no processing, escaping every `$` and a typical regex recipe.
- Streamlit replay example in `examples/streamlit_chat.py`.

[Unreleased]: https://github.com/LeeGyeongPil/mathfence/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/LeeGyeongPil/mathfence/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LeeGyeongPil/mathfence/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/LeeGyeongPil/mathfence/releases/tag/v0.1.0
