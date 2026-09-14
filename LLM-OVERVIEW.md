# LLM-OVERVIEW — Atlas_OLD
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Personal content ingestion, podcast transcript discovery, and content processing pipeline (Atlas v2 / OOS system). It ingests content items, extracts high-value transcripts (>10,000 chars) across targeted podcasts, syncs log-streams, and exposes CLI/manager utilities and worker processing pipelines into SQLite backends (`data/atlas.db`, `data/oos.db`).

## Machine & Host Ownership
- **Homelab Contract (`homelab.yaml`)**: Service ID `atlas-old` (lifecycle: `development`, monitoring state: `standby`), managed as system unit `atlas-old`.
- Host specifics for production deployment are listed as `unknown` in project metadata, with macOS execution support via AppleScript/shell integrations (`DOWNIE_APPLESCRIPT_BRIDGE.applescript`, `DOWNIE_ATLAS_MAC_AUTOMATION.sh`).

## What is actually built
- **Core Package (`pyproject.toml`)**:
  - Python package named `atlas` version 2.0.0.
  - Dependencies: `pytest`, `pytest-asyncio`, `pytest-cov`, `httpx`, `requests`, `fastapi`, `uvicorn`, `sqlalchemy`, `python-dotenv`, `PyYAML`.
  - Console script entry point: `atlas-manager = atlas_manager:main`.
  - Modules exposed via setuptools: `atlas_manager`, `atlas_log_processor`, `universal_url_processor`.
- **Database & Storage Architecture**:
  - Primary SQLite databases: `data/atlas.db` (storing `content` table with ingestion stage processing state 0..N) and `data/oos.db` (for OOS log-stream event tracking).
  - SQLite WAL mode and busy timeouts configured across components for concurrent access (`batch_database_sync.py`).
- **Processing & Ingestion Engines**:
  - `your_podcast_processor.py` / `your_podcast_discovery.py`: Ingests priority podcasts configured via `config/your_priority_podcasts.json`.
  - `comprehensive_transcript_hunter.py`: Multi-API exhaustive transcript search engine relying on Tavily (`TAVILY_API_KEY`), Google Search API (`GOOGLE_SEARCH_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID`), and YouTube API (`YOUTUBE_API_KEY`).
  - `simple_processor.py`: Moves `content` records out of stage 0 in batch operations.
  - `worker.py`: Async background worker loop (`AtlasWorker`) connecting `core.database` and `core.processor`.
  - `batch_database_sync.py`: Batches log stream events to database from log views (`oos.log`).
- **Automation & Integrations**:
  - Gmail ingestion workflows (`ATLAS_V3_GMAIL_SETUP.md`, `GMAIL_INTEGRATION.md`).
  - Downie Mac automation & bridge scripts (`DOWNIE_APPLESCRIPT_BRIDGE.applescript`, `DOWNIE_ATLAS_MAC_AUTOMATION.sh`).
  - OOS Service Management via `Makefile` targets (`install`, `uninstall`, `start`, `stop`, `test`, `lint`, `validate`).

## Canonical entry points
- **CLI Manager**: `atlas-manager` (mapped to `atlas_manager:main`).
- **Worker Execution**: `python3 worker.py` (continuous async queue processing loop).
- **Podcast Processing**: `python3 your_podcast_processor.py`.
- **Log Stream Database Sync**: `python3 batch_database_sync.py`.
- **Configuration & Secret Management**: `helpers/configuration_manager.py` and `helpers/secret_manager.py` (tested via `pytest test_configuration_management.py`).
- **Operational Management**: Service control via `Makefile` (`make install`, `make start`, `make test`).
