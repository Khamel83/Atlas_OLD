# LLM-OVERVIEW — Atlas_OLD
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

**Personal content consumption pipeline** that discovers, extracts, and processes transcripts from 253 priority podcasts into a unified SQLite knowledge base. The system is event-driven (processes content as consumed) and uses a stage-based content processing model. Python 3.8+ with FastAPI, SQLAlchemy, and async worker patterns. Currently in `development` lifecycle per homelab contract. The repository has a documented history of system chaos from competing/overlapping subsystems (see commit `cce12f732` and `9f54cdfba`), and has undergone a v1→v2 migration moving 22,549 items. Recent work focuses on Gmail real-time bookmark ingestion, Downie/Hyperduck Mac Mini bridge for Safari bookmark processing, and an 18-hour processing guarantee.

**No AGENTS.md is present** in the repository. The header references it as the authority for agent behavior, but it does not exist. Do not assume agent rules from this file alone.

## Machine & Host Ownership

No multi-host information is available. The homelab contract (`homelab.yaml`) lists production host as `unknown` and managed_by as `unknown`. Monitoring state is `standby`. No AGENTS.md exists to define host ownership. The OOS Makefile references `/opt/oos` as an install target and a `bi` binary, suggesting a Linux service deployment, but no confirmed production host is documented.

## What is actually built

### Core Python Package (`atlas` v2.0.0)

**Modules** (from `pyproject.toml` `[tool.setuptools] py-modules`):
- `atlas_manager` — CLI entry point (`atlas-manager` script)
- `atlas_log_processor` — log processing
- `universal_url_processor` — URL processing

**Dependencies**: FastAPI, uvicorn, SQLAlchemy 2.0+, httpx, requests, python-dotenv, PyYAML. Dev: ruff, black, pytest-mock, bandit, mypy, pre-commit.

### Processing Subsystems

**`worker.py` — Atlas Worker Service**
- Async background worker using `asyncio`
- Imports `core.database.get_database()` and `core.processor.get_processor()`
- Continuous queue-processing loop with signal handling
- Tracks task_count and error_count

**`simple_processor.py` — Simple Content Processor**
- Minimal stage-based processor
- Reads Stage 0 items from `content` table in `data/atlas.db`
- Columns observed: `id, url, title, content_type, stage`
- Batch processing with configurable batch_size (default 10)

**`your_podcast_processor.py` — Podcast Processing Engine**
- Dedicated processor for user's specific podcasts
- Loads `config/your_priority_podcasts.json` (253 podcasts)
- Uses `your_podcast_discovery.YourPodcastDiscovery` for source discovery
- DB at `data/atlas.db`

**`comprehensive_transcript_hunter.py` — Exhaustive Transcript Search**
- Multi-API decision tree: Tavily, Google Custom Search, YouTube Data API
- API keys from env: `TAVILY_API_KEY`, `GOOGLE_SEARCH_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID`, `YOUTUBE_API_KEY`
- Known transcript aggregator site list
- DB at `data/atlas.db`

### OOS (Organized Operational Setup) Layer

**`batch_database_sync.py` — Batch Log Sync**
- Syncs log events to `data/oos.db` in batches
- Uses `log_views.get_views()` for log parsing
- WAL mode, busy_timeout=30000, retry logic (max 3 retries)
- Tracks `last_sync_position` for incremental sync

**`oos_service_manager.py`** — Service manager (referenced in Makefile, installs to `/opt/oos`)

**Makefile targets**: `install`, `uninstall`, `start`, `stop`, `restart`, `status`, `test`, `test-watchdog`, `test-resources`, `test-search`, `lint`, `format`, `clean`, `validate`, `logs`, `metrics`

### Configuration & Secrets

**`helpers/configuration_manager.py`** — `ConfigurationManager` class with `Environment` enum
**`helpers/secret_manager.py`** — `SecretManager` class
- Tested in `test_configuration_management.py`

### Database

- **`data/atlas.db`** — Main content database. `content` table with columns: `id, url, title, content_type, stage`. Stage-based processing (Stage 0 = pending).
- **`data/oos.db`** — OOS log-stream database. WAL mode.

### Integration Subsystems

- **Gmail integration** — Real-time bookmark processing (commits `1e8044cc2`, `dfb4c5187`, `b8f63663a`). Setup docs in `GMAIL_INTEGRATION.md`, `GMAIL_SETUP_CHECKLIST.md`, `ATLAS_V3_GMAIL_SETUP.md`.
- **Downie/Hyperduck Mac Mini bridge** — AppleScript + shell automation for Safari bookmark capture with Downie failure detection (commits `299df6f0c`, `d6dd83d5d`). Files: `DOWNIE_APPLESCRIPT_BRIDGE.applescript`, `DOWNIE_ATLAS_MAC_AUTOMATION.sh`, `HYPERDUCK_DOWNIE_ATLAS_SETUP.sh`.
- **1Password integration** — Made optional in dev-gate (commit `4e121fa74`).

### Homelab Contract (`homelab.yaml`)

- Schema: `homelab.project/v1`
- Project ID: `atlas-old`, kind: `service`, lifecycle: `development`
- Owner: `homelab`
- Monitoring state: `standback`, health source: `homelab-api`
- No required/optional dependencies declared
- Secrets: `broker_consumer: atlas-old`
- Docs index: `README.md`, operations: `docs/OPERATIONS.md`

## Canonical entry points

| Entry point | Command | Purpose |
|---|---|---|
| CLI | `atlas-manager` | Main management CLI (pyproject script) |
| Worker | `python worker.py` | Async background queue processor |
| Simple batch | `python simple_processor.py` | Stage-based batch content processing |
| Podcast engine | `python your_podcast_processor.py` | Dedicated podcast transcript processing |
| Transcript hunt | `python comprehensive_transcript_hunter.py` | Exhaustive multi-API transcript search |
| OOS log sync | `python batch_database_sync.py` | Batch log event sync to oos.db |
| OOS service | `make install && make start` | Install and start OOS service manager |
| Tests | `python -m pytest` | Run test suite |
| Lint | `make lint` | Run ruff/black |
| Service status | `make status` | Check OOS service state |

### Gotchas

- **No AGENTS.md exists** despite being referenced as the authority. Agent behavior rules are undefined.
- **Multiple overlapping processors** (`simple_processor.py`, `your_podcast_processor.py`, `worker.py`) coexist — likely migration artifacts. The v1→v2 migration is documented but competing systems have caused chaos (commit `cce12f732`).
- **No status probe output** available (disabled). Runtime state is unknown from this briefing.
- **Production host is unknown** — do not assume a deployment target.
- **SQLite is the only database** — no external DB dependencies declared in homelab.yaml.
- **API keys are environment-driven** — Tavily, Google, YouTube keys required for transcript hunting; missing keys will degrade functionality.
- **OOS installs to `/opt/oos`** with root ownership — requires sudo for service management.

<!-- janitor:brief-provenance
{"body_sha256": "dc8129811e4cdabcf75b6df88f36ee35d1565628dcfb78e3c5fa5d52cbb33e5f", "default_branch": "main", "generated_at": "2026-10-04T11:44:00+00:00", "input_dirty": true, "input_hashes": {"LLM-OVERVIEW.md": "721d8d1e90398f16c6d292819c88301bbcbc0b06d69c3fe7090e9804f9a73cd8", "Makefile": "6cc5c5a7ce2afdf13b9fb9346c49ce6fc3b18716c19ccf41f352522872f4a3b0", "README.md": "ad60e255773e46a4b9c33ff06248ed54498930616e769c8492dbd2f1aabdf461", "batch_database_sync.py": "d33475d416027aaab1c135ab2e615cd8dc7965796d7e08556f0d1c946c7994fa", "comprehensive_transcript_hunter.py": "19b295ae131896f221595ecbcdd58dcb912a15320827d7dd3c410a3d68de0230", "homelab.yaml": "fe15ab24455d51e05d45a7c8fbb1b1019a3bef9edf0103385e1938e0b865e05d", "package.json": "ca3d163bab055381827226140568f3bef7eaac187cebd76878e0b63e9e442356", "pyproject.toml": "23699aeb2204273c26229e40594aea8f7a9f9e82f6d9d8f82d15da4708199169", "simple_processor.py": "af60f5639213b8bb2d97012a84ce140473447641c977d8a785ae7aa278af58ba", "test_configuration_management.py": "10f0afd702da210d232292aecaf5399c7886376e415fa40e1b514e55bf06bdf7", "worker.py": "70cb6ca3a6bcac6a98aa1f44719c6903e702d7244f73953440df183cb13edae4", "your_podcast_processor.py": "cca8d6a14b0903690d6892b0f776bfe0d13495a282f0a13e2795514f2181074f"}, "lifecycle": "archived", "observed_default_branch_sha": "14e497c804befe30edc6cc11a9eec66662b66968", "origin_repository": "Khamel83/Atlas_OLD", "prompt_sha256": "78bed6b4dbf1bc5e56e25c4ebea8a4427ec67b90dae7acb91bb4d5935996a6d9", "repository": "Khamel83/Atlas_OLD", "repository_id": "R_kgDOPPHmig", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T11:42:46+00:00", "source_sha": "1b814eff7b9ef0228dd73116149bbc4ffabe14ed", "source_status": "dirty_inputs", "visibility": "public"}
-->
