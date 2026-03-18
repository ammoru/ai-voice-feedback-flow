# VoiceCoach AI — Technical Architecture Blueprint
> Voice-Assisted Speech Training Platform | Design & Engineering Reference Document  

---

## 1. Executive Summary

VoiceCoach AI is a web-based speech-training platform where an AI assistant guides a user through a **2–5 minute spoken exercise**, captures audio, transcribes speech in real time, and delivers structured feedback across six dimensions:

| Dimension | What it measures |
|-----------|-----------------|
| **Fluency** | Filler words, pauses, speaking pace (WPM) |
| **Tonality** | Pitch variation, energy level, sentiment |
| **Accuracy** | Keyword coverage vs. expected topic |
| **Grammar** | Grammatical errors and corrections |
| **Flow** | Smoothness of idea transitions |
| **Structure** | Intro → Body → Conclusion organisation |

All session data is persisted for longitudinal analysis and personalised improvement paths.

---

## 2. System Architecture

### Three-Tier Architecture

```
┌─────────────────────────────────────────────────────┐
│                  PRESENTATION LAYER                  │
│         React / Next.js SPA (Browser)                │
│  Mic Capture · Live Transcript · Feedback Dashboard  │
└──────────────────────┬──────────────────────────────┘
                       │ WebSocket + REST (TLS 1.3)
┌──────────────────────▼──────────────────────────────┐
│               APPLICATION / API LAYER                │
│           Node.js 20 LTS + Express.js                │
│   STT Engine · Scoring Pipeline · LLM · Auth        │
└──────────┬───────────────────────┬──────────────────┘
           │                       │
┌──────────▼──────┐     ┌──────────▼──────────────────┐
│   DATA LAYER    │     │       STORAGE LAYER          │
│  PostgreSQL 16  │     │  AWS S3 / Cloudflare R2      │
│  Redis 7        │     │  Elasticsearch (feedback)    │
└─────────────────┘     └─────────────────────────────┘
```

### Session Data Flow (Step by Step)

1. **Browser** captures mic audio via WebRTC MediaRecorder API
2. **Audio chunks** streamed to backend via Socket.io WebSocket in real time
3. **STT Engine** (OpenAI Whisper API / Google STT) transcribes with word-level timestamps
4. **Scoring Pipeline** scores all six feedback dimensions
5. **LLM** (GPT-4o / Claude Sonnet) generates human-readable feedback
6. **Feedback** persisted to DB → returned to UI → saved to user profile

---

## 3. End-to-End Tech Stack

### Frontend

| Technology | Purpose |
|-----------|---------|
| React 18 + Next.js 14 | SPA, SSR, file-based routing |
| Tailwind CSS | Utility-first responsive styling |
| WebRTC MediaRecorder API | Browser-native mic capture |
| Socket.io-client | Real-time WebSocket connection to backend |
| Wavesurfer.js | Live audio waveform visualiser |
| Recharts / Chart.js | Feedback score charts and progress dashboard |
| Zustand / Redux Toolkit | Client-side state management |
| React Hook Form + Zod | Form handling and validation |

### Backend

| Technology | Purpose |
|-----------|---------|
| Node.js 20 LTS + Express.js | REST API server |
| Socket.io | WebSocket server for streaming audio chunks |
| Multer | Audio file upload handling |
| BullMQ + Redis | Async job queue for heavy processing |
| Prisma ORM | Database access layer for PostgreSQL |
| Zod | Schema validation for LLM output |
| jsonwebtoken + bcrypt | Auth tokens and password hashing |
| Axios | Calling external APIs (STT, LLM, LanguageTool) |

### AI / Speech Services

| Service | Purpose |
|---------|---------|
| OpenAI Whisper API | Speech-to-text with word-level timestamps |
| Google Cloud Speech-to-Text | Alternative STT option |
| OpenAI GPT-4o / Anthropic Claude API | Feedback generation |
| LanguageTool REST API | Grammar checking (no Python dependency) |

### Data & Storage

| Technology | Purpose |
|-----------|---------|
| PostgreSQL 16 | Users, sessions, transcripts, feedback scores |
| Redis 7 | Caching, BullMQ queue, session state |
| AWS S3 / Cloudflare R2 | Raw audio file storage (encrypted) |
| Elasticsearch 8 | Search across past feedback sessions |

### Auth, DevOps & Monitoring

| Technology | Purpose |
|-----------|---------|
| Auth0 / Supabase Auth | OAuth2, Google/GitHub login, JWT |
| Docker + Docker Compose | Containerisation and local dev |
| GitHub Actions | CI/CD pipeline |
| Winston / Pino | Node.js structured logging |
| Sentry | Error tracking (Node + React SDKs) |
| Prometheus + Grafana | Metrics and dashboards |

---

## 4. Backend & Core Engine Logic

### Speech Processing Pipeline

```
Raw Audio (16 kHz mono WAV)
        │
        ▼
  OpenAI Whisper API / Google STT
  (word-level timestamps)
        │
        ▼
  Prosody Extractor (Node.js audio processing)
  → pitch contour, RMS energy, WPM
        │
        ▼
  Scoring Engine (Node.js)
  → 6-dimension scores (0–10)
        │
        ▼
  LLM Feedback Generator (GPT-4o / Claude)
  → JSON { scores, feedback, tips }
        │
        ▼
  Zod Schema Validation → PostgreSQL (via Prisma)
```

### NLP Scoring Logic

- **Fluency** — filler-word ratio, pause density, WPM deviation from ideal range
- **Tonality** — pitch variance analysis, sentiment alignment
- **Accuracy** — keyword matching between transcript and prompt using cosine similarity
- **Grammar** — LanguageTool REST API + LLM correction pass
- **Flow** — topic transition detection via sentence embeddings
- **Structure** — LLM paragraph coherence scoring (intro/body/conclusion detection)

### Asynchronous Task Design

Heavy processing is off-loaded to **BullMQ workers** backed by Redis:

```
Client → POST /session/start
       → Socket.io (stream audio chunks)
       → POST /session/end
              │
              └── BullMQ Job queued
                      │
                      ├── STT transcription
                      ├── Scoring pipeline
                      └── LLM feedback call
                              │
                              ▼
                   Client polls GET /session/{id}/status
                   Socket.io push when report is ready
```

---

## 5. Security & Compliance

### Authentication & Authorization
- JWT tokens with **15-minute expiry** + refresh token rotation
- OAuth2 social login (Google, Microsoft) via Auth0 / Supabase

### Data Encryption
- **In transit:** TLS 1.3 enforced on all connections
- **At rest:** AES-256 encryption for S3/R2 audio files
- **Database:** Column-level encryption for PII fields in PostgreSQL

### API Security
- Rate limiting: 100 requests/min per user via Redis
- Input sanitisation on all endpoints
- OWASP Top-10 mitigations applied
- CORS policy restricted to known frontend origins