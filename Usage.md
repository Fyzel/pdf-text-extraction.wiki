# Usage

## Basic Usage

```sh
python main.py /path/to/document.pdf
```

The tool processes the PDF and writes output to a directory alongside the original file. See [Output Format](Output-Format) for the full directory structure.

## What Happens During Processing

The tool runs in three phases:

**Phase 1 — Image Rendering**
Each PDF page is rendered as a JPEG image using all available CPU cores. Progress is saved to `state.json` after each page.

**Phase 2 — OCR**
Each page image is sent to the configured Ollama instance(s). The model extracts text, identifies diagrams (returning bounding boxes), and recognises tables. If multiple Ollama instances are configured, pages are distributed across them concurrently.

**Phase 3 — Combine**
All per-page Markdown files are merged into a single `.md` file in the same directory as the original PDF.

A summary is printed on completion:
```
Total pages:          42
Images rendered:      42
Images failed:         0
Pages OCR'd:          41
Pages OCR failed:      1
Output:  /path/to/document.md
```

## Resuming an Interrupted Run

Re-run the same command:

```sh
python main.py /path/to/document.pdf
```

The tool reads `state.json` in the output directory and skips pages already completed. If processing was fully completed on a previous run, it exits immediately and prints the output path.

## Processing Multiple PDFs

Run the command once per file:

```sh
python main.py /path/to/file1.pdf
python main.py /path/to/file2.pdf
```

Each PDF gets its own output directory and `state.json`.
