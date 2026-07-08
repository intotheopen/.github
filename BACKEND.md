1. Backend Repository (intotheopen-backend)
```
intotheopen-backend/
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── app/
│   ├── __init__.py
│   ├── main.py                     # FastAPI app initialization, CORS, & routing setup
│   │
│   ├── api/                        # REST API Endpoints
│   │   ├── __init__.py
│   │   ├── deps.py                 # PostgreSQL session injection & auth guards
│   │   └── v1/
│   │       ├── evaluate.py         # Endpoint triggering the LangGraph agent loop
│   │       └── history.py          # Endpoint handling the pgvector RAG lookup
│   │
│   ├── core/                       # Global System Configuration
│   │   ├── config.py               # Pydantic BaseSettings (DB URL, API Keys)
│   │   ├── database.py             # SQLAlchemy/SQLModel connection pool management
│   │   └── security.py             # API key verification logic
│   │
│   ├── schemas/                    # Strict Pydantic Data Contracts
│   │   ├── __init__.py
│   │   ├── evaluation.py           # Schemas for diagnostic metrics & scores
│   │   └── payload.py              # Schemas for incoming text & image metadata
│   │
│   └── agents/                     # LangGraph / PydanticAI Multi-Agent System
│       ├── __init__.py
│       ├── state.py                # GraphState dictionary definition passed between agents
│       ├── orchestrator.py         # LangGraph Compile StateGraph routing engine
│       │
│       ├── retriever/              # RAG Vector Anchoring Step
│       │   ├── __init__.py
│       │   └── context_anchor.py   # Historical Context Retriever: Queries pgvector
│       │
│       ├── diagnostic/             # Text & Vision Critics
│       │   ├── __init__.py
│       │   ├── predictor.py        # Base Predictor Agent: Sets baseline score
│       │   ├── hook.py             # Hook & Scroll-Stop Agent: Evaluates first 150 chars
│       │   ├── seo.py              # SEO & Semantic Intent Agent
│       │   ├── clarity.py          # Cognitive Load & Clarity Agent
│       │   ├── tone.py             # Tone & Brand Voice Agent
│       │   ├── safety.py           # Brand Safety & Risk Agent
│       │   ├── originality.py      # Originality & Cliche Agent
│       │   ├── hierarchy.py        # Visual Hierarchy Agent (Qwen-VL)
│       │   └── ocr_alignment.py    # OCR & Asset Alignment Agent (Qwen-VL)
│       │
│       ├── personas/               # Synthetic Audiences
│       │   ├── __init__.py
│       │   ├── c_suite.py          # C-Suite / Enterprise Persona
│       │   ├── practitioner.py     # End-User / Practitioner Persona
│       │   └── peer.py             # Industry Peer / Competitor Persona
│       │
│       └── synthesis/              # Optimization Variant Generation
│           ├── __init__.py
│           ├── maximizer.py        # Algorithmic Maximizer Agent (High-CTR)
│           ├── counter.py          # Strategic Counter-Agent (Objection Handling)
│           └── purist.py           # Brand Purist Agent (Voice Compliance)
│
├── data_pipeline/                  # Offline Data Engineering Tasks
│   ├── bootstrap_db.py             # Normalization loader (Populates core Postgres tables)
│   ├── embedder.py                 # Vector Generation worker (Generates 768-dim embeddings)
│   ├── scraper_follower.py         # Follower Count Scraper Integration
│   └── recalibrate.py              # Dataset Benchmarking Recalibration logic
│
├── infra/                          # Production Deployment Configs
│   ├── nginx/
│   │   └── default.conf            # Reverse Proxy & SSL termination
│   ├── db/
│   │   └── init_pgvector.sql       # Provisioning script creating extensions & HNSW indexes
│   └── scripts/
│       └── s3_backup.sh            # Data Lake Synchronization script (pg_dumpall to S3)
│
├── docker-compose.yml              # Assembles Postgres, API, and Proxy on the EC2 instance
├── requirements.txt
├── .env.example
└── README.md
```

# intotheopen-backend 🧠

The core intelligence and unified database infrastructure for the **intotheopen** platform. This repository coordinates the FastAPI service, the PostgreSQL relational and vector store, and the multi-agent orchestration workflows.

## 🏗️ Tech Stack
- **API Framework:** FastAPI (Python 3.11+)
- **AI Orchestration:** LangGraph / PydanticAI
- **Database Architecture:** PostgreSQL 16 + `pgvector` (Unified relational + 768-dim embedding search)
- **Reverse Proxy / Guard:** Nginx 

---

## 🛠️ Getting Started (Local Development)

### 1. Environment Configuration
Create a `.env` file in the root directory:

```env
# Database Credentials (Points to the local container)
POSTGRES_USER=cto_admin
POSTGRES_PASSWORD=your_secure_password
POSTGRES_DB=intotheopen_baseline
DATABASE_URL=postgresql://cto_admin:your_secure_password@postgres:5432/intotheopen_baseline

# AI Provider Credentials
OPENAI_API_KEY=sk-proj-...
REPLICATE_API_TOKEN=r8_...
```

### 2. Launch Infrastructure
Execute the following single command to build the Python environment and provision the relational/vector database schemas:

```bash
docker compose up --build -d
```

- **Interactive API Documentation:** `http://localhost:8000/docs`
- **PostgreSQL Local Connection Port:** `localhost:5432`

---

## 🌿 Branch Naming & Workflow
- Direct pushes to `main` are restricted. All modifications require an approved Pull Request.
- **Features:** `feature/t[Task_ID]-short-slug`
- **Fixes:** `fix/t[Task_ID]-short-slug`

**How a single HTTP request travels through your unified EC2 instance, splitting into concurrent worker threads, and reassembling without blocking the main server thread:**
```
+-----------------------------+
                               |  User Clicks "Evaluate"     |
                               |  (Next.js Frontend UI)      |
                               +-----------------------------+
                                              │
                                              ▼
                               +-----------------------------+
                               |       FastAPI Server        |
                               |   (api/v1/evaluate.py)      |
                               +-----------------------------+
                                              │
                                              ▼
                               +-----------------------------+
                               |   LangGraph Orchestrator    |
                               |   (StateGraph initialized)  |
                               +-----------------------------+
                                              │
                                              ▼
                               +-----------------------------+
                               |     Predictor Agent         |
                               |  (Calculates Base Score)    |
                               +-----------------------------+
                                              │
        +-------------------------------------+-------------------------------------+
        │                                     │                                     │
   [ FAN-OUT: asyncio.gather() triggers all API calls concurrently ]                │
        │                                     │                                     │
        ▼                                     ▼                                     ▼
+----------------+                    +----------------+                    +----------------+
|  SEO Agent     |                    |  Tone Agent    |                    |  Hook Agent    | 
| (gpt-4o-mini)  |                    |   (gpt-4o)     |                    | (gpt-4o-mini)  |
| Wait: ~1.5s    |                    | Wait: ~2.5s    |                    | Wait: ~1.0s    |
+----------------+                    +----------------+                    +----------------+
        │                                     │                                     │
        │                                     │                                     │
        +-------------------------------------+-------------------------------------+
                                              │
   [ FAN-IN: Orchestrator waits for the slowest agent (~2.5s), then merges JSONs ]
                                              │
                                              ▼
                               +-----------------------------+
                               |     Synthesis Agents        |
                               | (Maximizer, Counter, Purist)|
                               |   Executes Concurrently     |
                               +-----------------------------+
                                              │
                                              ▼
                               +-----------------------------+
                               |    JSON Payload Returned    |
                               | (Or streamed via SSE to UI) |
                               +-----------------------------+
```
