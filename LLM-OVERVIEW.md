<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=8ea0eec084315672cb85d50f96de8316a0443e6eac2c64b966d037a4ca689ff0 managed=bd46ba75c650dc44742c07ba9e5629146c13d59b36330b0dc52fd2bc1ed0f47c -->
# LLM-OVERVIEW — Atlas_OLD
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas (`Atlas_OLD`) is a personal knowledge management, content aggregation, and cognitive amplification system. It captures, transcribes, validates, indexes, and provides AI-driven synthesis over user-consumed media—primarily focused on high-priority podcast transcripts, web articles, YouTube videos, emails, and voice memos. The codebase spans an automated RSS/web scraping engine, multi-channel capture interfaces (Siri Shortcuts, Velja, Telegram, browser extensions, bookmarklets), cognitive NLP analysis modules powered by LLMs via OpenRouter, operational monitoring, and an event-driven architectural redesign (`atlas_v2`).

## Machine & Host Ownership
- **Local Development / macOS Host**: Primary workstation environment (`/Volumes/2TB_SSD/GitHub/Atlas_OLD`), macOS-specific tools (Velja capture, Apple Shortcuts compilation, Safari extension builds).
- **Dedicated Mac Mini**: Hardware offload node for audio transcription using local Whisper models and FFmpeg audio processing via an SSH task queue.
- **Oracle Cloud Infrastructure (OCI) ARM VM**: Remote production deployment host running Ubuntu (Always-Free tier) hosting `atlas.khamel.com`, Nginx reverse proxy with Let's Encrypt SSL, Caddy, systemd background services, and Docker containers.
- **Storage Subsystems**: Primary persistence via SQLite (`data/atlas.db`, configured centrally via `helpers.database_config`) and Postgres/OCI Object Storage for backup archives.

## What is actually built
- **Podcast Sourcing & Harvesting Engine**:
  - `atlas_manager.py` and `single_episode_processor.py`: Continuous background ingestion engine handling RSS feed polling (190+ to 374 feeds) and transcript extraction.
  - `modules.podcasts.cli`: Command-line tool for registering feeds, harvesting episodes, and resolving transcript URLs.
  - Site-specific extraction rules with strict character-count quality gating (>10,000 characters for valid transcripts).
- **Ingestion Pipelines**:
  - `url_ingestion_service.py` & `velja_integration.py`: Universal link capture queue (`ingestion_queue`) routing docs, media, and podcasts.
  - `archon-telegram-ingest/telegram_webhook.py`: FastAPI webhook service (port 8081) forwarding URLs from Telegram to Atlas ingest.
  - `apple_shortcuts/`: Siri Shortcut management (`SiriShortcutManager`) generating `.shortcut` and `.json` definitions for voice capture and notes.
  - `browser_extension/` & `browser_bookmarklet/`: Web capture extensions (Chrome, Firefox, Safari) and a standalone JavaScript bookmarklet.
  - Gmail IMAP/push notification pipeline extracting URLs and attachments.
- **Media & Ad Processing (PODEMOS)**:
  - Ad detection and removal pipeline for podcast audio using FFmpeg and remote Whisper transcription on Mac Mini, outputting private ad-free RSS feeds.
  - YouTube processing pipeline monitoring subscriptions and extracting transcripts via the YouTube Data API v3 and `youtube-transcript-api`.
- **Cognitive Amplification & API Services**:
  - FastAPI web backend (`api/`, port 8000 / 7444) providing full-text search, semantic indexing, and mobile/desktop web interfaces.
  - Six core cognitive modules: Proactive Content Surfacer, Temporal Relationship Engine, Socratic Question Generator, Spaced Repetition / Active Recall, Pattern Detection, and Content Recommendations (standardized on Gemini 2.5 Flash Lite via OpenRouter).
- **Monitoring, Security & Infrastructure**:
  - `monitoring_service.py`: FastAPI and WebSocket monitoring service (port 7445) serving live system metrics and Prometheus endpoints.
  - `enhanced_monitor_atlas_fixed.sh`: Watchdog and auto-restart process supervisor.
  - `auth/`: Nginx basic auth, reverse proxy configuration, and Flask-Login session management.
  - `backup/`: Automated database dump, OCI Object Storage sync, local rsync, and disaster recovery scripts.
  - `devops/`: Git-based deployment, environment synchronization, and emergency restart tooling.
  - `atlas_v2/`: Dockerized, event-driven redesign of the pipeline centered on webhook ingestion, strict unique ID naming, and data migration.

## Canonical entry points
- **Background Orchestrators & Supervisors**:
  - `./enhanced_monitor_atlas_fixed.sh`: Continuous process monitor and supervisor with auto-restart.
  - `./start_atlas.sh` / `atlas_manager.py`: Main ingestion and queue processing engine.
  - `atlas_service_manager.py`: Service manager supporting `--dev` and status checks.
- **Web Services & APIs**:
  - `./start_api.sh` / `api/`: Main FastAPI backend (port 8000).
  - `./start_monitoring.sh` / `monitoring_service.py`: Real-time monitoring dashboard (port 7445, endpoint `/monitoring/`).
  - `archon-telegram-ingest/telegram_webhook.py`: Telegram webhook capture endpoint (port 8081).
  - `atlas_v2/main.py` (`atlas_v2/docker-compose.yml`): Event-driven v2 service.
- **CLI Utilities**:
  - `python3 -m modules.podcasts.cli`: CLI for podcast feed initialization, episode discovery, and transcript fetching.
  - `python3 url_ingestion_service.py`: URL classification, manual ingestion, and queue processing.
  - `python3 velja_integration.py`: Velja link discovery and monitoring CLI.
  - `python3 atlas_status.py` / `python3 atlas_status.py --detailed`: System diagnostic and health check.
  - `./run.py`: OOS interactive environment setup and tool runner.
  - `./build_extensions.sh`: Browser extension build automation.
  - `./install_shortcuts.sh`: Apple Shortcuts packaging and installation script.
  - `backup/database_backup.py` & `backup/restore_system.py`: Backup execution and system restore entry points.
<!-- janitor:end:overview -->
