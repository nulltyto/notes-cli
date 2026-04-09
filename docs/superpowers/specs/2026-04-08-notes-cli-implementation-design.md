# Notes CLI Implementation Design

Implementation spec for the `notes` CLI tool. Follows the existing design doc at `docs/2026-04-08-handwritten-notes-cli-design.md` faithfully, pinning down implementation details for all modules.

## Scope

Two deliverables:

1. **Docs update** — Add a "Set Up a Virtual Environment" section to `docs/handwritten-notes-cli-guide.md` between the current Step 2 (system dependencies) and Step 3 (install the CLI). Covers creating a venv, activating it, and installing the CLI inside it as an alternative to pipx.
2. **CLI implementation** — Full source code for the `notes` CLI: all modules, all three reader backends, all subcommands, packaging, and tests.

## Project Structure

```
notes-cli/
├── pyproject.toml
├── src/
│   └── notes/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── ingest.py
│       ├── search.py
│       ├── store.py
│       ├── reader.py
│       └── watch.py
├── tests/
│   ├── conftest.py
│   ├── test_cli.py
│   ├── test_config.py
│   ├── test_ingest.py
│   ├── test_search.py
│   ├── test_store.py
│   ├── test_reader.py
│   └── test_watch.py
└── docs/
```

## Packaging (pyproject.toml)

- Build system: `hatchling`
- Entry point: `[project.scripts] notes = "notes.cli:cli"`
- Python requires: `>=3.10`
- Core dependencies: `click`, `chromadb`, `sentence-transformers`, `httpx`, `watchdog`
- Optional dependency groups:
  - `tesseract`: `pytesseract`
  - `easyocr`: `easyocr`
  - `all`: both optional groups
  - `dev`: `pytest`, `pytest-mock`
- `tomli` included for Python <3.11 via conditional: `tomli; python_version < "3.11"`

## Module Designs

### reader.py — Reader Backends

```python
class ReaderResult:
    raw_text: str
    summary: str | None = None
    tags: list[str] | None = None

class Reader(ABC):
    @abstractmethod
    def read(self, image_path: Path) -> ReaderResult: ...

class TesseractReader(Reader): ...
class EasyOCRReader(Reader): ...
class LlamaReader(Reader): ...

def get_reader(backend: str, llama_url: str | None = None) -> Reader
```

**TesseractReader**: Calls `pytesseract.image_to_string(str(image_path))`. Returns `ReaderResult(raw_text=text)`. Raises `RuntimeError` with install instructions if `pytesseract` is not importable.

**EasyOCRReader**: Lazily initializes `easyocr.Reader(['en'], gpu=False)` on first `read()` call (stored as instance attribute). Joins results with newlines. Raises `RuntimeError` if `easyocr` is not importable.

**LlamaReader**: Takes `llama_url` in constructor. POSTs to `{llama_url}/completion` with:
- The image as base64 in the request
- A prompt requesting JSON: `{"raw_text": "...", "summary": "...", "tags": [...]}`
- Parses JSON from response. On parse failure: entire response as `raw_text`, first 100 chars as `summary`, empty `tags` list. Logs warning.
- Uses `httpx` with a 120-second timeout.

**get_reader()**: Factory function. Validates `backend` is one of `tesseract`, `easyocr`, `llama`. Returns the appropriate reader instance. Raises `click.ClickException` with clear message if backend dependencies are missing.

### config.py — Configuration

```python
@dataclass
class NotesConfig:
    backend: str = "tesseract"
    db_path: str = "~/.local/share/notes/chroma"
    llama_url: str = "http://localhost:8080"
    watch_dir: str | None = None

def load_config(config_path: Path | None = None) -> NotesConfig
```

- Uses `tomllib` (Python 3.11+) or `tomli` (Python 3.10)
- Default path: `~/.config/notes/config.toml`
- If file doesn't exist, returns defaults silently
- Expands `~` in `db_path` and `watch_dir`

### store.py — ChromaDB Operations

```python
class NoteStore:
    def __init__(self, db_path: str): ...
    def add(self, doc: str, embedding: list[float], metadata: dict) -> str: ...
    def get(self, note_id: str) -> dict | None: ...
    def delete(self, note_id: str) -> bool: ...
    def list_all(self, where: dict | None = None) -> list[dict]: ...
    def query(self, embedding: list[float], n_results: int, where: dict | None = None) -> list[dict]: ...
    def find_by_hash(self, image_hash: str) -> str | None: ...
```

- Creates ChromaDB `PersistentClient` at `db_path` (creates directory if needed)
- Collection name: `"notes"`
- `add()` generates a short ID (first 6 chars of a UUID4), stores document + embedding + metadata, returns the ID
- `find_by_hash()` queries metadata for matching `image_hash`, returns note ID if found
- `query()` returns results with `id`, `document`, `metadata`, and `distance`

### ingest.py — Ingestion Pipeline

```python
SUPPORTED_EXTENSIONS = {".jpg", ".jpeg", ".png", ".webp", ".bmp", ".tiff"}

@dataclass
class IngestResult:
    path: str
    note_id: str | None = None
    skipped: bool = False
    error: str | None = None

def ingest_image(image_path: Path, reader: Reader, store: NoteStore, embedder) -> IngestResult
def ingest_directory(directory: Path, reader: Reader, store: NoteStore, embedder) -> list[IngestResult]
```

- `ingest_image()` flow: validate extension -> SHA-256 hash -> dedup check via `store.find_by_hash()` -> `reader.read()` -> embed `raw_text` -> `store.add()` with metadata
- `ingest_directory()` globs for supported extensions, calls `ingest_image()` on each
- Embedding: uses `sentence_transformers.SentenceTransformer("all-MiniLM-L6-v2")` passed in as `embedder` parameter
- Metadata stored: `summary`, `tags` (JSON string), `source_path` (str), `ingested_at` (ISO 8601 UTC), `image_hash`

### search.py — Search & Query

```python
@dataclass
class SearchResult:
    note_id: str
    date: str
    summary: str | None
    tags: list[str] | None
    snippet: str
    score: float

def search_notes(query: str, store: NoteStore, embedder, limit: int = 5,
                 threshold: float = 0.7, date_filter: str | None = None,
                 tag_filter: str | None = None) -> list[SearchResult]
```

- Embeds query with same model
- Builds ChromaDB `where` filter from `date_filter` (prefix match on `ingested_at`) and `tag_filter` (contains check on `tags` JSON string)
- Filters results by `threshold` (ChromaDB returns distances; convert to similarity)
- Returns sorted by score descending

### watch.py — Directory Watcher

```python
def watch_directory(directory: Path, reader: Reader, store: NoteStore,
                    embedder, verbose: bool = False) -> None
```

- Uses `watchdog.observers.Observer` and a custom `FileSystemEventHandler`
- On file created/modified: check extension is supported, wait 2 seconds (debounce), then run `ingest_image()`
- Debounce: track last event time per file, only ingest after 2s of no events
- Runs `observer.start()` in a loop with `KeyboardInterrupt` handling for clean shutdown
- Logs each ingestion to stdout

### cli.py — Click CLI

```python
@click.group()
@click.option("--backend", ...)
@click.option("--db-path", ...)
@click.option("--llama-url", ...)
@click.option("--json", "output_json", is_flag=True, ...)
@click.option("--verbose", "-v", is_flag=True, ...)
@click.option("--config", "config_path", ...)
@click.pass_context
def cli(ctx, ...): ...

@cli.command()
@click.argument("path")
@click.pass_context
def ingest(ctx, path): ...

@cli.command()
@click.argument("query")
@click.option("--date", ...)
@click.option("--tag", ...)
@click.option("--limit", default=5, ...)
@click.option("--threshold", default=0.7, ...)
@click.pass_context
def search(ctx, query, ...): ...

@cli.command("list")
@click.option("--date", ...)
@click.pass_context
def list_notes(ctx, ...): ...

@cli.command()
@click.argument("note_id")
@click.pass_context
def show(ctx, note_id): ...

@cli.command()
@click.argument("note_id")
@click.pass_context
def delete(ctx, note_id): ...

@cli.command()
@click.argument("directory", required=False)
@click.pass_context
def watch(ctx, directory): ...
```

- The `cli` group loads config, merges CLI flags (flags override config), and stores `reader`, `store`, and `embedder` in `ctx.obj` (lazy-initialized)
- Embedder is loaded lazily — only when a command actually needs it (ingest, search). List, show, delete skip it.
- Reader is loaded lazily — only for ingest and watch commands.
- `--json` flag is passed via context; commands format output accordingly
- `--verbose` enables `logging.DEBUG`

## Testing Strategy

**Unit tests (mocked):**
- `test_config.py` — config loading, defaults, missing file, overrides
- `test_reader.py` — mock `pytesseract`, `easyocr`, `httpx` to test each reader's logic
- `test_store.py` — use a temporary directory for ChromaDB, test all CRUD operations
- `test_ingest.py` — mock reader and embedder, test pipeline logic (validation, dedup, metadata)
- `test_search.py` — mock store and embedder, test filter building and result formatting
- `test_watch.py` — mock observer, test event handling and debounce logic
- `test_cli.py` — use Click's `CliRunner` to test subcommands end-to-end with mocked dependencies

**Integration tests (gated):**
- Marked with `@pytest.mark.integration`
- Skipped when backends aren't installed (`pytest.importorskip` for pytesseract/easyocr)
- Test actual OCR on a small test image
- Run with `pytest -m integration`

## Docs Update: Virtual Environment Section

Add a new section to `docs/handwritten-notes-cli-guide.md` as "Step 3: Set Up a Virtual Environment" (renumbering subsequent steps). Covers:

1. Creating a venv: `python3 -m venv ~/notes-venv`
2. Activating it: `source ~/notes-venv/bin/activate`
3. Installing the CLI inside it: `pip install .` (or with optional backends: `pip install ".[tesseract]"`)
4. Note about activating the venv each session or adding to `.bashrc`
5. Alternative: mention pipx as the simpler option for users who just want the command available globally

## Error Handling

Follows the design doc's error table exactly:
- Missing backend dependencies: `click.ClickException` with install instructions
- Malformed LLM response: fallback parsing, log warning
- Duplicate image: skip with message
- Unsupported file type: reject with supported formats listed
- ChromaDB missing: auto-create
- ChromaDB errors: message pointing at DB path
