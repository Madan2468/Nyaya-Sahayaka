# Nyaya Sahayaka — Multilingual Agentic Government Scheme & Preliminary Legal Assistant

**Nyaya Sahayaka** is a full-stack, multilingual, agentic Retrieval-Augmented Generation (RAG) platform designed to help Indian citizens discover eligible Central and State government welfare schemes, understand preliminary statutory rights under **IPC/BNS** and **CrPC/BNSS**, and draft legal documents (FIRs, RTI applications, legal notices).

- **Live AWS Deployment:** [https://d1n5r7xrrs5qsl.cloudfront.net](https://d1n5r7xrrs5qsl.cloudfront.net)
  - Chat Interface: `/chat`
  - API Health Check: `/health`
  - Interactive API Docs (Swagger): `/docs`

---

## System Architecture

### 1. Multi-Agent AI Backend (`legal-agent-ai/`)
Built with **Python 3.12**, **FastAPI**, and **LangGraph** (`agents/graph.py`):
- **Input & Output Guardrails (`agents/guardrails.py`)**: PII masking (Aadhaar, phone numbers, emails), prompt-injection filtering, language enforcement (`en`, `hi`, `bn`, `ta`, `te`, `or`), and mandatory non-legal-advice disclaimer injection.
- **Supervisor Router (`agents/supervisor.py`)**: Intent classification (`scheme` | `legal` | `document` | `general`), jurisdiction routing (`central` | `state` | `cross_jurisdiction`), conversational anaphora resolution, and multi-turn slot tracking.
- **Context Sufficiency Engine (`agents/context_manager.py`)**: Tracks demographic variables (`USER_CONFIRMED`, `INFERRED`, `UNKNOWN`) and triggers structured clarification before guessing eligibility.
- **Specialist Agents**:
  - `central_scheme_agent.py`, `state_scheme_agent.py`, `scheme_agent.py` (with typed tools in `agents/tools/scheme_tools.py`)
  - `ipc_agent.py` backed by dual-code statutory database `services/legal_db.py` (IPC 1860 $\leftrightarrow$ BNS 2023, CrPC 1973 $\leftrightarrow$ BNSS 2023, IT Act, PWDVA)
  - `doc_agent.py` (FIR, RTI, Legal Notice drafting)
  - `general_agent_node` in `agents/graph.py` (greetings & conversational memory)
- **Verification & Trust Layer**:
  - `eligibility_engine.py`: Criterion-level evaluation (`SATISFIED` / `FAILED` / `UNKNOWN`), "Why Not Eligible" diagnostics, and alternative scheme recovery.
  - `trust_engine.py`: Multi-signal Trust Score calculation with `HIGH` / `MEDIUM` / `LOW` confidence gating.
  - `evidence_validator.py`: Provenance metadata packaging & post-generation numeric/citation audit.
  - `reflection.py`: Closed-loop LLM verification ($T=0.0$) checking drafts against retrieved context.

### 2. Storage, Embeddings & Caching (`legal-agent-ai/services/`)
- **Vector Search (`qdrant_service.py`)**: Qdrant with HuggingFace `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384-dim embeddings) and payload-filtered hybrid search; gracefully falls back across Qdrant Cloud $\rightarrow$ local Docker Qdrant $\rightarrow$ embedded storage.
- **Cache & Session Memory (`redis_service.py`)**: Redis-backed response caching, sliding-window multi-turn session history, and `slowapi` rate limiting (30 req/min).
- **LLM Inference (`agents/llm_config.py`)**: Google Gemini (`gemini-2.5-flash-lite`, `gemini-1.5-flash`).

### 3. Web Frontend (`legal-agent-web/`)
- **Framework**: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Framer Motion.
- **Auth & Persistence**: Clerk (`@clerk/nextjs`) + Convex (`convex`).
- **Voice & Accessibility**: Hands-free Call Mode and Voice Dictation using browser `SpeechRecognition` and Web Speech Synthesis TTS across English, Hindi, Bengali, and Tamil.

---

## Datasets (`legal-agent-ai/data/`)

| Dataset / Knowledge Base | Details |
| :--- | :--- |
| `structured_schemes.csv` / `updated_data.csv` | 3,400+ Central and State welfare schemes across 28+ Indian States & UTs |
| `ipc_sections.csv` | 2,891 lines of Indian Penal Code & CrPC sections |
| `services/legal_db.py` | Curated statutory database mapping IPC $\leftrightarrow$ BNS (2023), CrPC $\leftrightarrow$ BNSS (2023), IT Act 2000, PWDVA 2005, and NI Act §138 |

---

## FastAPI Endpoints (`legal-agent-ai/main.py`)

| Method & Path | Purpose |
| :--- | :--- |
| `GET /health` | Service health status (`redis`, `qdrant`, `langgraph`) |
| `POST /api/chat` | Main multi-agent conversational query endpoint |
| `POST /api/generate-document` | Legal document generator (FIR, RTI, Legal Notice) |
| `POST /api/session/clear` | Clears Redis conversation history for a `chat_id` |
| `GET /api/redis/keys` | Lists cached responses and active session keys |
| `GET /api/redis/inspect/{key}` | Inspects stored JSON/history for a Redis key |

---

## AWS Production Deployment Architecture

Deployed in **`ap-southeast-2`** behind **Amazon CloudFront** (`https://d1n5r7xrrs5qsl.cloudfront.net`):
- **Amazon CloudFront**: Terminates HTTPS (`redirect-to-https`) and proxies both Next.js SSR (`/`) and FastAPI (`/api/*`, `/health`, `/docs`) over a single origin with caching disabled for dynamic endpoints.
- **Amazon EC2 (`m7i-flex.large`) + Nginx + Docker Compose**: Runs `redis-cache`, `qdrant-db`, `legal-agent-ai`, and `legal-agent-web`.
- **Security Hardening**:
  - No public SSH port `22`; instance management via **AWS Systems Manager (SSM)** (`NyayaSahayakaEC2Role`).
  - EC2 Security Group restricts inbound port `80` exclusively to CloudFront's origin-facing managed prefix list (`pl-b8a742d1`).
  - Secrets stored encrypted in **AWS SSM Parameter Store** (`/nyaya-shayaka/*`), **IMDSv2 enforced** (`HttpPutResponseHopLimit=2`), and **encrypted gp3 EBS** volume.

---

## Local Development Setup

### Option 1: Docker Compose (Recommended)
1. Create a `.env` file in `Code/` with your keys (`GEMINI_API_KEY`, `QDRANT_URL`, `QDRANT_API_KEY`, `NEXT_PUBLIC_CONVEX_URL`, `NEXT_PUBLIC_CONVEX_SITE_URL`, `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`).
2. Start all services:
   ```bash
   docker compose up -d --build
   ```
   - Frontend: `http://localhost:3000`
   - Backend API & Docs: `http://localhost:8000/docs`
   - RedisInsight GUI (via root `docker-compose.yml`): `http://localhost:5540`

### Option 2: Manual Local Setup

#### 1. AI Backend (`legal-agent-ai/`)
```bash
cd legal-agent-ai
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Configure legal-agent-ai/.env (GEMINI_API_KEY, QDRANT_URL, QDRANT_API_KEY, REDIS_URL)
# Optional: ingest datasets into Qdrant
python scripts/ingest_qdrant.py

# Start FastAPI server
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

#### 2. Web Frontend (`legal-agent-web/`)
```bash
cd legal-agent-web
npm install --legacy-peer-deps

# Configure legal-agent-web/.env.local:
# NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=...
# CLERK_SECRET_KEY=...
# CONVEX_DEPLOYMENT=...
# NEXT_PUBLIC_CONVEX_URL=...
# NEXT_PUBLIC_CONVEX_SITE_URL=...
# NEXT_PUBLIC_API_URL=http://localhost:8000

npx convex dev   # in a separate terminal if syncing Convex schema
npm run dev
```

---

## Testing & Benchmarks

Run the conversational context and multi-turn unit tests:
```bash
PYTHONPATH=./legal-agent-ai ./legal-agent-ai/venv/bin/python3 -m unittest \
  legal-agent-ai/test_conversational_context.py \
  legal-agent-ai/test_followup_context.py \
  legal-agent-ai/test_multi_turn_and_legal.py -v
```

Run the RAG retrieval benchmark suite:
```bash
PYTHONPATH=./legal-agent-ai ./legal-agent-ai/venv/bin/python3 legal-agent-ai/benchmark_rag.py
```

---

## Additional Documentation
- [`NYAY_SAHAYAKA_REQUIREMENTS.md`](NYAY_SAHAYAKA_REQUIREMENTS.md) — Functional specifications & trust requirements
- [`NYAY_SAHAYAKA_PLAN.md`](NYAY_SAHAYAKA_PLAN.md) — Implementation checklist & milestone tracker
- [`NYAY_SAHAYAKA_ENGINEERING_LOG.md`](NYAY_SAHAYAKA_ENGINEERING_LOG.md) — Architecture decisions & RAG benchmark metrics
- [`RESEARCH_PAPER_ANALYSIS.md`](RESEARCH_PAPER_ANALYSIS.md) — Structured academic research synthesis
