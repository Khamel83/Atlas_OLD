# LLM-OVERVIEW — Atlas_OLD
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas (cataloged as `atlas-old` in `homelab.yaml`, version 2.0.0) is an event-driven personal content consumption, tracking, and transcript extraction pipeline. Engineered to monitor content feeds—primarily an indexed list of 253 priority podcasts—it extracts full transcripts (filtering for comprehensive transcripts exceeding 10,000 characters) into a queryable local SQLite knowledge store. The repository is in `development` lifecycle status on `standby` under the Homelab project contract (`homelab.yaml`). It encompasses an architectural evolution from v1 to v2 (managing 22,549 historical items and 9,566 extracted transcripts in `data/atlas.db`), ingestion bridges for Gmail bookmark processing and Mac automation (Downie and Hyperduck), and an Organized Operational Setup (OOS) log-stream synchronization architecture.

## Machine & Host Ownership
Per `homelab.yaml`, `runtime.production.host` is `unknown` (managed by `unknown`, systemd unit `atlas-old`); no multi-host configuration is present in the repository evidence.

## What is actually built
- **Core Package & Dependencies**:
  - Python package `atlas` (v2.0.0) configured via `pyproject.toml` with `setuptools.build_meta` build system requiring Python `>=3.8`.
  - Top-level Python modules configured in `pyproject.toml`: `atlas_manager`, `atlas_log_processor`, and `universal_url_processor`.
  - Production dependencies: `fastapi>=0.100.0`, `uvicorn>=0.20.0`, `sqlalchemy>=2.0.0`, `httpx>=0.24.0`, `requests>=2.25.0`, `python-dotenv>=1.0.0`, `PyYAML>=6.0`.
  - Development & QA dependencies: `pytest>=8.0.0`, `pytest-asyncio>=0.21.0`, `pytest-cov>=4.0.0`, `pytest-timeout>=2.1.0`, `pytest-xdist>=3.0.0`, `pytest-mock>=3.10.0`, `ruff>=0.1.0`, `black>=23.0.0`, `mypy>=1.0.0`, `bandit>=1.7.0`, `pre-commit>=3.0.0`.
  - Empty `package.json` indicating Node.js is present only as a stub.
- **Database & Persistence Layer**:
  - Primary SQLite database: `data/atlas.db` maintaining content metadata and stage tracking. Contains table `content` with fields `id`, `url`, `title`, `content_type`, and `stage` (stage 0 represents unextracted items awaiting processing).
  - Operational Log SQLite database: `data/oos.db`, operating alongside `oos.log`. Configured with `PRAGMA journal_mode=WAL` and `PRAGMA busy_timeout=30000` for concurrent read/write transactions.
- **Content Ingestion & Processing Subsystems**:
  - `your_podcast_processor.py` (`YourPodcastProcessor`): Ingestion engine reading `config/your_priority_podcasts.json` (253 priority podcasts) and delegating to `your_podcast_discovery.YourPodcastDiscovery` to discover and record episodes into `data/atlas.db`.
  - `simple_processor.py` (`SimpleProcessor`): Minimal stage-advancement worker querying `content` records where `stage = 0` and transitioning items through extraction batches.
  - `worker.py` (`AtlasWorker`): Asynchronous background queue consumer running an event loop via `core.database.get_database()` and `core.processor.get_processor()`.
  - `comprehensive_transcript_hunter.py` (`ComprehensiveTranscriptHunter`): Multi-engine fallback scraper using `requests.Session` with external discovery APIs (`TAVILY_API_KEY`, `GOOGLE_SEARCH_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID`, `YOUTUBE_API_KEY`) to locate full transcripts across aggregator sites.
  - `batch_database_sync.py` (`BatchDatabaseSync`): Log synchronization daemon extracting views from `oos.log` via `log_views.get_views()` and performing batched, retry-backed writes into `data/oos.db`.
- **Integrations & Desktop Bridges**:
  - Gmail & Email Ingestion: Real-time bookmark and email consumption systems documented in `ATLAS_V3_GMAIL_SETUP.md`, `GMAIL_INTEGRATION.md`, and `EMAIL_TO_ATLAS_SETUP.md`.
  - Mac Media Automation: Bridge scripts `DOWNIE_APPLESCRIPT_BRIDGE.applescript`, `DOWNIE_ATLAS_MAC_AUTOMATION.sh`, and `HYPERDUCK_DOWNIE_ATLAS_SETUP.sh` routing media links through Safari and Hyperduck to Downie.
- **Configuration & Operations**:
  - Configuration and secret management subsystems: `helpers.configuration_manager.ConfigurationManager` (with `Environment` support) and `helpers.secret_manager.SecretManager`, verified in `test_configuration_management.py`.
  - Project management metadata defined in `homelab.yaml` (`broker_consumer: atlas-old`, event sink `homelab-api:/observations`).
  - OOS Service orchestration: Root `Makefile` defining deployment to `/opt/oos` (`/opt/oos/oos_service_manager.py`), service controls, systemd watchdog tests (`test-watchdog`), resource tests, and search validation.

## Canonical entry points
- **CLI Commands & Executables**:
  - `atlas-manager`: CLI entry point defined in `pyproject.toml` pointing to `atlas_manager:main`.
- **Pipeline & Processing Daemons**:
  - `worker.py`: Background worker service running continuous async queue processing (`AtlasWorker.process_queue`).
  - `your_podcast_processor.py`: Direct execution script for priority podcast discovery and episode queueing.
  - `simple_processor.py`: Script driving batch transitions for Stage 0 content in `data/atlas.db`.
  - `batch_database_sync.py`: Daemon for batch syncing `oos.log` events into `data/oos.db`.
  - `comprehensive_transcript_hunter.py`: Standalone CLI scraper querying multi-engine search APIs for episode transcripts.
- **Service & Infrastructure Management**:
  - `Makefile`: Controls OOS installation (`make install` to `/opt/oos`), service life cycle (`make start`, `make stop`, `make restart`, `make status`), linting, and targeted test suites.
  - `oos_service_manager.py`: Service manager script deployed under `/opt/oos`.
  - `DOWNIE_ATLAS_MAC_AUTOMATION.sh` / `HYPERDUCK_DOWNIE_ATLAS_SETUP.sh`: Shell automation entry points for Mac Mini desktop ingestion.
- **Testing**:
  - `pytest`: Primary test execution engine running test suites including `test_configuration_management.py`.
