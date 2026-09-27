# Getting Started

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Python | 3.14+ | |
| Ollama | Latest | Must be running before use |
| `qwen2.5vl` model | 7b or 32b | Pull via Ollama before first run |

### Pull the Ollama model

```sh
# Faster, suitable for most machines with ~16GB VRAM
ollama pull qwen2.5vl:7b

# Higher accuracy, requires ~20GB available memory
ollama pull qwen2.5vl:32b
```

## Installation

```sh
git clone https://github.com/Fyzel/pdf-text-extraction.git
cd pdf-text-extraction
python -m venv .venv
```

Activate the virtual environment:

**Windows (PowerShell)**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```sh
source .venv/bin/activate
```

Install dependencies:
```sh
pip install -r requirements.txt
```

### Changing dependencies

Dependencies are managed with [pip-tools](https://github.com/jazzband/pip-tools):

| File | Role |
|------|------|
| `requirements.in` | Direct dependencies only — edit this file |
| `requirements.txt` | Pinned lock file generated from `requirements.in` — do not edit by hand |

To add, remove, or upgrade a package, edit `requirements.in` and regenerate the lock file:

```sh
pip install pip-tools
pip-compile --strip-extras requirements.in                          # re-lock, keeping existing pins
pip-compile --strip-extras --upgrade-package pylint requirements.in # upgrade one package
```

Commit both files together. Dependabot also re-runs `pip-compile`, so its update PRs only propose versions that satisfy every package's constraints.

## Configuration

Copy the sample configuration and edit it to point at your Ollama instance:

```sh
cp ollama.sample.json ollama.json
```

Edit `ollama.json` — see [Configuration](Configuration) for full schema details.

## Verify Setup

```sh
python main.py --help
```

If Ollama is not running or unreachable, the tool will exit with [Exit Code 4](Error-Codes#exit-4-no-ollama-instances-reachable).
