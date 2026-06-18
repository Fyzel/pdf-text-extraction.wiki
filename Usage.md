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
| `--include-links`    | No       | off     | Rewrite plain text as Markdown links using the PDF's embedded URI hyperlinks (e.g. `[text](https://…)`). Only external URI links are applied; internal page jumps are skipped. Fenced code, table rows, and existing links are left untouched. Excluded by default. |
| `--rerun-pages SPEC` | No       | —       | Reprocess specific pages from a previous run. `SPEC` is a comma-separated list of page numbers and/or `N-M` ranges, e.g. `3,5,7-9`. The selected pages' artifacts are archived, then regenerated. Also accepts `--rerun-pages=SPEC`. Requires an existing `state.json`. |

The scale applies to both the full-page renders in Phase 1 and the diagram crops in Phase 2, so figure crops stay at the same resolution as the page.

```sh
# render at ~288 DPI for clearer capture
python main.py /path/to/document.pdf --dpi-scale 4

# include PDF reviewer comments in the Markdown output
python main.py /path/to/document.pdf --include-comments

# rewrite plain text as Markdown links from the PDF's embedded hyperlinks
python main.py /path/to/document.pdf --include-links

# reprocess pages 3, 5, and 7–9 from a previous run
python main.py /path/to/document.pdf --rerun-pages 3,5,7-9
```

Invalid arguments (missing value, non-numeric, or a value of zero or less) exit with code `1`. A malformed `--rerun-pages` spec (non-integer, descending range, or a page below `1`) also exits with code `1`.

## What Happens During Processing

The tool runs in three phases:

**Phase 1 — Image Rendering**
Each PDF page is rendered as a JPEG image using all available CPU cores. Progress is saved to `state.json` after each page.

**Phase 2 — OCR**
Each page image is sent to the configured Ollama instance(s). The model extracts text, flags whether the page contains a diagram, and recognises tables. When a diagram is flagged, the figure is cropped at its exact bounds taken from the PDF's embedded image objects (the model's bounding box is only used as a fallback for vector-only figures). If multiple Ollama instances are configured, pages are distributed across them concurrently.

Before each page is written, the model's Markdown is cleaned up against the PDF's own structure: heading levels are corrected from the PDF font hierarchy, soft-wrapped paragraph lines are reflowed into one line per paragraph (with stray whole-paragraph emphasis removed), list markup is normalised, and tables are replaced with versions read straight from the PDF. See [Output Format](Output-Format#headings) for details.

Blank pages are detected before the OCR call and skipped, so no request is sent for them. A page counts as blank when the PDF has no extractable text or vector drawings on it **and** its rendered image is near-uniformly white (which also catches scanned, image-only blank pages). A skipped page is recorded as done and appears in the combined output as an empty page (a `<!-- blank page -->` marker), so resuming and page numbering stay intact.

When `--include-comments` is set, the page's PDF comment annotations — sticky notes, FreeText boxes, and the popup notes on highlight/underline/strikeout markup — are read directly from the PDF and appended to the page as a `## Comments` section (`- **Author** (Type): content`). This recovers comment text that is not part of the rendered image the model sees. Comments are excluded by default; the page text is otherwise unchanged.

When `--include-links` is set, the page's embedded URI hyperlinks are read directly from the PDF and the plain anchor text is rewritten in place as a Markdown link (`[text](uri)`). This recovers link targets the model cannot see, since a URL lives in the PDF's link objects rather than the rendered pixels. Only external URI links (http/https/mailto/…) are applied — internal page jumps are skipped, as per-page Markdown files have no stable cross-page target. Anchor text inside fenced code, table rows, and existing links is left untouched, and special characters in the anchor or URL are escaped so the result stays valid Markdown. Links are excluded by default.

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

Before resuming, the existing `state.json` is validated against the current PDF: its stored path and page count must match. If they don't — for example the PDF was replaced or edited since the prior run, or a `state.json` from a different document is present — the run fails fast with [Exit Code 8](Error-Codes#exit-8-statejson-does-not-match-the-current-pdf) rather than risking a crash or processing the wrong document. Remove the working directory to start fresh.

## Re-running Specific Pages

If a few pages came out wrong — bad OCR, a missed diagram, a malformed table — you can reprocess just those pages without re-running the whole document. Pass `--rerun-pages` with a comma-separated list of page numbers and/or inclusive `N-M` ranges:

```sh
python main.py /path/to/document.pdf --rerun-pages 3,5,7-9
```

For each selected page the tool:

1. **Archives** the page's existing image, cropped diagrams, and per-page Markdown — plus the combined `.md` output — into a new versioned directory under the working directory (`<stem>/_archive/v1/`, `v2/`, … one per rerun). Files are **moved, not deleted**, so the previous output is preserved for comparison or error analysis. See [Output Format](Output-Format#archived-artifacts) for the layout.
2. **Resets** those pages' state in `state.json` (clears the image/OCR/diagram flags) and clears the combined-output flag.
3. **Reprocesses** the selected pages through rendering and OCR, then **reassembles** the full combined `.md`.

Pages already processed and not listed are left untouched and reused as-is.

Notes:

- Requires an existing `state.json` — the page must have been processed in a prior run. Running `--rerun-pages` with no prior run exits with code `1`.
- The existing `state.json` must match the current PDF (same path and page count); a mismatch exits with code `8`. See [Resuming an Interrupted Run](#resuming-an-interrupted-run).
- Page numbers outside the document's range are skipped with a warning; the valid pages still run. If none are valid, the command exits with code `1`.
- Each rerun creates its own `_archive/vN/` version, so repeated reruns never overwrite earlier archives.

## Processing Multiple PDFs

Run the command once per file:

```sh
python main.py /path/to/file1.pdf
python main.py /path/to/file2.pdf
```

Each PDF gets its own output directory and `state.json`.
