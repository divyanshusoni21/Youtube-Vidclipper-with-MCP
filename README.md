# 🎬 YT-Vidclipper

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen.svg)](https://yt-vidclipper-fe.vercel.app/)
[![Backend Repo](https://img.shields.io/badge/Backend-Repository-blue.svg)](https://github.com/divyanshusoni21/Yt-Vidclipper-be)
[![MCP Repo](https://img.shields.io/badge/MCP-Repository-8A2BE2.svg)](https://github.com/divyanshusoni21/yt-vidclipper-mcp)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![Celery](https://img.shields.io/badge/Celery-Distributed_Tasks-37814A.svg?logo=celery&logoColor=white)](https://docs.celeryq.dev/)

> **Quickly generate, edit, and download short clips from any public YouTube video.**

<img width="2532" height="1284" alt="image" src="https://github.com/user-attachments/assets/6380ee4c-a262-40c5-a9a0-04ee7495bfaa" />

---

## 🚀 Overview
**YT-Vidclipper** is a full-stack web application that extracts targeted video clips (10s to 5 minutes) from YouTube videos using just the URL. 

Users provide a YouTube link, set custom start and end timestamps, and click "Get Clips". The system streams and trims the clip server-side, returning a downloadable MP4 file with multi-resolution support (720p / 480p). It also features a built-in video speed editor (0.25x to 4.0x) to adjust playback speed for generated clips or uploaded local videos.

---

## 💡 The Problem It Solves (Business Case)
Consuming long-form YouTube content often yields insightful moments worth sharing on platforms like Instagram, X (Twitter), and WhatsApp. However:
1. **Low Engagement with Links:** Sharing timestamped YouTube links results in very low engagement because users rarely leave their active feed to open an external app.
2. **Storage & Bandwidth Overhead:** Downloading an entire 2-hour 1080p video (~2 GB+) locally just to cut a 30-second snippet using desktop software is time-consuming and wastes storage.

**The Solution:** YT-Vidclipper automates this workflow into a cloud-based video extraction pipeline that saves users local storage and editing time.

---

## 🛠️ Tech Stack

### Frontend
*   **Framework:** React 19, Vite
*   **Styling:** Tailwind CSS 4
*   **Routing & State:** React Router DOM, Native Fetch API (Dynamic smart polling & state persistence)
*   **Deployment:** Vercel

### Backend & Video Processing (Core Focus)
*   **Framework:** Django / Django REST Framework
*   **Distributed Task Queue:** Celery, Redis
*   **Video Processing:** FFmpeg, yt-dlp
*   **Database:** PostgreSQL
*   **Containerization & DevOps:** Docker, Docker Compose
*   **Deployment:** DigitalOcean

---

## ⚙️ Under the Hood (System Architecture)
*Note: As a backend-focused engineer, my primary focus for this project was building a scalable, reliable data pipeline and video processing architecture.*

```
 ┌─────────────────┐       HTTP / REST API        ┌──────────────────┐
 │  React Frontend │ ───────────────────────────> │  Django Web App  │
 │ (Smart Polling) │ <─────────────────────────── │   (API Server)   │
 └─────────────────┘      Real-Time Status        └────────┬─────────┘
                                                           │ Dispatches Tasks
                                                           ▼
                                                  ┌──────────────────┐
                                                  │   Redis Broker   │
                                                  └────┬────────┬────┘
                                                       │        │
                                        Queue: 'video' │        │ Queue: 'default'
                                                       ▼        ▼
                                    ┌──────────────────────┐  ┌─────────────────────────┐
                                    │     Video Worker     │  │ Default + Beat Worker   │
                                    │ (Dedicated CPU/RAM)  │  │ (Lightweight I/O & Cron)│
                                    ├──────────────────────┤  ├─────────────────────────┤
                                    │ • YouTube stream cut │  │ • Email delivery (Brevo)│
                                    │ • FFmpeg speed edits │  │ • Cancelled folder wipe │
                                    │ • Resolution scale   │  │ • Periodic file cleanup │
                                    └──────────────────────┘  └─────────────────────────┘
```

### 1. Stream Extraction & Fast Clipping
*   **Targeted Extraction:** Connects directly to YouTube video streams to extract only the requested timeframe without downloading entire multi-gigabyte video files to disk.
*   **Input Sanitization:** Strictly validates URLs and timestamps to guard against malicious inputs or invalid requests.
*   **Server-Side Media Manipulation:** Utilizes FFmpeg for clipping, quality scaling, and audio-video synchronized playback speed adjustments.

### 2. Distributed Asynchronous Processing (Celery + Redis)
Video processing is CPU- and memory-intensive, while email notifications and cleanups are lightweight network/disk operations. To prevent video jobs from freezing the web server, all background operations run through Celery:
*   **Queue & Pool Isolation:** Heavy video jobs run on an isolated `video` queue with restricted worker concurrency so FFmpeg does not starve host CPU cores. Network tasks (e.g., Brevo email delivery) run on a lightweight `default` queue.
*   **Worker Lifecycle & Memory Protection:** Restricts task prefetching (`prefetch-multiplier=1`) to prevent workers from hoarding long video jobs, and automatically recycles worker processes after completing tasks to eliminate native C/FFmpeg memory leaks.
*   **Reliability & Crash Recovery:** Uses late task acknowledgments (`acks_late=True`) so abruptly terminated tasks are safely re-queued, paired with Redis-backed crash counters to defend against poison-pill loops.
*   **Automated Storage Maintenance:** Celery Beat periodically cleans up generated video clips and temporary files older than the retention window (12 hours).

👉 *For the complete low-level breakdown of worker CLI flags, process recycling thresholds, and crash recovery mechanics, see the [Backend Celery Deep Dive](https://github.com/divyanshusoni21/Yt-Vidclipper-be#background-task-architecture--celery-deep-dive).*

### 3. Containerized Microservices (Docker & Compose)
The entire backend stack is containerized for seamless local development and reliable production deployments:
*   **Multi-Container Environment:** Orchestrates 5 coordinated services: the Django API server, Celery video worker, Celery default worker (with embedded Beat scheduler), Redis message broker, and PostgreSQL database.
*   **Isolated Environments:** Eliminates host dependency mismatches (e.g., system-level FFmpeg and Deno runtime versions).
*   **Data Persistence:** Uses Docker volumes for persistent database records and Redis cache states across container restarts.

---

## 🔌 MCP Server (AI Assistant Integration)
YT-Vidclipper includes a standalone local [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server (`yt-vidclipper-mcp`) so AI assistants like Claude Desktop, Cursor, and Antigravity can clip YouTube videos, poll or cancel jobs and download MP4 files directly to your machine.

## 🤖 AI Integration & Development Strategy
To bring this full-stack product to life quickly and efficiently:
*   **R&D and Problem Solving:** Leveraged **Gemini** to brainstorm architectural approaches for stream extraction, handling YouTube streaming constraints, and designing fault-tolerant background queue structures.
*   **Frontend Generation & Polish:** As my primary expertise is in **Backend Engineering (Python / Django / Distributed Systems)**, I utilized **Antigravity** to scaffold and iterate on the React frontend based on my API contracts and smart polling flow. This allowed me to focus 100% of my time on building a resilient, production-ready distributed backend pipeline.
