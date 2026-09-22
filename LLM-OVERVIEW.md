# LLM-OVERVIEW — Atlas_OLD
> Current compressed briefing. Updated 2026-09-21. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Personal content consumption pipeline (branded **Atlas**) that discovers, extracts, and stages transcripts from ~253 priority podcasts into a unified SQLite knowledge base. The system has undergone a v1→v2 migration (22,549 items migrated) and is now receiving v3-era Gmail and Mac-desktop ingestion layers. `pyproject.toml` names it `atlas` at version `2.0.0`. `homelab.yaml` registers it as `atlas-old`, lifecycle `development`, monitoring `standby`. No AGENTS.md is present; no independent vocabulary authority exists.

## Machine & Host Ownership

`homelab.yaml` lists `runtime.production.host: unknown` and `managed_by: unknown`. No status probe output is available (probe disabled). No multi-host topology is inferable from available evidence. All automation scripts (e.g., `DOWNIE_ATLAS_MAC_AUTOMATION.sh`, `HYPERDUCK_DOWNIE_ATLAS_SETUP.sh`) reference Mac Mini–side AppleScript/Downie bridges, implying a macOS ingestion node feeding an unspecified backend, but no hostname or IP is confirmed by evidence.

## What is actually built

### Core database
- **`data/atlas.db`** — SQLite; primary store. `simple_processor.py` queries a `content` table with columns: `id`, `url`, `title`, `content_type`, `stage` (integer stage pipeline: 0→N).
- **`data/oos.db`** — SQLite; OOS (Organized Operational Setup) operational log store, used by `batch_database_sync.py` with WAL mode and 30 s busy timeout.

### Processing pipeline modules
| File | Role |
|---|---|
| `worker.py` | `AtlasWorker` — async background worker; pulls from processing queue via `core.database` + `core.processor`; tracks `task_count`, `error_count`; signal-aware. |
| `simple_processor.py` | `SimpleProcessor` — minimal stage-mover; batch-fetches Stage-0 `content` rows; pure SQLite, no external deps. |
| `your_podcast_processor.py` | `YourPodcastProcessor` — loads `config/your_priority_podcasts.json` (253 podcasts); delegates discovery to `your_podcast_discovery.YourPodcastDiscovery`. |
| `comprehensive_transcript_hunter.py` | `ComprehensiveTranscriptHunter` — exhaustive multi-API transcript search; uses Tavily, Google Search, YouTube APIs (env vars: `TAVILY_API_KEY`, `GOOGLE_SEARCH_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID`, `YOUTUBE_API_KEY`). |
| `batch_database_sync.py` | `BatchDatabaseSync` — tails `oos.log`, syncs events to `oos.db` in batches; uses `log_views.get_views()`. |
| `atlas_manager` (entry point) | CLI entry point declared in `pyproject.toml` `[project.scripts]`; maps to `atlas_manager:main`. |
| `atlas_log_processor` | Declared as top-level module in `[tool.setuptools] py-modules`; log processing layer. |
| `universal_url_processor` | Declared as top-level module; URL normalization/processing. |

### Ingestion subsystems (Mac-side automation)
- **Downie/Hyperduck bridge**: `DOWNIE_APPLESCRIPT_BRIDGE.applescript`, `DOWNIE_ATLAS_MAC_AUTOMATION.sh`, `HYPERDUCK_DOWNIE_ATLAS_SETUP.sh` — intercept Hyperduck URL sends, pass to Downie for download, forward metadata to Atlas.
- **Gmail integration** (v3): `GMAIL_INTEGRATION.md`, `GMAIL_SETUP_CHECKLIST.md`, `ATLAS_V3_GMAIL_SETUP.md` — real-time bookmark processing via Gmail labels; added in commits `1e8044cc2` / `dfb4c5187`.
- **Email-to-Atlas**: `EMAIL_TO_ATLAS_SETUP.md` — general email ingestion pathway, commit `d6dd83d5c`.

### Helpers / config
- `helpers/configuration_manager.py` — `ConfigurationManager`, `Environment` enum; loads layered config files.
- `helpers/secret_manager.py` — `SecretManager`; secret injection layer.
- `config/your_priority_podcasts.json` — 253 prioritized podcast definitions.
- `core/database.py`, `core/processor.py` — imported by `worker.py`; factory functions `get_database()`, `get_processor()`.

### OOS service layer
- `Makefile` targets: `install`, `start`, `stop`, `restart`, `status`, `test`, `test-watchdog`, `test-resources`, `test-search`, `lint`, `format`, `validate`, `logs`, `metrics`.
- Installs to `/opt/oos/`; managed via `oos_service_manager.py` (referenced in Makefile, not shown).

### Key dependencies (from `pyproject.toml`)
`fastapi`, `uvicorn`, `sqlalchemy>=2.0`, `httpx`, `requests`, `python-dotenv`, `PyYAML`, `pytest` stack (asyncio, cov, timeout, xdist).

### Test surface
`test_configuration_management.py` tests `ConfigurationManager` and `SecretManager` with `pytest` fixtures and temp directories. Commit `9f245e6a8` updated 57 test files.

## Canonical entry points

| Entry point | How to invoke | Purpose |
|---|---|---|
| `atlas-manager` CLI | `atlas-manager` (after `pip install -e .`) | Primary management CLI |
| Worker service | `python3 worker.py` | Async background queue processor |
| Simple processor | `python3 simple_processor.py` | Lightweight stage-0 batch processor |
| Podcast processor | `python3 your_podcast_processor.py` | Run priority podcast discovery + extraction |
| Transcript hunter | `python3 comprehensive_transcript_hunter.py` | Exhaustive multi-API transcript search |
| OOS service | `make start` / `make install` | Install and run OOS operational layer |
| Tests | `python3 -m pytest` | Full test suite |
| Editable install | `pip install -e .` | Dev install; exposes all `py-modules` |
