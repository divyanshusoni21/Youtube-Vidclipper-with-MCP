# 🎬 YT-Vidclipper

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen.svg)](https://yt-vidclipper-fe.vercel.app/)
[![Backend Repo](https://img.shields.io/badge/Backend-Repository-blue.svg)](https://github.com/divyanshusoni21/Yt-Vidclipper-be)
[![MCP Repo](https://img.shields.io/badge/MCP-Repository-8A2BE2.svg)](https://github.com/divyanshusoni21/yt-vidclipper-mcp)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![Celery](https://img.shields.io/badge/Celery-Distributed_Tasks-37814A.svg?logo=celery&logoColor=white)](https://docs.celeryq.dev/)

> **Clip, speed edit, download, or share a YouTube video interval without downloading the full file.**

[![Watch YT-Vidclipper Demo](https://github.com/user-attachments/assets/dbff86c5-42b0-4744-8a96-e906f127457d)](https://player.mux.com/lxrwvLRgq4mb02nnja5l37Q93gAbljQwFuRtCqSDsgB00)
---

## 🚀 Overview
**YT-Vidclipper** is a full-stack web application and AI-agent-ready backend that extracts targeted segments (`5s` to `5 min`) from YouTube videos using the URL and timestamp range.

Instead of downloading multi-gigabyte source files, the backend fetches the stream manifest once and slices the requested interval concurrently into downloadable `720p` and `480p` MP4s with shareable playback links. It also includes an FFmpeg-powered speed editor (`0.25x` to `2.0x`) for generated clips, email delivery, and cooperative in-flight job cancellation.

---

## 🛠️ Tech Stack
### Backend & Video Processing
* **Framework:** Django, Django REST Framework
* **Distributed Task Queue:** Celery, Redis (Broker, Result Backend & Cache)
* **Video Processing:** FFmpeg, `yt-dlp`, Deno (`yt-dlp-ejs`)
* **Database:** PostgreSQL 16
* **MCP Integration:** Python `mcp` SDK (`stdio`), `httpx`, `uvx`
* **Containerization & CI/CD:** Docker, Docker Compose, GitHub Actions
* **Deployment:** Google Cloud VM (GCP)

---

## ⚙️ Under the Hood (System Architecture)

```text
 ┌─────────────────┐                              ┌───────────────────────────┐
 │  React Frontend │ ── HTTP REST + Polling ────> │      Django REST API      │
 └─────────────────┘                              │ (Gunicorn + IP Throttles) │
                                                  └─────────────┬─────────────┘
                                                                │   Tasks
                                                                ▼
                                                      ┌───────────────────┐
                                                      │   Redis Broker    │
                                                      └────┬─────────┬────┘
                                            Queue: 'video' │         │ Queue: 'default'
                                                           ▼         ▼
                                        ┌──────────────────────┐ ┌─────────────────────────┐
                                        │     Video Worker     │ │ Default + Beat Worker   │
                                        │  (Prefork, c=1,      │ │  (Threads, c=2, -B)     │
                                        │   Max 300MB/10 tasks)│ │                         │
                                        ├──────────────────────┤ ├─────────────────────────┤
                                        │ • 1x manifest fetch  │ │ • Email delivery (Brevo)│
                                        │ • Concurrent 720p/   │ │ • Cancelled dir cleanup │
                                        │   480p faststart cut │ │ • 6-hourly disk sweep   │
                                        │ • 0.25x–2x speed edit│ │   (12h file retention)  │
                                        └──────────────────────┘ └─────────────────────────┘
```

### 1. Concurrent Stream Slicing & Rate-Limited APIs
* **Single-Manifest Dual Extraction:** Fetches YouTube metadata once (with Deno for `yt-dlp-ejs` and rotating proxies), then pulls `720p` and `480p` `download_ranges` in parallel via `ThreadPoolExecutor` and remuxes with `-movflags +faststart`—avoiding full downloads and heavy re-encoding.
* **Playback Speed Editing:** Adjusts speed (`0.25x–2.0x`) on generated clips  using FFmpeg `setpts` and chained `atempo` audio filters.
* **IP Rate Limiting & Input Validation:** Protects compute and email endpoints with burst/hourly IP throttles (`2/min` & `10/hr` for clipping and speed edits; `4/min` & `15/hr` for emails), URL pattern checks, and `5s–5 min` clip duration enforcement.


### 2. Fault-Tolerant Celery Workers & Lifecycle Control
Heavy media jobs run on an isolated `video` queue (`prefork`, `-c 1`) so FFmpeg never starves lightweight I/O tasks running on the `default` queue (`threads`, `-c 2` + embedded Beat):
* **Memory & Fair-Queue Safeguards:** Uses `--prefetch-multiplier=1`, `--max-tasks-per-child=10`, and `--max-memory-per-child=300000` (~300 MB) to prevent job hoarding and native FFmpeg memory leaks.
* **Crash Recovery & Poison-Pill Protection:** Enables `acks_late=True` and `reject_on_worker_lost=True` to re-queue mid-crash jobs, paired with a Redis crash counter (`record_crash_attempt`) that aborts repeatedly crashing media instead of looping forever. Email tasks intentionally set `acks_late=False` to avoid duplicate sends.
* **Smart Retries & Timeouts:** Unwraps `yt-dlp` errors so permanent failures (`GeoRestrictedError`, `UnavailableVideoError`, `UnsupportedError`) fail fast while transient errors retry with exponential backoff + jitter; soft/hard limits (`3m`/`4m`) clean up partial folders before termination.
* **In-Flight Cancellation & Disk Retention:** Atomically marks jobs `CANCELLED`, revokes running tasks via `SIGTERM`, and runs a 30s delayed directory wipe once FFmpeg exits—complemented by a 6-hourly Celery Beat sweep removing clips, uploads, and orphaned directories older than `12 hours`.

👉 *For the complete low-level breakdown of worker CLI flags, process recycling thresholds, and crash recovery mechanics, see the [Backend Celery Deep Dive](https://github.com/divyanshusoni21/Yt-Vidclipper-be#background-task-architecture--celery-deep-dive).*

### 3. Containerized Stack & Automated CI/CD
* **5-Service Docker Compose Stack:** Orchestrates `web` (Django + Gunicorn), `celery_video`, `celery_default`, `redis` , and `db`  with persistent volumes and isolated FFmpeg/Deno dependencies.
* **GitHub Actions CI/CD:** Runs `manage.py check`, pending-migration checks, unit tests, and Docker image build verification on PRs, with automated SSH/Docker Compose deployment to a GCP VM on pushes to `main`.

---

## 🔌 MCP Server (AI Assistant Integration)
YT-Vidclipper includes a standalone local [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server (`yt-vidclipper-mcp`, runnable via `uvx`) so AI assistants like Claude Desktop, Cursor, and Antigravity can clip YouTube videos, monitor or cancel jobs, and download MP4 files straight to disk:
* **Tools & Limits Resource:** Exposes `create_clip`, `get_clip_status`, `download_clip`, and `cancel_request` over `stdio` via an async `httpx` client, alongside `yt-vidclipper://limits` so agents stay within rate caps.
* **In-Tool Polling & Progress Streaming:** `create_clip` polls job status internally every `3s` while emitting live MCP progress updates (`ctx.report_progress`) with a clean timeout fallback—eliminating `N` extra LLM round-trips.
* **Timestamp & Download Safety:** Normalizes `HH:MM:SS`, `MM:SS`, and integer-second inputs to prevent Django `TimeField` parsing errors and streams downloads in `64 KB` chunks with path-traversal-safe filename sanitization.

See [`yt-vidclipper-mcp/README.md`](yt-vidclipper-mcp/README.md) for client configuration and example prompts.
