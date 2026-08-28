# Handwritten Notes CLI — Design Spec

A Python CLI tool (`notes`) that reads handwritten note images, extracts structured text via a pluggable OCR/vision backend, and stores them in a ChromaDB vector database for semantic search and metadata filtering. Designed to run on anything from an AWS free-tier instance (Tesseract) to a beefy CPU/GPU box (local multimodal LLM).

## Architecture

Monolithic CLI with subcommands. One tool, no background services, no MCP server. Follows [clig.dev](https://clig.dev/) conventions.

```
Image file → reader backend (Tesseract | EasyOCR | llama-server) → structured text
           → sentence-transformers (embedding) → ChromaDB (storage + search)
```

Key architectural decisions:
- **Pluggable reader backend.** The vision/OCR step is abstracted behind a common interface. Three backends available, chosen based on instance size:
  - **Tesseract** (~50 MB RAM) — free-tier viable, decent for clean handwriting
  - **EasyOCR** (~200-300 MB RAM) — better handwriting support, PyTorch-based
  - **llama-server** (~1.5 GB+ RAM) — best quality, understands context, generates summaries and tags
- **Vision and embedding are separate models.** The reader backend handles OCR/vision. A small sentence-transformers model (e.g., all-MiniLM-L6-v2) runs in-process for generating embeddings. This keeps embedding quality independent of the reader.
- **No daemonization.** Watch mode runs in foreground. Users manage backgrounding with systemd, tmux, etc.
- **Offline search.** Search, list, show, and delete operations only need ChromaDB — they work without the reader backend running.

## CLI Interface

### Subcommands

```
notes ingest <image-path>          # ingest a single image
notes ingest <directory>           # ingest all images in a directory
notes search "query"               # semantic search
notes search "query" --date 2026-03 --limit 10  # with filters
notes list                         # list all ingested notes
notes list --date 2026-03          # filter by date
notes show <id>                    # show full note text + metadata
notes delete <id>                  # remove a note
notes watch <directory>            # watch for new images, auto-ingest
```

### Global Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--backend` | `tesseract` | Reader backend: `tesseract`, `easyocr`, or `llama` |
| `--llama-url` | `http://localhost:8080` | llama-server endpoint (only used with `--backend llama`) |
| `--db-path` | `~/.local/share/notes/chroma` | ChromaDB storage location |
| `--json` | off | Machine-readable JSON output |
| `--verbose` / `-v` | off | Debug logging |
| `--config` | `~/.config/notes/config.toml` | Config file path |

Config file (TOML) provides defaults for all flags.

### Output

Human-readable by default. Structured JSON with `--json` for piping into other tools.

Search output example:
```
[a1b2c3] 2026-03-15 — Meeting notes about Q2 deadlines
  Tags: meetings, deadlines, Q2
  "...discussed project deadlines for the API migration, targeting end of April..."

[d4e5f6] 2026-03-02 — Budget review session
  Tags: budget, planning
  "...deadline for budget submissions is March 20th..."
```

## Data Pipeline

### Ingestion Flow

1. **Validate** — check file is a supported image format (`.jpg`, `.jpeg`, `.png`, `.webp`, `.bmp`, `.tiff`)
2. **Deduplicate** — compute SHA-256 hash of image content, skip if already ingested
3. **Read image** — pass image to the configured reader backend:
   - **Tesseract/EasyOCR**: returns `raw_text` only. `summary` and `tags` are left empty.
   - **llama-server**: sends image to `/completion` endpoint with a structured prompt requesting JSON with `raw_text`, `summary`, and `tags`.
4. **Parse response** — for llama backend, extract JSON fields. If JSON parsing fails, fall back to treating entire response as `raw_text`, first 100 chars as `summary`, empty `tags`. For Tesseract/EasyOCR, no parsing needed.
5. **Generate embedding** — embed `raw_text` using sentence-transformers (all-MiniLM-L6-v2)
6. **Store** — save to ChromaDB with:
   - `document`: raw_text
   - `embedding`: vector
   - `metadata`: `{summary, tags, source_path, ingested_at, image_hash}`

### Search Flow

1. **Embed query** — same sentence-transformers model
2. **ChromaDB query** — nearest-neighbor search with optional `where` filters
3. **Format output** — human-readable or JSON

### Search Filters

| Flag | Example | Description |
|------|---------|-------------|
| `--date` | `2026-03` or `2026-03-15` | Filter by ingestion date |
| `--tag` | `"budget"` | Filter by auto-generated tag |
| `--limit` | `10` | Max results (default: 5) |
| `--threshold` | `0.7` | Minimum similarity score |

## Watch Mode

```
notes watch <directory>
```

- Uses `watchdog` library to monitor a directory for new image files
- Debounces file events (2 second delay after last write to handle slow copies/scans)
- Runs the standard ingest pipeline on each new file
- Skips already-ingested files (image hash check)
- Logs each ingestion to stdout (suppress with `--quiet`)
- Runs in foreground — no built-in daemonization
- Watch directory is a positional argument; can also be set as a default in config file so bare `notes watch` works

## Project Structure

```
notes/
├── pyproject.toml
├── src/
│   └── notes/
│       ├── __init__.py
│       ├── cli.py           # Click-based CLI entry point, subcommands
│       ├── config.py        # Config file loading (TOML), defaults
│       ├── ingest.py        # Image validation, LLM call, embedding, storage
│       ├── search.py        # Query embedding, ChromaDB search, filtering
│       ├── store.py         # ChromaDB connection and operations (CRUD)
│       ├── reader.py        # Reader interface + backend implementations
│       └── watch.py         # Watchdog-based directory watcher
└── tests/
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `click` | CLI framework with subcommand support |
| `chromadb` | Vector database |
| `sentence-transformers` | Embedding model |
| `httpx` | HTTP client for llama-server backend |
| `pytesseract` | Tesseract OCR wrapper (optional, for tesseract backend) |
| `easyocr` | EasyOCR engine (optional, for easyocr backend) |
| `watchdog` | Filesystem monitoring |
| `tomli` / `tomllib` | Config file parsing |

Installation: `pip install .` or `pipx install .` provides the `notes` command.

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Reader backend unavailable | Clear error naming the backend and what's missing (e.g., Tesseract not installed, llama-server not reachable). Search/list/show/delete still work (no reader needed). |
| Malformed LLM response | Fall back: entire response as `raw_text`, first 100 chars as `summary`, empty `tags`. Log warning. (llama backend only) |
| Duplicate image | Skip with message: `"Already ingested: <path> (id: a1b2c3)"` |
| Unsupported file type | Reject with error listing supported formats |
| ChromaDB missing | Create on first use |
| ChromaDB corrupt | Error message pointing at DB path for manual inspection |

## AWS Deployment

Designed for a personal/demo setup that can be shared with friends via SSH access.

### Infrastructure

- **VPC**: 1 VPC with a single public subnet + internet gateway
- **EC2**: `t2.micro` (free tier — 1 vCPU, 1 GB RAM) to start, upgradeable later
- **EBS**: 20 GB gp3 (model weights if upgraded, ChromaDB storage, images)
- **Security group**: inbound SSH (port 22) restricted to specific IPs, all outbound allowed
- **OS**: Amazon Linux 2023 or Ubuntu 24.04

### Backend by Instance Size

| Instance | RAM | Recommended backend | Notes |
|----------|-----|---------------------|-------|
| `t2.micro` (free tier) | 1 GB | `tesseract` | Only viable option at this size |
| `t3.medium` | 4 GB | `easyocr` | Better handwriting recognition |
| `c5.xlarge`+ | 8 GB+ | `llama` | Full multimodal with summaries and tags |

Upgrade path: change instance type, install the new backend's dependencies, update `backend` in config. No data migration needed — ChromaDB and existing notes are unchanged.

### What Gets Installed

- System packages: `tesseract-ocr` (for tesseract backend)
- Python: `pipx install .` for the `notes` CLI
- llama-server + model weights (only if upgraded past free tier)

### Access

- Create Unix user accounts for friends, they SSH in with keys
- Everyone shares the same ChromaDB database
- No web frontend, no API — CLI only
