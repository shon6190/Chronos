# Project Chronos — Claude Code Guide

## What This Is
A durable, AI-powered requirement tracking system that ingests multi-channel communications (Google Meet, WhatsApp voice notes, Gmail), transcribes/diarizes them, extracts structured requirements via LLM agents, detects scope drift, and presents everything through a chronological timeline UI.

## Architecture (5 Phases)

| Phase | Name | Stack |
|-------|------|-------|
| 1 | Foundation | PostgreSQL 16 + pgvector, Temporal.io, Redis, FastAPI — Docker Compose |
| 2 | Ingestion | Temporal workflows for Recall.ai (Meet), Twilio (WhatsApp), Gmail Pub/Sub |
| 3 | Transcription | FFmpeg → Whisper large-v3 / Deepgram Nova-3 + Pyannote diarization |
| 4 | Intelligence | Claude Sonnet Extractor + Verifier agents, pgvector RAG, drift detection |
| 5 | Timeline UI | Next.js 14, WaveSurfer.js, react-virtual, TanStack Query |

## Key Constraints (Never Violate)

- **Temporal.io is mandatory** for all artifact processing pipelines — no Celery/RQ
- **Every requirement must have** `source_artifact_id`, `source_ts_start`, `source_ts_end` — requirements without source linkage must not be persisted
- **Ingest schema is append-only** — never delete or overwrite records after initial write
- **All LLM calls must use structured JSON output** — no free-text responses in automated pipelines
- **Audio stored in S3/MinIO** (never as DB blobs), served via presigned URLs (15 min expiry)
- **No secrets in source code** — all credentials via environment variables

## Database Schema

Three isolated schemas in PostgreSQL:
- `ingest` — raw artifacts (append-only): `raw_emails`, `audio_artifacts`, `meeting_transcripts`
- `core` — structured data: `requirements` (versioned, self-referential `parent_id`), `speaker_profiles`, `project_state`, `drift_alerts`
- `vector` — embeddings: `embeddings` table with `vector(1536)` HNSW index (m=16, ef_construction=64)

## LLM Usage

| Model | Role | Temp |
|-------|------|------|
| Claude Sonnet | Extractor Agent (RAG + requirement extraction) | 0.2 |
| Claude Sonnet | Verifier Agent (conflict detection) | 0.0 |
| Claude Haiku 3.5 | Email classifier (3 categories) | 0.0 |
| OpenAI text-embedding-3-small | Embeddings (1536d) | — |

Extractor output schema: `{requirements: [{title, body, action, confidence, source_ts_start, source_ts_end}]}`
Verifier output schema: `{verdict: "approved"|"flagged", conflicts: [{description, severity}]}`

## Transcription

- Default backend: **Deepgram Nova-3** (set via `TRANSCRIPTION_ENGINE=deepgram`)
- Alternative: **Whisper large-v3** (requires GPU, ~10GB VRAM; use `medium` for CPU dev)
- Audio normalised to **16 kHz mono WAV** via FFmpeg before transcription
- Word-level timestamps required for every transcription (JSONB array)
- Speaker diarization: Deepgram native or Pyannote speaker-diarization-3.1
- Chunking: ~300 tokens, 50-token overlap, never span speaker turns

## Key API Endpoints

- `GET /timeline` — paginated chronological feed (filter: channel, speaker_id, from_ts, to_ts)
- `GET /requirements/{id}` — full requirement with version history + drift alerts
- `GET /requirements/{id}/clip` — presigned S3 URL for ±2s audio clip
- `GET /search?q=` — semantic search via pgvector cosine similarity
- `GET /review/queue` — human review queue (flagged requirements)
- `GET /drift-alerts` — drift alerts feed

## Drift Detection

Drift score = `1.0 - cosine_similarity(artifact_embedding, mean_baseline_embedding)`
- Informational: score < 0.2
- Warning: 0.2 ≤ score < 0.4
- Critical: score ≥ 0.4 (triggers notification)

Baseline established after 30 days of operation or manual trigger.

## Tech Stack Versions

- Python 3.11+, Node.js 20 LTS
- FastAPI 0.111+, SQLAlchemy 2.x (async), Alembic 1.x
- temporalio Python SDK 1.x
- anthropic SDK 0.x, openai SDK 1.x
- Next.js 14 (App Router), WaveSurfer.js 7.x, @tanstack/react-query 5.x
- PostgreSQL 16+, pgvector 0.7+

## Environment Variables

See Appendix A in `Project_Chronos_SRS.docx` for full list. Key vars:
`DATABASE_URL`, `TEMPORAL_HOST`, `REDIS_URL`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`,
`RECALL_API_KEY`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `GMAIL_SA_CREDENTIALS`,
`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET`, `S3_ENDPOINT_URL` (MinIO for dev),
`TRANSCRIPTION_ENGINE`, `DEEPGRAM_API_KEY`, `WHISPER_MODEL`, `HUGGINGFACE_TOKEN`, `JWT_SECRET`

## Security Rules

- Webhook authentication required for all incoming webhooks (Recall.ai, Twilio, Gmail) — invalid → HTTP 403
- All API endpoints except `/health` and webhook receivers require bearer token auth — unauth → HTTP 401
- S3/MinIO objects must not be publicly accessible
