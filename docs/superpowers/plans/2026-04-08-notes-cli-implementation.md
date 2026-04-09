# Notes CLI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the full `notes` CLI tool with all three reader backends, ChromaDB storage, semantic search, watch mode, and update the guide with virtual environment setup instructions.

**Architecture:** Monolithic Click CLI with subcommands. Pluggable reader backends (Tesseract, EasyOCR, llama-server) behind an ABC. Sentence-transformers for embeddings. ChromaDB for vector storage and search. Watchdog for directory monitoring.

**Tech Stack:** Python 3.10+, Click, ChromaDB, sentence-transformers, httpx, pytesseract, easyocr, watchdog, hatchling

---

## File Map

| File | Responsibility |
|------|---------------|
| `pyproject.toml` | Build config, dependencies, entry point |
| `src/notes/__init__.py` | Package marker with version |
| `src/notes/config.py` | TOML config loading with defaults |
| `src/notes/reader.py` | Reader ABC + 3 backend implementations |
| `src/notes/store.py` | ChromaDB connection and CRUD |
| `src/notes/ingest.py` | Image validation, dedup, pipeline orchestration |
| `src/notes/search.py` | Query embedding, filtering, result formatting |
| `src/notes/watch.py` | Watchdog-based directory watcher |
| `src/notes/cli.py` | Click CLI entry point with all subcommands |
| `tests/conftest.py` | Shared fixtures (tmp dirs, mock embedder) |
| `tests/test_config.py` | Config loading tests |
| `tests/test_reader.py` | Reader backend tests |
| `tests/test_store.py` | ChromaDB CRUD tests |
| `tests/test_ingest.py` | Ingest pipeline tests |
| `tests/test_search.py` | Search and filter tests |
| `tests/test_watch.py` | Watch mode tests |
| `tests/test_cli.py` | CLI integration tests via CliRunner |
| `docs/handwritten-notes-cli-guide.md` | Add venv setup section |

---

### Task 1: Project Packaging (pyproject.toml)

**Files:**
- Create: `pyproject.toml`
- Create: `src/notes/__init__.py`

- [ ] **Step 1: Create pyproject.toml**

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "notes-cli"
version = "0.1.0"
description = "CLI tool for semantic search of handwritten notes"
requires-python = ">=3.10"
dependencies = [
    "click>=8.0",
    "chromadb>=0.4",
    "sentence-transformers>=2.0",
    "httpx>=0.24",
    "watchdog>=3.0",
    "tomli>=2.0; python_version < '3.11'",
]

[project.optional-dependencies]
tesseract = ["pytesseract>=0.3"]
easyocr = ["easyocr>=1.7"]
all = ["pytesseract>=0.3", "easyocr>=1.7"]
dev = ["pytest>=7.0", "pytest-mock>=3.0"]

[project.scripts]
notes = "notes.cli:cli"

[tool.hatch.build.targets.wheel]
packages = ["src/notes"]

[tool.pytest.ini_options]
markers = [
    "integration: tests requiring actual OCR backends installed",
]
```

- [ ] **Step 2: Create src/notes/__init__.py**

```python
"""Notes CLI — semantic search for handwritten notes."""

__version__ = "0.1.0"
```

- [ ] **Step 3: Verify the package structure is valid**

Run: `python -m pip install -e ".[dev]" --dry-run 2>&1 | head -20`
Expected: no errors about missing build config

- [ ] **Step 4: Commit**

```bash
git add pyproject.toml src/notes/__init__.py
git commit -m "feat: add project packaging with pyproject.toml"
```

---

### Task 2: Configuration Module

**Files:**
- Create: `src/notes/config.py`
- Create: `tests/test_config.py`

- [ ] **Step 1: Write failing tests for config loading**

Create `tests/test_config.py`:

```python
import os
from pathlib import Path

from notes.config import NotesConfig, load_config


def test_load_config_defaults_when_no_file(tmp_path):
    config = load_config(tmp_path / "nonexistent.toml")
    assert config.backend == "tesseract"
    assert config.db_path == os.path.expanduser("~/.local/share/notes/chroma")
    assert config.llama_url == "http://localhost:8080"
    assert config.watch_dir is None


def test_load_config_from_file(tmp_path):
    config_file = tmp_path / "config.toml"
    config_file.write_text(
        'backend = "easyocr"\n'
        'db_path = "~/my-notes/chroma"\n'
        'llama_url = "http://localhost:9090"\n'
        'watch_dir = "~/scans"\n'
    )
    config = load_config(config_file)
    assert config.backend == "easyocr"
    assert config.db_path == os.path.expanduser("~/my-notes/chroma")
    assert config.llama_url == "http://localhost:9090"
    assert config.watch_dir == os.path.expanduser("~/scans")


def test_load_config_partial_file(tmp_path):
    config_file = tmp_path / "config.toml"
    config_file.write_text('backend = "llama"\n')
    config = load_config(config_file)
    assert config.backend == "llama"
    assert config.db_path == os.path.expanduser("~/.local/share/notes/chroma")


def test_load_config_expands_tilde(tmp_path):
    config_file = tmp_path / "config.toml"
    config_file.write_text('db_path = "~/custom/path"\n')
    config = load_config(config_file)
    assert "~" not in config.db_path
    assert config.db_path.endswith("custom/path")
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_config.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'notes.config'`

- [ ] **Step 3: Implement config.py**

Create `src/notes/config.py`:

```python
import os
import sys
from dataclasses import dataclass
from pathlib import Path

if sys.version_info >= (3, 11):
    import tomllib
else:
    import tomli as tomllib


@dataclass
class NotesConfig:
    backend: str = "tesseract"
    db_path: str = "~/.local/share/notes/chroma"
    llama_url: str = "http://localhost:8080"
    watch_dir: str | None = None


DEFAULT_CONFIG_PATH = Path("~/.config/notes/config.toml").expanduser()


def load_config(config_path: Path | None = None) -> NotesConfig:
    path = config_path or DEFAULT_CONFIG_PATH
    config = NotesConfig()

    if path.exists():
        with open(path, "rb") as f:
            data = tomllib.load(f)
        if "backend" in data:
            config.backend = data["backend"]
        if "db_path" in data:
            config.db_path = data["db_path"]
        if "llama_url" in data:
            config.llama_url = data["llama_url"]
        if "watch_dir" in data:
            config.watch_dir = data["watch_dir"]

    config.db_path = os.path.expanduser(config.db_path)
    if config.watch_dir:
        config.watch_dir = os.path.expanduser(config.watch_dir)

    return config
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_config.py -v`
Expected: all 4 tests PASS

- [ ] **Step 5: Commit**

```bash
git add src/notes/config.py tests/test_config.py
git commit -m "feat: add config module with TOML loading and defaults"
```

---

### Task 3: Reader Backends

**Files:**
- Create: `src/notes/reader.py`
- Create: `tests/test_reader.py`

- [ ] **Step 1: Write failing tests for readers**

Create `tests/test_reader.py`:

```python
import json
from pathlib import Path
from unittest.mock import MagicMock, patch

import pytest

from notes.reader import (
    EasyOCRReader,
    LlamaReader,
    ReaderResult,
    TesseractReader,
    get_reader,
)


class TestTesseractReader:
    @patch("notes.reader.pytesseract")
    def test_read_returns_raw_text(self, mock_pytesseract, tmp_path):
        mock_pytesseract.image_to_string.return_value = "Hello world"
        reader = TesseractReader()
        image = tmp_path / "test.jpg"
        image.write_bytes(b"fake image data")

        result = reader.read(image)

        assert isinstance(result, ReaderResult)
        assert result.raw_text == "Hello world"
        assert result.summary is None
        assert result.tags is None
        mock_pytesseract.image_to_string.assert_called_once_with(str(image))

    def test_read_raises_when_pytesseract_not_installed(self):
        with patch.dict("sys.modules", {"pytesseract": None}):
            with pytest.raises(RuntimeError, match="pytesseract"):
                TesseractReader()


class TestEasyOCRReader:
    @patch("notes.reader.easyocr_module")
    def test_read_returns_joined_text(self, mock_easyocr, tmp_path):
        mock_reader_instance = MagicMock()
        mock_reader_instance.readtext.return_value = [
            (None, "Line one", None),
            (None, "Line two", None),
        ]
        mock_easyocr.Reader.return_value = mock_reader_instance
        reader = EasyOCRReader()
        image = tmp_path / "test.png"
        image.write_bytes(b"fake image data")

        result = reader.read(image)

        assert result.raw_text == "Line one\nLine two"
        assert result.summary is None
        assert result.tags is None

    def test_read_raises_when_easyocr_not_installed(self):
        with patch.dict("sys.modules", {"easyocr": None}):
            with pytest.raises(RuntimeError, match="easyocr"):
                EasyOCRReader()


class TestLlamaReader:
    @patch("notes.reader.httpx")
    def test_read_parses_json_response(self, mock_httpx, tmp_path):
        response_data = {
            "content": json.dumps({
                "raw_text": "Meeting notes",
                "summary": "Notes from meeting",
                "tags": ["meetings", "work"],
            })
        }
        mock_response = MagicMock()
        mock_response.json.return_value = response_data
        mock_response.raise_for_status = MagicMock()
        mock_httpx.post.return_value = mock_response

        reader = LlamaReader("http://localhost:8080")
        image = tmp_path / "test.jpg"
        image.write_bytes(b"fake image data")

        result = reader.read(image)

        assert result.raw_text == "Meeting notes"
        assert result.summary == "Notes from meeting"
        assert result.tags == ["meetings", "work"]

    @patch("notes.reader.httpx")
    def test_read_falls_back_on_bad_json(self, mock_httpx, tmp_path):
        mock_response = MagicMock()
        mock_response.json.return_value = {"content": "just plain text response"}
        mock_response.raise_for_status = MagicMock()
        mock_httpx.post.return_value = mock_response

        reader = LlamaReader("http://localhost:8080")
        image = tmp_path / "test.jpg"
        image.write_bytes(b"fake image data")

        result = reader.read(image)

        assert result.raw_text == "just plain text response"
        assert result.summary == "just plain text response"[:100]
        assert result.tags == []


class TestGetReader:
    @patch("notes.reader.pytesseract")
    def test_get_tesseract_reader(self, mock_pytesseract):
        reader = get_reader("tesseract")
        assert isinstance(reader, TesseractReader)

    @patch("notes.reader.easyocr_module")
    def test_get_easyocr_reader(self, mock_easyocr):
        reader = get_reader("easyocr")
        assert isinstance(reader, EasyOCRReader)

    def test_get_llama_reader(self):
        reader = get_reader("llama", llama_url="http://localhost:8080")
        assert isinstance(reader, LlamaReader)

    def test_get_reader_invalid_backend(self):
        with pytest.raises(ValueError, match="Unknown backend"):
            get_reader("invalid")
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_reader.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'notes.reader'`

- [ ] **Step 3: Implement reader.py**

Create `src/notes/reader.py`:

```python
import base64
import json
import logging
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from pathlib import Path

logger = logging.getLogger(__name__)

# Lazy imports for optional dependencies
pytesseract = None
easyocr_module = None
httpx = None


@dataclass
class ReaderResult:
    raw_text: str
    summary: str | None = None
    tags: list[str] | None = None


class Reader(ABC):
    @abstractmethod
    def read(self, image_path: Path) -> ReaderResult: ...


class TesseractReader(Reader):
    def __init__(self):
        global pytesseract
        try:
            import pytesseract as _pytesseract
            pytesseract = _pytesseract
        except ImportError:
            raise RuntimeError(
                "pytesseract is not installed. "
                "Install it with: pip install 'notes-cli[tesseract]' "
                "and ensure Tesseract OCR is installed on your system "
                "(e.g., sudo apt install tesseract-ocr)"
            )

    def read(self, image_path: Path) -> ReaderResult:
        text = pytesseract.image_to_string(str(image_path))
        return ReaderResult(raw_text=text.strip())


class EasyOCRReader(Reader):
    def __init__(self):
        global easyocr_module
        try:
            import easyocr as _easyocr
            easyocr_module = _easyocr
        except ImportError:
            raise RuntimeError(
                "easyocr is not installed. "
                "Install it with: pip install 'notes-cli[easyocr]'"
            )
        self._reader = None

    def read(self, image_path: Path) -> ReaderResult:
        if self._reader is None:
            self._reader = easyocr_module.Reader(["en"], gpu=False)
        results = self._reader.readtext(str(image_path))
        text = "\n".join(entry[1] for entry in results)
        return ReaderResult(raw_text=text.strip())


class LlamaReader(Reader):
    def __init__(self, llama_url: str):
        global httpx
        import httpx as _httpx
        httpx = _httpx
        self.llama_url = llama_url.rstrip("/")

    def read(self, image_path: Path) -> ReaderResult:
        image_data = base64.b64encode(image_path.read_bytes()).decode("utf-8")
        suffix = image_path.suffix.lstrip(".").lower()
        mime_type = {
            "jpg": "image/jpeg",
            "jpeg": "image/jpeg",
            "png": "image/png",
            "webp": "image/webp",
            "bmp": "image/bmp",
            "tiff": "image/tiff",
        }.get(suffix, "image/jpeg")

        prompt = (
            "Read the handwritten text in this image. "
            "Respond with JSON: "
            '{"raw_text": "...", "summary": "...", "tags": ["..."]}'
        )

        response = httpx.post(
            f"{self.llama_url}/completion",
            json={
                "prompt": prompt,
                "image_data": [{"data": image_data, "id": 0}],
                "mime_type": mime_type,
            },
            timeout=120.0,
        )
        response.raise_for_status()
        content = response.json().get("content", "")

        try:
            parsed = json.loads(content)
            return ReaderResult(
                raw_text=parsed["raw_text"],
                summary=parsed.get("summary"),
                tags=parsed.get("tags"),
            )
        except (json.JSONDecodeError, KeyError):
            logger.warning("Failed to parse LLM response as JSON, using fallback")
            return ReaderResult(
                raw_text=content,
                summary=content[:100],
                tags=[],
            )


def get_reader(backend: str, llama_url: str | None = None) -> Reader:
    if backend == "tesseract":
        return TesseractReader()
    elif backend == "easyocr":
        return EasyOCRReader()
    elif backend == "llama":
        return LlamaReader(llama_url or "http://localhost:8080")
    else:
        raise ValueError(
            f"Unknown backend: '{backend}'. "
            "Choose from: tesseract, easyocr, llama"
        )
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_reader.py -v`
Expected: all 9 tests PASS

- [ ] **Step 5: Commit**

```bash
git add src/notes/reader.py tests/test_reader.py
git commit -m "feat: add reader module with tesseract, easyocr, and llama backends"
```

---

### Task 4: ChromaDB Store

**Files:**
- Create: `src/notes/store.py`
- Create: `tests/test_store.py`
- Create: `tests/conftest.py`

- [ ] **Step 1: Write shared test fixtures**

Create `tests/conftest.py`:

```python
import pytest


@pytest.fixture
def mock_embedding():
    """A fake 384-dimensional embedding vector (all-MiniLM-L6-v2 output size)."""
    return [0.1] * 384


@pytest.fixture
def sample_metadata():
    return {
        "summary": "Test note summary",
        "tags": '["test", "sample"]',
        "source_path": "/tmp/test.jpg",
        "ingested_at": "2026-04-08T12:00:00Z",
        "image_hash": "abc123def456",
    }
```

- [ ] **Step 2: Write failing tests for store**

Create `tests/test_store.py`:

```python
import pytest

from notes.store import NoteStore


@pytest.fixture
def store(tmp_path):
    return NoteStore(str(tmp_path / "test_chroma"))


class TestNoteStoreAdd:
    def test_add_returns_short_id(self, store, mock_embedding, sample_metadata):
        note_id = store.add("Hello world", mock_embedding, sample_metadata)
        assert isinstance(note_id, str)
        assert len(note_id) == 6

    def test_add_stores_document(self, store, mock_embedding, sample_metadata):
        note_id = store.add("Hello world", mock_embedding, sample_metadata)
        result = store.get(note_id)
        assert result is not None
        assert result["document"] == "Hello world"


class TestNoteStoreGet:
    def test_get_returns_none_for_missing_id(self, store):
        assert store.get("nonexistent") is None

    def test_get_returns_metadata(self, store, mock_embedding, sample_metadata):
        note_id = store.add("Test doc", mock_embedding, sample_metadata)
        result = store.get(note_id)
        assert result["metadata"]["summary"] == "Test note summary"
        assert result["metadata"]["image_hash"] == "abc123def456"


class TestNoteStoreDelete:
    def test_delete_removes_note(self, store, mock_embedding, sample_metadata):
        note_id = store.add("To delete", mock_embedding, sample_metadata)
        assert store.delete(note_id) is True
        assert store.get(note_id) is None

    def test_delete_returns_false_for_missing_id(self, store):
        assert store.delete("nonexistent") is False


class TestNoteStoreListAll:
    def test_list_all_empty(self, store):
        assert store.list_all() == []

    def test_list_all_returns_all_notes(self, store, mock_embedding, sample_metadata):
        store.add("Note 1", mock_embedding, sample_metadata)
        meta2 = {**sample_metadata, "image_hash": "different_hash"}
        store.add("Note 2", mock_embedding, meta2)
        results = store.list_all()
        assert len(results) == 2


class TestNoteStoreQuery:
    def test_query_returns_results(self, store, mock_embedding, sample_metadata):
        store.add("Meeting about budget", mock_embedding, sample_metadata)
        results = store.query(mock_embedding, n_results=5)
        assert len(results) == 1
        assert results[0]["document"] == "Meeting about budget"
        assert "distance" in results[0]


class TestNoteStoreFindByHash:
    def test_find_by_hash_returns_id(self, store, mock_embedding, sample_metadata):
        note_id = store.add("Test", mock_embedding, sample_metadata)
        found = store.find_by_hash("abc123def456")
        assert found == note_id

    def test_find_by_hash_returns_none(self, store):
        assert store.find_by_hash("nonexistent") is None
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `pytest tests/test_store.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'notes.store'`

- [ ] **Step 4: Implement store.py**

Create `src/notes/store.py`:

```python
import uuid

import chromadb


class NoteStore:
    def __init__(self, db_path: str):
        self._client = chromadb.PersistentClient(path=db_path)
        self._collection = self._client.get_or_create_collection(name="notes")

    def add(self, doc: str, embedding: list[float], metadata: dict) -> str:
        note_id = uuid.uuid4().hex[:6]
        self._collection.add(
            ids=[note_id],
            documents=[doc],
            embeddings=[embedding],
            metadatas=[metadata],
        )
        return note_id

    def get(self, note_id: str) -> dict | None:
        result = self._collection.get(ids=[note_id], include=["documents", "metadatas"])
        if not result["ids"]:
            return None
        return {
            "id": result["ids"][0],
            "document": result["documents"][0],
            "metadata": result["metadatas"][0],
        }

    def delete(self, note_id: str) -> bool:
        existing = self.get(note_id)
        if existing is None:
            return False
        self._collection.delete(ids=[note_id])
        return True

    def list_all(self, where: dict | None = None) -> list[dict]:
        kwargs = {"include": ["documents", "metadatas"]}
        if where:
            kwargs["where"] = where
        result = self._collection.get(**kwargs)
        if not result["ids"]:
            return []
        return [
            {
                "id": result["ids"][i],
                "document": result["documents"][i],
                "metadata": result["metadatas"][i],
            }
            for i in range(len(result["ids"]))
        ]

    def query(
        self, embedding: list[float], n_results: int, where: dict | None = None
    ) -> list[dict]:
        kwargs = {
            "query_embeddings": [embedding],
            "n_results": n_results,
            "include": ["documents", "metadatas", "distances"],
        }
        if where:
            kwargs["where"] = where
        result = self._collection.query(**kwargs)
        if not result["ids"] or not result["ids"][0]:
            return []
        return [
            {
                "id": result["ids"][0][i],
                "document": result["documents"][0][i],
                "metadata": result["metadatas"][0][i],
                "distance": result["distances"][0][i],
            }
            for i in range(len(result["ids"][0]))
        ]

    def find_by_hash(self, image_hash: str) -> str | None:
        result = self._collection.get(
            where={"image_hash": image_hash},
            include=[],
        )
        if not result["ids"]:
            return None
        return result["ids"][0]
```

- [ ] **Step 5: Run tests to verify they pass**

Run: `pytest tests/test_store.py -v`
Expected: all 9 tests PASS

- [ ] **Step 6: Commit**

```bash
git add src/notes/store.py tests/test_store.py tests/conftest.py
git commit -m "feat: add ChromaDB store with CRUD and hash-based dedup"
```

---

### Task 5: Ingest Pipeline

**Files:**
- Create: `src/notes/ingest.py`
- Create: `tests/test_ingest.py`

- [ ] **Step 1: Write failing tests for ingest**

Create `tests/test_ingest.py`:

```python
from pathlib import Path
from unittest.mock import MagicMock

import pytest

from notes.ingest import SUPPORTED_EXTENSIONS, IngestResult, ingest_directory, ingest_image
from notes.reader import ReaderResult


@pytest.fixture
def mock_reader():
    reader = MagicMock()
    reader.read.return_value = ReaderResult(raw_text="Hello from the note")
    return reader


@pytest.fixture
def mock_store():
    store = MagicMock()
    store.find_by_hash.return_value = None
    store.add.return_value = "abc123"
    return store


@pytest.fixture
def mock_embedder():
    embedder = MagicMock()
    embedder.encode.return_value = [0.1] * 384
    return embedder


@pytest.fixture
def sample_image(tmp_path):
    img = tmp_path / "note.jpg"
    img.write_bytes(b"fake image content")
    return img


class TestIngestImage:
    def test_successful_ingest(self, sample_image, mock_reader, mock_store, mock_embedder):
        result = ingest_image(sample_image, mock_reader, mock_store, mock_embedder)
        assert result.note_id == "abc123"
        assert result.skipped is False
        assert result.error is None
        mock_reader.read.assert_called_once_with(sample_image)
        mock_store.add.assert_called_once()

    def test_skips_duplicate(self, sample_image, mock_reader, mock_store, mock_embedder):
        mock_store.find_by_hash.return_value = "existing_id"
        result = ingest_image(sample_image, mock_reader, mock_store, mock_embedder)
        assert result.skipped is True
        assert result.note_id == "existing_id"
        mock_reader.read.assert_not_called()

    def test_rejects_unsupported_extension(self, tmp_path, mock_reader, mock_store, mock_embedder):
        bad_file = tmp_path / "notes.pdf"
        bad_file.write_bytes(b"fake pdf")
        result = ingest_image(bad_file, mock_reader, mock_store, mock_embedder)
        assert result.error is not None
        assert "Unsupported" in result.error

    def test_stores_correct_metadata(self, sample_image, mock_reader, mock_store, mock_embedder):
        mock_reader.read.return_value = ReaderResult(
            raw_text="Hello", summary="Sum", tags=["a", "b"]
        )
        ingest_image(sample_image, mock_reader, mock_store, mock_embedder)
        call_args = mock_store.add.call_args
        metadata = call_args[1]["metadata"] if "metadata" in call_args[1] else call_args[0][2]
        assert metadata["summary"] == "Sum"
        assert metadata["tags"] == '["a", "b"]'
        assert metadata["source_path"] == str(sample_image)
        assert "ingested_at" in metadata
        assert "image_hash" in metadata


class TestIngestDirectory:
    def test_ingests_all_supported_files(self, tmp_path, mock_reader, mock_store, mock_embedder):
        (tmp_path / "a.jpg").write_bytes(b"img1")
        (tmp_path / "b.png").write_bytes(b"img2")
        (tmp_path / "c.txt").write_bytes(b"not an image")
        results = ingest_directory(tmp_path, mock_reader, mock_store, mock_embedder)
        assert len(results) == 2

    def test_empty_directory(self, tmp_path, mock_reader, mock_store, mock_embedder):
        results = ingest_directory(tmp_path, mock_reader, mock_store, mock_embedder)
        assert results == []


class TestSupportedExtensions:
    def test_all_expected_extensions(self):
        expected = {".jpg", ".jpeg", ".png", ".webp", ".bmp", ".tiff"}
        assert SUPPORTED_EXTENSIONS == expected
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_ingest.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'notes.ingest'`

- [ ] **Step 3: Implement ingest.py**

Create `src/notes/ingest.py`:

```python
import hashlib
import json
from dataclasses import dataclass
from datetime import datetime, timezone
from pathlib import Path

from notes.reader import Reader
from notes.store import NoteStore

SUPPORTED_EXTENSIONS = {".jpg", ".jpeg", ".png", ".webp", ".bmp", ".tiff"}


@dataclass
class IngestResult:
    path: str
    note_id: str | None = None
    skipped: bool = False
    error: str | None = None


def ingest_image(
    image_path: Path, reader: Reader, store: NoteStore, embedder
) -> IngestResult:
    if image_path.suffix.lower() not in SUPPORTED_EXTENSIONS:
        return IngestResult(
            path=str(image_path),
            error=f"Unsupported file type: '{image_path.suffix}'. "
            f"Supported: {', '.join(sorted(SUPPORTED_EXTENSIONS))}",
        )

    image_hash = hashlib.sha256(image_path.read_bytes()).hexdigest()

    existing_id = store.find_by_hash(image_hash)
    if existing_id:
        return IngestResult(path=str(image_path), note_id=existing_id, skipped=True)

    result = reader.read(image_path)

    embedding = embedder.encode(result.raw_text).tolist()

    metadata = {
        "summary": result.summary or "",
        "tags": json.dumps(result.tags) if result.tags else "[]",
        "source_path": str(image_path),
        "ingested_at": datetime.now(timezone.utc).isoformat(),
        "image_hash": image_hash,
    }

    note_id = store.add(result.raw_text, embedding, metadata)
    return IngestResult(path=str(image_path), note_id=note_id)


def ingest_directory(
    directory: Path, reader: Reader, store: NoteStore, embedder
) -> list[IngestResult]:
    results = []
    for path in sorted(directory.iterdir()):
        if path.is_file() and path.suffix.lower() in SUPPORTED_EXTENSIONS:
            results.append(ingest_image(path, reader, store, embedder))
    return results
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_ingest.py -v`
Expected: all 7 tests PASS

- [ ] **Step 5: Commit**

```bash
git add src/notes/ingest.py tests/test_ingest.py
git commit -m "feat: add ingest pipeline with validation, dedup, and metadata"
```

---

### Task 6: Search Module

**Files:**
- Create: `src/notes/search.py`
- Create: `tests/test_search.py`

- [ ] **Step 1: Write failing tests for search**

Create `tests/test_search.py`:

```python
from unittest.mock import MagicMock

import pytest

from notes.search import SearchResult, search_notes


@pytest.fixture
def mock_store():
    store = MagicMock()
    store.query.return_value = [
        {
            "id": "abc123",
            "document": "Meeting notes about Q2 deadlines and budget review",
            "metadata": {
                "summary": "Q2 meeting notes",
                "tags": '["meetings", "Q2"]',
                "ingested_at": "2026-03-15T12:00:00Z",
                "source_path": "/tmp/note.jpg",
                "image_hash": "hash123",
            },
            "distance": 0.3,
        },
    ]
    return store


@pytest.fixture
def mock_embedder():
    embedder = MagicMock()
    embedder.encode.return_value = [0.1] * 384
    return embedder


class TestSearchNotes:
    def test_basic_search(self, mock_store, mock_embedder):
        results = search_notes("budget meeting", mock_store, mock_embedder)
        assert len(results) == 1
        assert results[0].note_id == "abc123"
        assert results[0].snippet == "Meeting notes about Q2 deadlines and budget review"
        assert results[0].score == pytest.approx(0.7)

    def test_filters_by_threshold(self, mock_store, mock_embedder):
        mock_store.query.return_value = [
            {
                "id": "abc123",
                "document": "Some text",
                "metadata": {
                    "summary": "",
                    "tags": "[]",
                    "ingested_at": "2026-03-15T12:00:00Z",
                    "source_path": "/tmp/a.jpg",
                    "image_hash": "h1",
                },
                "distance": 1.5,
            },
        ]
        results = search_notes("query", mock_store, mock_embedder, threshold=0.7)
        assert len(results) == 0

    def test_passes_limit_to_store(self, mock_store, mock_embedder):
        search_notes("query", mock_store, mock_embedder, limit=10)
        call_args = mock_store.query.call_args
        assert call_args[1]["n_results"] == 10

    def test_date_filter(self, mock_store, mock_embedder):
        search_notes("query", mock_store, mock_embedder, date_filter="2026-03")
        call_args = mock_store.query.call_args
        where = call_args[1].get("where")
        assert where is not None
        assert "ingested_at" in str(where)

    def test_tag_filter(self, mock_store, mock_embedder):
        search_notes("query", mock_store, mock_embedder, tag_filter="meetings")
        call_args = mock_store.query.call_args
        where = call_args[1].get("where")
        assert where is not None
        assert "tags" in str(where)

    def test_returns_sorted_by_score_descending(self, mock_store, mock_embedder):
        mock_store.query.return_value = [
            {
                "id": "a1",
                "document": "Doc 1",
                "metadata": {"summary": "", "tags": "[]", "ingested_at": "2026-03-15T12:00:00Z", "source_path": "/a", "image_hash": "h1"},
                "distance": 0.5,
            },
            {
                "id": "b2",
                "document": "Doc 2",
                "metadata": {"summary": "", "tags": "[]", "ingested_at": "2026-03-14T12:00:00Z", "source_path": "/b", "image_hash": "h2"},
                "distance": 0.2,
            },
        ]
        results = search_notes("query", mock_store, mock_embedder, threshold=0.0)
        assert results[0].note_id == "b2"
        assert results[1].note_id == "a1"

    def test_parses_tags_from_json_string(self, mock_store, mock_embedder):
        results = search_notes("query", mock_store, mock_embedder)
        assert results[0].tags == ["meetings", "Q2"]
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_search.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'notes.search'`

- [ ] **Step 3: Implement search.py**

Create `src/notes/search.py`:

```python
import json
from dataclasses import dataclass

from notes.store import NoteStore


@dataclass
class SearchResult:
    note_id: str
    date: str
    summary: str | None
    tags: list[str] | None
    snippet: str
    score: float


def search_notes(
    query: str,
    store: NoteStore,
    embedder,
    limit: int = 5,
    threshold: float = 0.7,
    date_filter: str | None = None,
    tag_filter: str | None = None,
) -> list[SearchResult]:
    embedding = embedder.encode(query).tolist()

    where = _build_where_filter(date_filter, tag_filter)

    raw_results = store.query(
        embedding=embedding,
        n_results=limit,
        where=where,
    )

    results = []
    for item in raw_results:
        score = 1.0 - item["distance"]
        if score < threshold:
            continue

        metadata = item["metadata"]
        tags = None
        if metadata.get("tags"):
            try:
                tags = json.loads(metadata["tags"])
            except (json.JSONDecodeError, TypeError):
                tags = None

        results.append(
            SearchResult(
                note_id=item["id"],
                date=metadata.get("ingested_at", "")[:10],
                summary=metadata.get("summary") or None,
                tags=tags if tags else None,
                snippet=item["document"],
                score=score,
            )
        )

    results.sort(key=lambda r: r.score, reverse=True)
    return results


def _build_where_filter(
    date_filter: str | None, tag_filter: str | None
) -> dict | None:
    conditions = []

    if date_filter:
        conditions.append({"ingested_at": {"$gte": date_filter}})
        if len(date_filter) == 7:
            month = int(date_filter[5:7])
            year = int(date_filter[:4])
            if month == 12:
                next_prefix = f"{year + 1}-01"
            else:
                next_prefix = f"{year}-{month + 1:02d}"
            conditions.append({"ingested_at": {"$lt": next_prefix}})
        elif len(date_filter) == 10:
            conditions.append({"ingested_at": {"$lt": date_filter + "T99"}})

    if tag_filter:
        conditions.append({"tags": {"$contains": tag_filter}})

    if not conditions:
        return None
    if len(conditions) == 1:
        return conditions[0]
    return {"$and": conditions}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_search.py -v`
Expected: all 7 tests PASS

- [ ] **Step 5: Commit**

```bash
git add src/notes/search.py tests/test_search.py
git commit -m "feat: add search module with filtering and score thresholds"
```

---

### Task 7: Watch Mode

**Files:**
- Create: `src/notes/watch.py`
- Create: `tests/test_watch.py`

- [ ] **Step 1: Write failing tests for watch mode**

Create `tests/test_watch.py`:

```python
import time
from pathlib import Path
from unittest.mock import MagicMock, patch

import pytest

from notes.watch import NoteEventHandler, watch_directory
from notes.ingest import SUPPORTED_EXTENSIONS


@pytest.fixture
def mock_reader():
    return MagicMock()


@pytest.fixture
def mock_store():
    store = MagicMock()
    store.find_by_hash.return_value = None
    store.add.return_value = "abc123"
    return store


@pytest.fixture
def mock_embedder():
    embedder = MagicMock()
    embedder.encode.return_value = [0.1] * 384
    return embedder


class TestNoteEventHandler:
    def test_ignores_unsupported_extensions(self, mock_reader, mock_store, mock_embedder):
        handler = NoteEventHandler(mock_reader, mock_store, mock_embedder)
        event = MagicMock()
        event.src_path = "/tmp/notes.txt"
        event.is_directory = False
        handler.on_created(event)
        mock_reader.read.assert_not_called()

    def test_handles_supported_extension(self, mock_reader, mock_store, mock_embedder, tmp_path):
        handler = NoteEventHandler(mock_reader, mock_store, mock_embedder, debounce_seconds=0)
        img = tmp_path / "test.jpg"
        img.write_bytes(b"fake image")
        event = MagicMock()
        event.src_path = str(img)
        event.is_directory = False

        with patch("notes.watch.ingest_image") as mock_ingest:
            mock_ingest.return_value = MagicMock(note_id="abc123", skipped=False, error=None, path=str(img))
            handler.on_created(event)
            time.sleep(0.1)
            # Debounce is 0 so it should fire quickly
            # Give the thread a moment
            time.sleep(0.5)
            mock_ingest.assert_called_once()

    def test_ignores_directories(self, mock_reader, mock_store, mock_embedder):
        handler = NoteEventHandler(mock_reader, mock_store, mock_embedder)
        event = MagicMock()
        event.src_path = "/tmp/somedir"
        event.is_directory = True
        handler.on_created(event)
        mock_reader.read.assert_not_called()
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_watch.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'notes.watch'`

- [ ] **Step 3: Implement watch.py**

Create `src/notes/watch.py`:

```python
import logging
import threading
import time
from pathlib import Path

from watchdog.events import FileSystemEventHandler
from watchdog.observers import Observer

from notes.ingest import SUPPORTED_EXTENSIONS, ingest_image
from notes.reader import Reader
from notes.store import NoteStore

logger = logging.getLogger(__name__)


class NoteEventHandler(FileSystemEventHandler):
    def __init__(
        self,
        reader: Reader,
        store: NoteStore,
        embedder,
        debounce_seconds: float = 2.0,
    ):
        super().__init__()
        self.reader = reader
        self.store = store
        self.embedder = embedder
        self.debounce_seconds = debounce_seconds
        self._pending: dict[str, float] = {}
        self._lock = threading.Lock()
        self._timers: dict[str, threading.Timer] = {}

    def _should_process(self, path: str) -> bool:
        return (
            not Path(path).is_dir()
            and Path(path).suffix.lower() in SUPPORTED_EXTENSIONS
        )

    def on_created(self, event):
        if event.is_directory or not self._should_process(event.src_path):
            return
        self._schedule_ingest(event.src_path)

    def on_modified(self, event):
        if event.is_directory or not self._should_process(event.src_path):
            return
        self._schedule_ingest(event.src_path)

    def _schedule_ingest(self, path: str):
        with self._lock:
            if path in self._timers:
                self._timers[path].cancel()
            timer = threading.Timer(
                self.debounce_seconds, self._do_ingest, args=[path]
            )
            self._timers[path] = timer
            timer.start()

    def _do_ingest(self, path: str):
        with self._lock:
            self._timers.pop(path, None)
        image_path = Path(path)
        if not image_path.exists():
            return
        result = ingest_image(image_path, self.reader, self.store, self.embedder)
        if result.error:
            logger.error("Error ingesting %s: %s", path, result.error)
        elif result.skipped:
            print(f"Already ingested: {path} (id: {result.note_id})")
        else:
            print(f"Ingested: {path} (id: {result.note_id})")


def watch_directory(
    directory: Path,
    reader: Reader,
    store: NoteStore,
    embedder,
    verbose: bool = False,
) -> None:
    if verbose:
        logging.basicConfig(level=logging.DEBUG)

    handler = NoteEventHandler(reader, store, embedder)
    observer = Observer()
    observer.schedule(handler, str(directory), recursive=False)
    observer.start()
    print(f"Watching {directory} for new images... (Ctrl+C to stop)")

    try:
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        print("\nStopping watch mode...")
        observer.stop()
    observer.join()
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_watch.py -v`
Expected: all 3 tests PASS

- [ ] **Step 5: Commit**

```bash
git add src/notes/watch.py tests/test_watch.py
git commit -m "feat: add watch mode with debounced file monitoring"
```

---

### Task 8: CLI Entry Point

**Files:**
- Create: `src/notes/cli.py`
- Create: `tests/test_cli.py`

- [ ] **Step 1: Write failing tests for CLI**

Create `tests/test_cli.py`:

```python
import json
from unittest.mock import MagicMock, patch

import pytest
from click.testing import CliRunner

from notes.cli import cli


@pytest.fixture
def runner():
    return CliRunner()


@pytest.fixture
def mock_deps():
    """Patch heavy dependencies so CLI tests are fast."""
    mock_store = MagicMock()
    mock_embedder = MagicMock()
    mock_embedder.encode.return_value = [0.1] * 384
    mock_reader = MagicMock()

    with patch("notes.cli.NoteStore", return_value=mock_store) as mock_store_cls, \
         patch("notes.cli._load_embedder", return_value=mock_embedder), \
         patch("notes.cli.get_reader", return_value=mock_reader) as mock_get_reader, \
         patch("notes.cli.load_config") as mock_load_config:

        from notes.config import NotesConfig
        mock_load_config.return_value = NotesConfig()

        yield {
            "store_cls": mock_store_cls,
            "store": mock_store,
            "embedder": mock_embedder,
            "reader_cls": mock_get_reader,
            "reader": mock_reader,
            "load_config": mock_load_config,
        }


class TestCliHelp:
    def test_main_help(self, runner):
        result = runner.invoke(cli, ["--help"])
        assert result.exit_code == 0
        assert "ingest" in result.output
        assert "search" in result.output
        assert "list" in result.output
        assert "show" in result.output
        assert "delete" in result.output
        assert "watch" in result.output


class TestIngestCommand:
    def test_ingest_single_file(self, runner, mock_deps, tmp_path):
        img = tmp_path / "test.jpg"
        img.write_bytes(b"fake image")

        with patch("notes.cli.ingest_image") as mock_ingest:
            from notes.ingest import IngestResult
            mock_ingest.return_value = IngestResult(path=str(img), note_id="abc123")
            result = runner.invoke(cli, ["ingest", str(img)])

        assert result.exit_code == 0
        assert "abc123" in result.output

    def test_ingest_directory(self, runner, mock_deps, tmp_path):
        (tmp_path / "a.jpg").write_bytes(b"img1")
        (tmp_path / "b.png").write_bytes(b"img2")

        with patch("notes.cli.ingest_directory") as mock_ingest_dir:
            from notes.ingest import IngestResult
            mock_ingest_dir.return_value = [
                IngestResult(path=str(tmp_path / "a.jpg"), note_id="id1"),
                IngestResult(path=str(tmp_path / "b.png"), note_id="id2"),
            ]
            result = runner.invoke(cli, ["ingest", str(tmp_path)])

        assert result.exit_code == 0
        assert "id1" in result.output
        assert "id2" in result.output


class TestSearchCommand:
    def test_search_displays_results(self, runner, mock_deps):
        with patch("notes.cli.search_notes") as mock_search:
            from notes.search import SearchResult
            mock_search.return_value = [
                SearchResult(
                    note_id="abc123",
                    date="2026-03-15",
                    summary="Meeting notes",
                    tags=["meetings"],
                    snippet="Discussed Q2 deadlines",
                    score=0.85,
                ),
            ]
            result = runner.invoke(cli, ["search", "meeting deadlines"])

        assert result.exit_code == 0
        assert "abc123" in result.output
        assert "2026-03-15" in result.output

    def test_search_json_output(self, runner, mock_deps):
        with patch("notes.cli.search_notes") as mock_search:
            from notes.search import SearchResult
            mock_search.return_value = [
                SearchResult(
                    note_id="abc123",
                    date="2026-03-15",
                    summary="Meeting notes",
                    tags=["meetings"],
                    snippet="Discussed Q2 deadlines",
                    score=0.85,
                ),
            ]
            result = runner.invoke(cli, ["--json", "search", "meeting"])

        assert result.exit_code == 0
        parsed = json.loads(result.output)
        assert isinstance(parsed, list)
        assert parsed[0]["note_id"] == "abc123"


class TestListCommand:
    def test_list_notes(self, runner, mock_deps):
        mock_deps["store"].list_all.return_value = [
            {
                "id": "abc123",
                "document": "Note text",
                "metadata": {
                    "summary": "A note",
                    "tags": '["test"]',
                    "ingested_at": "2026-03-15T12:00:00Z",
                    "source_path": "/tmp/note.jpg",
                    "image_hash": "hash",
                },
            },
        ]
        result = runner.invoke(cli, ["list"])
        assert result.exit_code == 0
        assert "abc123" in result.output

    def test_list_empty(self, runner, mock_deps):
        mock_deps["store"].list_all.return_value = []
        result = runner.invoke(cli, ["list"])
        assert result.exit_code == 0
        assert "No notes" in result.output


class TestShowCommand:
    def test_show_note(self, runner, mock_deps):
        mock_deps["store"].get.return_value = {
            "id": "abc123",
            "document": "Full text of the note here",
            "metadata": {
                "summary": "A note",
                "tags": '["test"]',
                "ingested_at": "2026-03-15T12:00:00Z",
                "source_path": "/tmp/note.jpg",
                "image_hash": "hashval",
            },
        }
        result = runner.invoke(cli, ["show", "abc123"])
        assert result.exit_code == 0
        assert "Full text of the note here" in result.output

    def test_show_not_found(self, runner, mock_deps):
        mock_deps["store"].get.return_value = None
        result = runner.invoke(cli, ["show", "nonexistent"])
        assert result.exit_code != 0


class TestDeleteCommand:
    def test_delete_note(self, runner, mock_deps):
        mock_deps["store"].delete.return_value = True
        result = runner.invoke(cli, ["delete", "abc123"])
        assert result.exit_code == 0
        assert "Deleted" in result.output

    def test_delete_not_found(self, runner, mock_deps):
        mock_deps["store"].delete.return_value = False
        result = runner.invoke(cli, ["delete", "nonexistent"])
        assert result.exit_code != 0
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_cli.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'notes.cli'`

- [ ] **Step 3: Implement cli.py**

Create `src/notes/cli.py`:

```python
import json
import logging
from pathlib import Path

import click

from notes.config import load_config
from notes.ingest import IngestResult, ingest_directory, ingest_image
from notes.reader import get_reader
from notes.search import search_notes
from notes.store import NoteStore


def _load_embedder(model_name: str = "all-MiniLM-L6-v2"):
    from sentence_transformers import SentenceTransformer
    return SentenceTransformer(model_name)


class LazyContext:
    """Holds CLI state with lazy initialization of heavy dependencies."""

    def __init__(self, config, output_json, verbose):
        self.config = config
        self.output_json = output_json
        self.verbose = verbose
        self._store = None
        self._embedder = None
        self._reader = None

    @property
    def store(self):
        if self._store is None:
            self._store = NoteStore(self.config.db_path)
        return self._store

    @property
    def embedder(self):
        if self._embedder is None:
            self._embedder = _load_embedder()
        return self._embedder

    @property
    def reader(self):
        if self._reader is None:
            self._reader = get_reader(self.config.backend, self.config.llama_url)
        return self._reader


@click.group()
@click.option("--backend", default=None, help="Reader backend: tesseract, easyocr, or llama")
@click.option("--db-path", default=None, help="ChromaDB storage path")
@click.option("--llama-url", default=None, help="llama-server endpoint URL")
@click.option("--json", "output_json", is_flag=True, default=False, help="Output as JSON")
@click.option("--verbose", "-v", is_flag=True, default=False, help="Enable debug logging")
@click.option("--config", "config_path", default=None, type=click.Path(), help="Config file path")
@click.pass_context
def cli(ctx, backend, db_path, llama_url, output_json, verbose, config_path):
    """Notes CLI — semantic search for handwritten notes."""
    if verbose:
        logging.basicConfig(level=logging.DEBUG)

    config_file = Path(config_path) if config_path else None
    config = load_config(config_file)

    if backend:
        config.backend = backend
    if db_path:
        config.db_path = db_path
    if llama_url:
        config.llama_url = llama_url

    ctx.ensure_object(dict)
    ctx.obj = LazyContext(config, output_json, verbose)


@cli.command()
@click.argument("path")
@click.pass_context
def ingest(ctx, path):
    """Ingest an image or directory of images."""
    lctx = ctx.obj
    target = Path(path)

    if target.is_dir():
        results = ingest_directory(target, lctx.reader, lctx.store, lctx.embedder)
    elif target.is_file():
        results = [ingest_image(target, lctx.reader, lctx.store, lctx.embedder)]
    else:
        raise click.ClickException(f"Path not found: {path}")

    for r in results:
        _print_ingest_result(r, lctx.output_json)


def _print_ingest_result(r: IngestResult, as_json: bool):
    if as_json:
        click.echo(json.dumps({"path": r.path, "note_id": r.note_id, "skipped": r.skipped, "error": r.error}))
        return
    if r.error:
        click.echo(f"Error: {r.path} — {r.error}", err=True)
    elif r.skipped:
        click.echo(f"Already ingested: {r.path} (id: {r.note_id})")
    else:
        click.echo(f"Ingested: {r.path} (id: {r.note_id})")


@cli.command()
@click.argument("query")
@click.option("--date", default=None, help="Filter by date (YYYY-MM or YYYY-MM-DD)")
@click.option("--tag", default=None, help="Filter by tag")
@click.option("--limit", default=5, type=int, help="Max results")
@click.option("--threshold", default=0.7, type=float, help="Minimum similarity score")
@click.pass_context
def search(ctx, query, date, tag, limit, threshold):
    """Search notes by semantic similarity."""
    lctx = ctx.obj
    results = search_notes(
        query, lctx.store, lctx.embedder,
        limit=limit, threshold=threshold,
        date_filter=date, tag_filter=tag,
    )

    if lctx.output_json:
        output = [
            {
                "note_id": r.note_id,
                "date": r.date,
                "summary": r.summary,
                "tags": r.tags,
                "snippet": r.snippet,
                "score": r.score,
            }
            for r in results
        ]
        click.echo(json.dumps(output, indent=2))
        return

    if not results:
        click.echo("No matching notes found.")
        return

    for r in results:
        header = f"[{r.note_id}] {r.date}"
        if r.summary:
            header += f" — {r.summary}"
        click.echo(header)
        if r.tags:
            click.echo(f"  Tags: {', '.join(r.tags)}")
        click.echo(f'  "{r.snippet[:100]}..."' if len(r.snippet) > 100 else f'  "{r.snippet}"')
        click.echo()


@cli.command("list")
@click.option("--date", default=None, help="Filter by date (YYYY-MM or YYYY-MM-DD)")
@click.pass_context
def list_notes(ctx, date):
    """List all ingested notes."""
    lctx = ctx.obj

    where = None
    if date:
        where = {"ingested_at": {"$gte": date}}

    notes = lctx.store.list_all(where=where)

    if lctx.output_json:
        click.echo(json.dumps(notes, indent=2))
        return

    if not notes:
        click.echo("No notes found.")
        return

    for note in notes:
        meta = note["metadata"]
        ingested = meta.get("ingested_at", "")[:10]
        summary = meta.get("summary", "")
        line = f"[{note['id']}] {ingested}"
        if summary:
            line += f" — {summary}"
        click.echo(line)


@cli.command()
@click.argument("note_id")
@click.pass_context
def show(ctx, note_id):
    """Show full text and metadata for a note."""
    lctx = ctx.obj
    note = lctx.store.get(note_id)

    if note is None:
        raise click.ClickException(f"Note not found: {note_id}")

    if lctx.output_json:
        click.echo(json.dumps(note, indent=2))
        return

    meta = note["metadata"]
    click.echo(f"ID: {note['id']}")
    click.echo(f"Date: {meta.get('ingested_at', '')[:10]}")
    click.echo(f"Source: {meta.get('source_path', '')}")
    if meta.get("summary"):
        click.echo(f"Summary: {meta['summary']}")
    if meta.get("tags") and meta["tags"] != "[]":
        try:
            tags = json.loads(meta["tags"])
            click.echo(f"Tags: {', '.join(tags)}")
        except (json.JSONDecodeError, TypeError):
            pass
    click.echo(f"Hash: {meta.get('image_hash', '')}")
    click.echo()
    click.echo(note["document"])


@cli.command()
@click.argument("note_id")
@click.pass_context
def delete(ctx, note_id):
    """Delete a note."""
    lctx = ctx.obj
    if lctx.store.delete(note_id):
        click.echo(f"Deleted: {note_id}")
    else:
        raise click.ClickException(f"Note not found: {note_id}")


@cli.command()
@click.argument("directory", required=False)
@click.pass_context
def watch(ctx, directory):
    """Watch a directory for new images and auto-ingest."""
    from notes.watch import watch_directory as _watch_directory

    lctx = ctx.obj
    watch_dir = directory or lctx.config.watch_dir
    if not watch_dir:
        raise click.ClickException(
            "No directory specified. Pass a directory argument or set watch_dir in config."
        )

    target = Path(watch_dir).expanduser()
    if not target.is_dir():
        raise click.ClickException(f"Directory not found: {watch_dir}")

    _watch_directory(target, lctx.reader, lctx.store, lctx.embedder, verbose=lctx.verbose)
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_cli.py -v`
Expected: all 11 tests PASS

- [ ] **Step 5: Commit**

```bash
git add src/notes/cli.py tests/test_cli.py
git commit -m "feat: add Click CLI with all subcommands"
```

---

### Task 9: Docs Update — Virtual Environment Setup

**Files:**
- Modify: `docs/handwritten-notes-cli-guide.md`

- [ ] **Step 1: Add virtual environment section to the guide**

Insert a new "Step 3: Set Up a Virtual Environment" section between the current Step 2 and Step 3. Renumber all subsequent steps (old Step 3 becomes Step 4, etc.). Update the Table of Contents accordingly.

Replace the Table of Contents with:

```markdown
## Table of Contents

1. [How It Works](#how-it-works)
2. [Prerequisites](#prerequisites)
3. [Step 1: Set Up AWS](#step-1-set-up-aws)
4. [Step 2: Install System Dependencies](#step-2-install-system-dependencies)
5. [Step 3: Set Up a Virtual Environment](#step-3-set-up-a-virtual-environment)
6. [Step 4: Install the Notes CLI](#step-4-install-the-notes-cli)
7. [Step 5: Configure](#step-5-configure)
8. [Step 6: Ingest Your First Note](#step-6-ingest-your-first-note)
9. [Step 7: Search Your Notes](#step-7-search-your-notes)
10. [Step 8: Set Up Watch Mode (Optional)](#step-8-set-up-watch-mode-optional)
11. [Step 9: Give Friends Access (Optional)](#step-9-give-friends-access-optional)
12. [Upgrading to a Better OCR Backend](#upgrading-to-a-better-ocr-backend)
13. [Command Reference](#command-reference)
14. [Troubleshooting](#troubleshooting)
```

Insert this new section after the Step 2 section (after the `tesseract --version` verification):

```markdown
## Step 3: Set Up a Virtual Environment

A virtual environment keeps the Notes CLI and its dependencies isolated from your system Python. This is the recommended way to install on your server.

```bash
# Create a virtual environment
python3 -m venv ~/notes-venv

# Activate it
source ~/notes-venv/bin/activate
```

Your prompt should now show `(notes-venv)` at the beginning.

**Important:** You need to activate the virtual environment each time you open a new terminal session. To make this automatic, add it to your shell profile:

```bash
echo 'source ~/notes-venv/bin/activate' >> ~/.bashrc
```

**Alternative — pipx:** If you prefer not to manage a virtual environment, you can use `pipx` instead. It automatically creates an isolated environment for CLI tools:

```bash
pipx install .
```

With pipx, the `notes` command is always available without activation. The rest of this guide uses the virtual environment approach — if you chose pipx, skip the `pip install .` step in the next section and use `pipx install .` instead.

---
```

Then renumber all subsequent section headers:
- "Step 3: Install the Notes CLI" → "Step 4: Install the Notes CLI"
- "Step 4: Configure" → "Step 5: Configure"
- "Step 5: Ingest Your First Note" → "Step 6: Ingest Your First Note"
- "Step 6: Search Your Notes" → "Step 7: Search Your Notes"
- "Step 7: Set Up Watch Mode (Optional)" → "Step 8: Set Up Watch Mode (Optional)"
- "Step 8: Give Friends Access (Optional)" → "Step 9: Give Friends Access (Optional)"

Also update the install command in the new Step 4 (formerly Step 3) to use `pip install .` instead of `pipx install .`:

Replace:
```bash
# Install the CLI
pipx install .
```

With:
```bash
# Install the CLI (with Tesseract backend)
pip install ".[tesseract]"
```

- [ ] **Step 2: Verify the table of contents links are correct**

Manually review that all `#step-N-...` anchors match the new section headers.

- [ ] **Step 3: Commit**

```bash
git add docs/handwritten-notes-cli-guide.md
git commit -m "docs: add virtual environment setup section to guide"
```

---

### Task 10: Install and Smoke Test

**Files:** None (verification only)

- [ ] **Step 1: Install the package in dev mode**

Run: `pip install -e ".[all,dev]"`
Expected: successful installation with all dependencies

- [ ] **Step 2: Run the full test suite**

Run: `pytest tests/ -v --tb=short`
Expected: all tests PASS

- [ ] **Step 3: Verify the CLI entry point works**

Run: `notes --help`
Expected: help output showing all subcommands and global flags

- [ ] **Step 4: Fix any issues found**

If any tests fail or the CLI doesn't load, fix the issues and re-run. Commit fixes.

- [ ] **Step 5: Final commit if any fixes were needed**

```bash
git add -A
git commit -m "fix: resolve issues found during smoke testing"
```
