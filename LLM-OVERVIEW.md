# LLM-OVERVIEW — Atlas_OLD
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas (Atlas_OLD) is a personal content extraction and transcript ingestion pipeline (packaged as Atlas v2.0.0). It processes media URLs, priority podcast RSS feeds, email bookmarks, and web content into a local SQLite-backed knowledge store. The architecture incorporates an Organized Operational Setup (OOS) log-stream model and multi-stage content processing pipelines, with external hooks for media downloads and API-driven transcript hunting.

## Machine & Host Ownership
No multi-host information is available; `homelab.yaml` explicitly designates runtime production host as `unknown` (`managed_by: unknown`, unit: `atlas-old`, lifecycle: `development`, monitoring: `standby`), and live status probing is disabled.

## What is actually built
- **Core Processing Engines & Workers:**
  - `worker.py` (`AtlasWorker`): Asynchronous background service executing `process_queue()` via `core.database.get_database()` and `core.processor.get_processor()`.
  - `simple_processor.py` (`SimpleProcessor`): Stage-based batch processor that iterates over pending items in `data/atlas.db` (`stage = 0`).
  - `your_podcast_processor.py` (`YourPodcastProcessor`): Targeted podcast extraction engine querying dedicated feeds listed in `config/your_priority_podcasts.json` using `your_podcast_discovery.YourPodcastDiscovery`.
  - `comprehensive_transcript_hunter.py` (`ComprehensiveTranscriptHunter`): Exhaustive fallback crawler querying Tavily (`TAVILY_API_KEY`), Google Custom Search (`GOOGLE_SEARCH_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID`), and YouTube (`YOUTUBE_API_KEY`) APIs.
- **OOS (Organized Operational Setup) & Log Stream:**
  - `batch_database_sync.py` (`BatchDatabaseSync`): Reads streaming log events from `oos.log` using `log_views.get_views()` and synchronizes them in transactional batches into `data/oos.db` (enforcing SQLite WAL mode and a 30-second busy timeout).
  - `oos_service_manager.py`: Service manager supporting installation to `/opt/oos`, service lifecycle controls, and systemd watchdog validation via `Makefile`.
- **Ingestion & External Integrations:**
  - Gmail Integration: Real-time bookmark ingestion parsing inbound emails to extract media links.
  - AppleScript & Downloader Bridges: Scripts (`DOWNIE_APPLESCRIPT_BRIDGE.applescript`, `DOWNIE_ATLAS_MAC_AUTOMATION.sh`, `HYPERDUCK_DOWNIE_ATLAS_SETUP.sh`) facilitating automated media downloading via Downie and Hyperduck.
- **Configuration & Secrets:**
  - `helpers.configuration_manager.ConfigurationManager` and `helpers.secret_manager.SecretManager`: Tested configuration loading and credential handling across operational environments (`test_configuration_management.py`).
- **Data Stores & Schema:**
  - `data/atlas.db` (SQLite): Primary content database containing the `content` table (tracked columns include `id`, `url`, `title`, `content_type`, and processing `stage`).
  - `data/oos.db` (SQLite): Log event aggregation database populated by `batch_database_sync.py`.
- **Dependencies & Environment:**
  - Python package: `atlas` v2.0.0 (`pyproject.toml`, requires Python >= 3.8).
  - Runtime dependencies: `fastapi>=0.100.0`, `uvicorn>=0.20.0`, `sqlalchemy>=2.0.0`, `httpx>=0.24.0`, `requests>=2.25.0`, `PyYAML>=6.0`, `python-dotenv>=1.0.0`, `pytest>=8.0.0` (with plugins `pytest-asyncio`, `pytest-cov`, `pytest-timeout`, `pytest-xdist`).
  - Dev tooling: `ruff`, `black`, `mypy`, `bandit`, `pre-commit`, `pytest-mock`.
  - Node.js: `package.json` present as an empty stub `{}`.
  - Project Contract: `homelab.yaml` conforming to `homelab.project/v1` (`project.id: atlas-old`, sink `homelab-api:/observations`, secrets consumer `atlas-old`).

## Canonical entry points
- `atlas-manager`: CLI entry point defined in `pyproject.toml` pointing to `atlas_manager:main`.
- `python3 worker.py`: Starts the continuous background processing worker.
- `python3 simple_processor.py`: Triggers stage 0 batch extraction on `data/atlas.db`.
- `python3 your_podcast_processor.py`: Runs priority podcast discovery and episode processing.
- `python3 batch_database_sync.py`: Executes log synchronization from `oos.log` to `data/oos.db`.
- `python3 comprehensive_transcript_hunter.py`: Runs multi-API transcript retrieval pipeline.
- `make [start|stop|restart|status|test|validate]`: Operational control via `Makefile` (installs to `/opt/oos`).
- `python3 -m pytest`: Runs the test suite covering configuration management, workers, and adapters.
