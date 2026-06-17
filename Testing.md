# Testing

## Running Tests

### Default (mocked — no Ollama required)

```sh
pytest tests/
```

174 tests across unit, integration, and end-to-end layers. All Ollama HTTP calls are mocked — no running instance needed.

### Live tests (real Ollama required)

```sh
pytest -m live
```

6 end-to-end tests that run the full pipeline against real PDFs using an actual `qwen2.5vl:7b` instance. These are skipped automatically if no Ollama instance is reachable.

To run everything:

```sh
pytest tests/ -m "live or not live"
```

To explicitly exclude live tests:

```sh
pytest tests/ -m "not live"
```

## Test Structure

```
tests/
├── conftest.py              # session-scoped fixture generation for synthetic PDFs
├── fixtures/                # auto-generated synthetic PDFs (created at test session start)
├── data/                    # real PDFs used by integration and live tests
│   ├── images/              # reference diagram images for live test assertions
│   ├── test-001--one-page-text.pdf
│   ├── test-001--one-page-text-expected.md
│   ├── test-002--two-page-text.pdf
│   ├── test-002--two-page-text-expected.md
│   ├── test-003--three-page-text-diagram.pdf
│   ├── test-003--three-page-text-diagram-expected.md
│   ├── test-004--three-page-text-diagram.pdf
│   └── test-004--three-page-text-diagram-expected.md
├── unit/                    # unit tests — no I/O, no Ollama
├── integration/             # integration tests — real PyMuPDF, mocked Ollama
└── e2e/                     # end-to-end tests — full pipeline
    ├── test_pipeline.py     # mocked Ollama
    └── test_pipeline_live.py  # real Ollama (pytest -m live)
```

## Cleaning Manual Test Runs

Running `main.py` against the sample PDFs in `tests/data/` leaves generated output behind — a `<stem>/` working directory (`pages/`, `diagrams/`, `state.json`) and a `<stem>.md` combined file for each. Remove it with:

```sh
bin/clean-test-data
```

Portable POSIX `sh` — runs under Git Bash (Windows 11), Linux, and macOS. The source PDFs and the checked-in `*-expected.md` fixtures are left untouched.

## Layers

| Layer | What it tests | Ollama | Real PDFs |
|-------|--------------|--------|-----------|
| Unit | Individual functions in isolation | No | No |
| Integration | Phase 1–3 with real PyMuPDF, mocked HTTP | No | Synthetic + real |
| E2E (mocked) | Full pipeline, mocked Ollama server | No | Synthetic + real |
| E2E (live) | Full pipeline, real `qwen2.5vl:7b` | Yes | Real |

## Live Test Assertions

Each live test verifies:

- Exit code 0
- Correct page count and order in output Markdown
- No blockquote (`> `) prefixes injected by the model
- List markup is normalised — output is unchanged when re-run through the list normaliser
- Tables are well-formed — every Markdown table block has a consistent column count
- ≥ 85% text similarity against a human-verified expected `.md` file (via `difflib.SequenceMatcher`)
- For diagram PDFs: diagram directory exists, JPEG files extracted, `![Diagram` references in output, ≥ 75% pixel similarity against a reference image

## pytest Marker

The `live` marker is registered in `pytest.ini`. The live fixture probes `ollama.json` (falls back to `http://localhost:11434`) and skips the entire module if no instance responds.
