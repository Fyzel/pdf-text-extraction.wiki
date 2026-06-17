# Usage

## Basic Usage

```sh
python main.py /path/to/document.pdf
```

The tool processes the PDF and writes output to a directory alongside the original file. See [Output Format](Output-Format) for the full directory structure.

## Command-Line Options

| Argument             | Required | Default | Description                                                                                                                                                                                               |
|----------------------|----------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `<pdf_path>`         | Yes      | —       | Path to the source PDF.                                                                                                                                                                                   |
| `--dpi-scale N`      | No       | `2.0`   | Page render scale factor (`2.0` ≈ 144 DPI). Higher values give sharper page images and better OCR of small or dense text, at the cost of larger images and slower rendering. Also accepts `--dpi-scale=N`. |
| `--include-comments` | No       | off     | Append PDF comment annotations (sticky notes, highlight/underline/strikeout notes, FreeText) to each page as a `## Comments` section. Excluded by default.                                                  |

The scale applies to both the full-page renders in Phase 1 and the diagram crops in Phase 2, so figure crops stay at the same resolution as the page.

```sh
# render at ~288 DPI for clearer capture
python main.py /path/to/document.pdf --dpi-scale 4

# include PDF reviewer comments in the Markdown output
python main.py /path/to/document.pdf --include-comments
```

Invalid arguments (missing value, non-numeric, or a value of zero or less) exit with code `1`.

## What Happens During Processing

The tool runs in three phases:

**Phase 1 — Image Rendering**
Each PDF page is rendered as a JPEG image using all available CPU cores. Progress is saved to `state.json` after each page.

**Phase 2 — OCR**
Each page image is sent to the configured Ollama instance(s). The model extracts text, flags whether the page contains a diagram, and recognises tables. When a diagram is flagged, the figure is cropped at its exact bounds taken from the PDF's embedded image objects (the model's bounding box is only used as a fallback for vector-only figures). If multiple Ollama instances are configured, pages are distributed across them concurrently.

Blank pages are detected before the OCR call and skipped, so no request is sent for them. A page counts as blank when the PDF has no extractable text or vector drawings on it **and** its rendered image is near-uniformly white (which also catches scanned, image-only blank pages). A skipped page is recorded as done and appears in the combined output as an empty page (a `<!-- blank page -->` marker), so resuming and page numbering stay intact.

When `--include-comments` is set, the page's PDF comment annotations — sticky notes, FreeText boxes, and the popup notes on highlight/underline/strikeout markup — are read directly from the PDF and appended to the page as a `## Comments` section (`- **Author** (Type): content`). This recovers comment text that is not part of the rendered image the model sees. Comments are excluded by default; the page text is otherwise unchanged.

**Phase 3 — Combine**
All per-page Markdown files are merged into a single `.md` file in the same directory as the original PDF.

A summary is printed on completion:
```
Done: /path/to/document.md
  Pages total:        42
  Image rendered:     42
  Image failed:        0
  OCR succeeded:      41
  OCR failed:          1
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
