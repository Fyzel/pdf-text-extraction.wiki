# pdf-text-extraction

A command line tool that converts PDF files to Markdown using AI-powered OCR. Each page is extracted as text, diagrams are saved as separate images, and tables are rendered as Markdown tables — all combined into a single `.md` file.

## Features

- Extracts text from any PDF using `qwen2.5vl` vision model via Ollama
- Detects and saves diagrams as image files with Markdown references
- Reads tables directly from the PDF and renders them as well-formed Markdown
- Normalises list markup so nested bullets and numbered lists render correctly
- Corrects heading levels from the PDF's font hierarchy, and reflows soft-wrapped prose into clean Markdown paragraphs
- Skips blank pages, avoiding a wasted OCR call on empty pages
- Optionally extracts PDF comment annotations into a per-page Comments section
- Optionally rewrites plain text as Markdown links using the PDF's embedded URI hyperlinks
- Distributes OCR across multiple Ollama instances in parallel
- Resumes interrupted processing without re-doing completed pages
- Reprocesses specific pages on demand, archiving prior output for comparison

## Pages

- [Getting Started](Getting-Started) — prerequisites, installation, setup
- [Usage](Usage) — running the tool, options, output location
- [Configuration](Configuration) — `ollama.json` schema, model selection, performance tuning
- [Output Format](Output-Format) — directory structure, Markdown format, diagram references
- [Error Codes](Error-Codes) — exit codes and how to resolve each error
- [Testing](Testing) — running the test suite, live tests, test structure
