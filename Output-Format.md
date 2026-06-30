# Output Format

## Directory Structure

Running the tool against `/path/to/my-document.pdf` produces:

```
/path/to/
├── my-document.pdf             ← original PDF (untouched)
├── my-document.md              ← final combined output
└── my-document/                ← working directory
    ├── state.json              ← processing state (resume support)
    ├── pages/
    │   ├── page_001.jpg        ← rendered page images
    │   ├── page_001.md         ← per-page Markdown
    │   ├── page_002.jpg
    │   ├── page_002.md
    │   └── ...
    ├── diagrams/               ← only created if diagrams are detected
    │   ├── page_001_diagram_1.jpg
    │   ├── page_003_diagram_1.jpg
    │   ├── page_003_diagram_2.jpg
    │   └── ...
    └── _archive/               ← only created by --rerun-pages
        └── v1/                 ← one version per rerun
            ├── pages/
            │   └── page_003.jpg, page_003.md
            ├── diagrams/
            │   └── page_003_diagram_1.jpg
            └── my-document.md   ← combined output from before the rerun
```

The working directory and all intermediate files are retained after processing. This allows resuming if the run is interrupted and for inspection of per-page output.

## Combined Markdown File

`my-document.md` contains all pages concatenated in order. Each page is preceded by a header:

```markdown
--- PAGE 1 ---
Text extracted from page one of the PDF.

--- PAGE 2 ---
Text extracted from page two.

More text continuing on page two.
```

Pages that failed OCR are omitted from the combined file. The processing summary printed at the end of a run lists any skipped pages.

Blank pages are detected before OCR and skipped (no Ollama call). They are still recorded as done and kept in the combined output as an empty page, marked with an HTML comment so page numbering and resume state stay consistent:

```markdown
--- PAGE 4 ---
<!-- blank page -->
```

## Comments

When the tool is run with `--include-comments`, each page's PDF comment annotations are appended below the page text (and any diagram references) as a `## Comments` section. Each comment lists its author, annotation type, and content:

```markdown
## Comments

- **Alice** (Text): Please verify this figure against the source data.
- **Bob** (Highlight): Reword this sentence for clarity.
```

Only text-bearing annotations are included — sticky notes (`Text`), `FreeText`, and the popup notes attached to `Highlight`, `Underline`, `StrikeOut`, and `Squiggly` markup. Purely visual marks with no note text are ignored. Comments are excluded by default.

## Hyperlinks

When the tool is run with `--include-links`, the page's embedded URI hyperlinks are read directly from the PDF and the plain anchor text is rewritten in place as a Markdown link:

```markdown
See the [project documentation](https://example.com/docs) for details.
```

The URL lives in the PDF's link objects rather than the rendered pixels, so the vision model never sees it — reading the links from the PDF recovers the target. Only external URI links (http/https/mailto/…) are applied; internal page jumps are skipped, since per-page Markdown files have no stable cross-page target. Anchor text inside fenced code, table rows, and existing Markdown links is left untouched, and special characters in the anchor (`[`, `]`) or URL (`(`, `)`) are escaped so the output stays valid Markdown — e.g. a Wikipedia URL such as `https://en.wikipedia.org/wiki/Foo_(bar)` keeps an intact destination. Links are excluded by default.

## Diagrams

When the model detects a diagram on a page, the figure is cropped and saved to the `diagrams/` directory. The crop bounds come from the PDF's embedded image objects — the exact rectangle where each figure sits on the page — so crops are tight to the figure with no surrounding caption, heading, or body text. (For vector-only figures with no embedded raster image, the model's bounding box is used as a fallback.) The per-page Markdown file includes a relative image reference:

```markdown
Some surrounding text on the page.

![Diagram 1](diagrams/page_003_diagram_1.jpg)

More text below the diagram.
```

In the combined `my-document.md` output these references are rewritten to be relative to the file's own location. Because the combined file sits alongside the working directory (not inside it), the working-directory name is prepended:

```markdown
![Diagram 1](my-document/diagrams/page_003_diagram_1.jpg)
```

This keeps the image links valid when viewing `my-document.md` from its own directory.

Diagram files are named `page_NNN_diagram_M.jpg` where `NNN` is the zero-padded page number and `M` is the diagram index (starting at 1) within that page.

## Tables

Tables are rendered as Markdown table syntax directly in the text — they are not saved as separate image files:

```markdown
| Column A | Column B | Column C |
|----------|----------|----------|
| Value 1  | Value 2  | Value 3  |
| Value 4  | Value 5  | Value 6  |
```

For digital (non-scanned) PDFs, tables are read **directly from the PDF** using PyMuPDF's table detection rather than the vision model's transcription. This recovers the true column structure — including any blank leading/corner cells and row-label columns — so the header, separator, and body rows always have a consistent column count. Cells are aligned and padded for readability.

If a page has no machine-detectable table (for example a scanned/image-only page), the tool falls back to the model's own Markdown table output.

## Lists

List markup from the model is normalised before each page is written, so lists render correctly as CommonMark:

- Unordered items use a single `-` marker.
- Ordered items are renumbered sequentially (`1.`, `2.`, `3.`, …), even if the model emits out-of-order or non-numeric markers.
- Stray sub-item markers such as `A.` or `i.` under a numbered parent become proper nested numbered items.
- Nested items are re-indented to align under their parent's content, which is what CommonMark requires for a sub-list to render.

For example, model output like:

```markdown
1. perfecto vix
  A. exerci ridens feugait duo ut
```

is normalised to a valid nested list:

```markdown
1. perfecto vix
   1. exerci ridens feugait duo ut
```

Prose, tables, headings, and code are left untouched.

## Headings

Heading levels are corrected from the PDF's own structure rather than trusting the model's guess. The distinct heading font sizes across the document are ranked into levels (largest → `#`, next → `##`, and so on), and each page's headings are matched to that ranking:

- A heading the model flattened or mis-ranked (e.g. emitted `#` for a third-level heading) is rewritten at the correct level (`###`).
- A heading the model missed entirely — left as ordinary text — is promoted to the right level.
- An ordinary body sentence the model wrongly marked as a heading is demoted back to plain text.

This needs a digital PDF with selectable text. On a scanned/image-only PDF there are no font sizes to rank, so the model's own heading markup is left as-is.

Lines inside a fenced code block are left exactly as written, so a `#` comment or a heading-like line in a code sample is never rewritten. Fences are tracked per CommonMark: a block opened by a run of three or more backticks (or tildes) is closed only by a run of the same character that is at least as long and carries no info string, so a different or shorter marker inside the block does not end it early.

## Paragraphs and Emphasis

The model tends to mirror the PDF's visual line wrapping — breaking one paragraph across several lines — and sometimes wraps a whole paragraph in emphasis markers (`*…*`) that are not real emphasis. Both are cleaned up:

- The soft-wrapped lines of a paragraph are joined back into a single line.
- Emphasis markers that wrap an entire paragraph are removed; genuine inline emphasis (`a *word* here`) is preserved.

Table-of-contents and index entries are left alone: a line ending in a page reference (an arabic page number, or a short roman numeral such as `xii` in front matter) is treated as a complete entry and kept on its own line, so a contents page is not collapsed into one running paragraph. And when the model itself collapses a whole contents page onto a single run-on line, it is split back into one entry per line.

Headings, list items, table rows, blockquotes, fenced code blocks, and table-of-contents entries are never reflowed.

## Text Accuracy

The body text comes from the vision model's OCR, so occasional character-level errors remain — a transposed letter, a dropped comma — especially on dense or low-contrast pages. These are inherent to the model and are not corrected by the tool; raising `--dpi-scale` can help on small text. Structure (headings, lists, tables, paragraphs, diagrams) is corrected as described above.

## Archived Artifacts

When you reprocess pages with [`--rerun-pages`](Usage#re-running-specific-pages), the tool does not overwrite the previous output in place. Instead it **moves** the affected files into a versioned archive directory before regenerating them:

```
my-document/_archive/
├── v1/          ← first rerun
│   ├── pages/   ← archived page image(s) and per-page Markdown
│   ├── diagrams/← archived cropped diagram(s) for those pages
│   └── my-document.md   ← the combined output as it was before the rerun
└── v2/          ← second rerun, and so on
```

Each rerun gets the next sequential `vN` directory, so earlier archives are never clobbered. Only the files for the reprocessed pages are moved — untouched pages stay in `pages/` and `diagrams/`. This preserves the prior output for comparison or error analysis. The archives are kept indefinitely; delete `_archive/` manually if you no longer need them.

## `state.json`

Tracks processing progress to support resumption. Do not edit this file manually. Delete it (along with the working directory) to force a full re-process of a PDF.
