# Error Codes

Each exit code maps to exactly one error condition.

| Exit Code | Condition                                                        |
|-----------|------------------------------------------------------------------|
| 0         | Success                                                          |
| 1         | Missing PDF path, or invalid command-line arguments              |
| 2         | PDF file not found                                               |
| 3         | PDF file not readable or inaccessible                            |
| 4         | No Ollama instances reachable                                    |
| 5         | All pages failed image rendering                                 |
| 6         | All pages failed OCR processing                                  |
| 7         | Output file write error                                          |
| 8         | `state.json` does not match the current PDF (path or page count) |

---

## Exit 0 — Success

Processing completed. The combined Markdown file has been written.

---

## Exit 1 — Missing PDF path or invalid arguments

**Cause:** No file path was supplied, or an option was malformed — e.g. `--dpi-scale` with a missing, non-numeric, or non-positive value, or `--rerun-pages` with a malformed spec, no reachable prior `state.json`, or no in-range pages.

**Fix:** Supply a PDF path and valid options:
```sh
python main.py /path/to/document.pdf
python main.py /path/to/document.pdf --dpi-scale 4
python main.py /path/to/document.pdf --rerun-pages 3,5,7-9
```

---

## Exit 2 — PDF file not found

**Cause:** The path provided does not exist on disk.

**Fix:** Verify the path is correct and the file exists:
```sh
ls /path/to/document.pdf
```

---

## Exit 3 — PDF file not readable or inaccessible

**Cause:** The file exists but cannot be opened — typically a permissions issue.

**Fix:** Check file permissions:
```sh
# macOS / Linux
ls -l /path/to/document.pdf

# Windows (PowerShell)
Get-Acl "C:\path\to\document.pdf"
```

---

## Exit 4 — No Ollama instances reachable

**Cause:** None of the Ollama instances in `ollama.json` responded to the health check at startup.

**Fix:**
1. Verify Ollama is running on the target host
2. Check the `url` values in `ollama.json` are correct
3. Confirm network connectivity to remote hosts
4. Test manually:
   ```sh
   curl http://localhost:11434/api/tags
   ```

See [Configuration](Configuration) for `ollama.json` setup.

---

## Exit 5 — All pages failed image rendering

**Cause:** PyMuPDF could not render any page of the PDF as a JPEG. This usually indicates a corrupt or encrypted PDF.

**Fix:**
1. Verify the PDF opens correctly in a PDF viewer
2. If the PDF is password-protected, remove the password before processing
3. Try re-exporting the PDF from its source application
4. Check the log output for the specific render error on each page

Partial page failures (some pages render, some do not) are non-fatal — processing continues and failed pages are noted in the summary.

---

## Exit 6 — All pages failed OCR processing

**Cause:** Every page image was sent to Ollama but no instance returned a valid response. This may indicate an overloaded or misconfigured Ollama instance, or a model that is not loaded.

**Fix:**
1. Verify the model is pulled on each instance:
   ```sh
   ollama list
   ```
2. Check Ollama logs for errors on the host
3. Test a manual OCR request against the instance
4. If using multiple instances, verify at least one is healthy

Partial OCR failures (some pages succeed, some fail) are non-fatal — failed pages are skipped in the combined output.

---

## Exit 7 — Output file write error

**Cause:** The combined Markdown file could not be written to disk. Typically a permissions issue or full disk.

**Fix:**
1. Check available disk space in the output directory
2. Verify write permissions on the directory containing the PDF
3. Ensure no other process has the output `.md` file locked open

Per-page `.md` file write failures during Phase 2 are non-fatal and do not trigger this exit code — only the final combine step failing produces Exit 7.

---

## Exit 8 — `state.json` does not match the current PDF

**Cause:** An existing `state.json` in the working directory describes a different document than the one being processed — either its stored PDF path differs, or its page count no longer matches (e.g. the PDF was replaced or edited since the prior run). Continuing would risk a `KeyError` while resuming/re-running or reprocessing the wrong document, so the run fails fast instead.

**Fix:** Start a fresh run by removing the stale state and its working directory:
```sh
# macOS / Linux
rm -rf /path/to/document/

# Windows (PowerShell)
Remove-Item -Recurse -Force "C:\path\to\document\"
```
Then re-run `python main.py /path/to/document.pdf`. This affects both normal resume and `--rerun-pages`, since both validate `state.json` against the current PDF at startup.
