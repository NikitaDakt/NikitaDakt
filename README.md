# Nikita Agrafenin

**AI / Backend / Fullstack Engineer** · Python, FastAPI, Go, TypeScript · Moscow (Remote, Full-Time) · English C1 · Telegram: [@pxpusk](https://t.me/pxpusk)

3+ years of commercial production development across backend APIs, Voice AI pipelines, RAG systems, and full-stack web products.

## Selected Production Work

- **Voice AI & Speech Analytics (B2B, Python / FastAPI / Deepgram / Whisper / WebRTC)**
  - Built a real-time sales call assistant (dual-channel manager/client audio, VAD) and post-call CRM sync; benchmarked STT + LLM pipelines to lift transcription coverage **82% → 99%** and cut processing cost by **38%**.
  - Scaled an offline retail speech-analytics platform (segmentation, diarization, LLM dialog QA, CI regression checks) from 1 pilot site to **3 B2B clients**.
- **CloseMe Voice SaaS (Go / PostgreSQL / Redis / Vue 3 / WebRTC)**
  - Built a WebRTC STT-LLM-TTS voice platform with an offline synthetic-dialog + LLM-as-a-Judge evaluation harness, layered Go backend (152 DB migrations, 61 endpoints, 391 tests), billing integration, and blue-green deploys.
- **rechka.ai — Call Analytics SaaS (Backend / AI, Python / FastAPI / Celery / ELK)**
  - Diagnosed and fixed **11–15% ELK log loss** caused by multiprocess file-rotation races; shipped end-to-end `context_id` call tracing, a multi-provider LLM Gateway, and CI security checks.
- **RAG & Agent Infrastructure (Python / FastAPI / PostgreSQL / MCP)**
  - Shipped a private RAG service (hybrid retrieval, reranking, Pydantic structured outputs) and a read-only PostgreSQL MCP server for natural-language sales analytics.
- **ProSoftLab (Fullstack, Go / Node.js / Vue 3 / PostgreSQL / Kafka)**
  - Improved geospatial item matching by **25%** and analytics dashboard load times by **30%** via PostgreSQL query tuning and Redis caching.

## Public Repositories

| Repository | Stack | Highlights |
|---|---|---|
| **[void-relay](https://github.com/NikitaDakt/void-relay)** | Vanilla ES Modules, Canvas 2D, Web Audio | Deterministic zero-DOM game engine, 810 Monte Carlo balance simulations, RU/EN localization · [Play Live](https://nikitadakt.github.io/void-relay/) · [Onepager](https://nikitadakt.github.io/void-relay/onepager.html) |
| **[neowise-triage-task](https://github.com/NikitaDakt/neowise-triage-task)** | Node.js HTTP, Vanilla JS, `node --test` | Strict input validation, hard 300 ms AI timeout, `manual_review` fallback, `AbortController` race-condition protection, 8 HTTP integration tests |

## Core Stack

- **Backend:** Python (`FastAPI`, `asyncio`, `Pydantic`, `SQLAlchemy`, `Celery`, `pytest`), Go (`chi`, `pgx`)
- **AI / Voice:** LLM APIs, RAG (hybrid search, reranking), LLM Evals, MCP, WebRTC, Deepgram, Whisper, ONNX
- **Frontend:** TypeScript, React, Next.js, Vue 3, Node.js
- **Data & Infra:** PostgreSQL, Redis, Kafka, Docker, Linux, ELK, GitHub Actions, CI/CD
