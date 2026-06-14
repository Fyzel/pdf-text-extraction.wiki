# Configuration

All configuration lives in `ollama.json`. The file is never committed to version control — copy `ollama.sample.json` as a starting point.

## File Location

The tool searches for `ollama.json` in this order:

1. Same directory as the PDF file being processed
2. Project directory (where `main.py` lives)
3. Built-in default: `http://localhost:11434` with model `qwen2.5-vl:7b`

## Schema

```json
{
  "max_render_workers": 4,
  "instances": [
    { "url": "http://host-a:11434", "model": "qwen2.5-vl:32b" },
    { "url": "http://host-b:11434", "model": "qwen2.5-vl:7b" }
  ]
}
```

### Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `max_render_workers` | No | All CPU cores | Maximum parallel processes for PDF-to-JPEG rendering |
| `instances` | Yes | localhost fallback | List of Ollama instances to use for OCR |
| `instances[].url` | Yes | — | Base URL of the Ollama instance |
| `instances[].model` | No | `qwen2.5-vl:7b` | Model to use on this specific instance |

## Model Selection

| Available memory | Recommended model | Notes |
|-----------------|-------------------|-------|
| ~16GB VRAM | `qwen2.5-vl:7b` | Fast throughput, good accuracy |
| ≥20GB (unified or VRAM) | `qwen2.5-vl:32b` | Higher accuracy on complex or dense pages |

Different instances can run different model sizes. A host with more memory can run the larger model while a second host runs the smaller model — the tool distributes pages across both concurrently.

## Performance Tuning

### `max_render_workers`

Controls how many CPU cores are used during PDF-to-JPEG rendering (Phase 1). Defaults to all available cores. Set this lower to leave cores available for other processes:

```json
{ "max_render_workers": 4 }
```

### Multiple Ollama Instances

Add more entries to `instances` to increase OCR throughput. Each instance gets its own worker thread and pages are distributed in round-robin order:

```json
{
  "instances": [
    { "url": "http://host-a:11434", "model": "qwen2.5-vl:32b" },
    { "url": "http://host-b:11434", "model": "qwen2.5-vl:7b" },
    { "url": "http://host-c:11434", "model": "qwen2.5-vl:7b" }
  ]
}
```

Unreachable instances are automatically excluded at startup. If no instances respond, the tool exits with [Exit Code 4](Error-Codes#exit-4-no-ollama-instances-reachable).

## Minimal Configuration

Single local instance, all defaults:

```json
{
  "instances": [
    { "url": "http://localhost:11434" }
  ]
}
```
