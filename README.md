# intotheopen 

An AI-native content performance operating system built for marketing agencies. This repository contains the entire monolithic architecture, including the automated ingestion pipelines, multi-agent evaluation engines, and the Next.js execution workspace.

##  Tech Stack & Architecture

The application is built as a self-hosted monolith optimized for high-performance and low infrastructure overhead:
- **Frontend:** Next.js (TypeScript) & Tailwind CSS (Exported standalone from Lovable)
- **Backend API:** FastAPI (Python) using asynchronous routing
- **Orchestration:** PydanticAI / LangGraph multi-agent parallel workflows
- **Database:** PostgreSQL with `pgvector` extension (768-dimensional embeddings)
- **Proxy & Server:** Nginx acting as a reverse proxy and SSL termination layer
- **Infrastructure:** AWS EC2 (`t3.large`) with an attached persistent EBS volume

---

## 🛠️ Getting Started (Local Development)

### Prerequisites
Ensure you have the following installed on your machine:
- [Docker & Docker Compose](https://www.docker.com/products/docker-desktop/)
- Python 3.11+ (for local script testing)
- Node.js 20+ (optional, if running frontend outside Docker)

### 1. Clone the Repository
```bash
git clone [https://github.com/your-org-name/intotheopen.git](https://github.com/your-org-name/intotheopen.git)
cd intotheopen
```

### 2. Configure Environment Variables
Create a `.env` file in the root directory. Copy the values below and replace placeholders with your credentials:

```env
# Database Configuration
POSTGRES_USER=cto_admin
POSTGRES_PASSWORD=your_secure_password_here
POSTGRES_DB=intotheopen_baseline
DATABASE_URL=postgresql://cto_admin:your_secure_password_here@postgres:5432/intotheopen_baseline

# LLM Keys
OPENAI_API_KEY=sk-proj-...
REPLICATE_API_TOKEN=r8_...

# Environment Settings
ENV=development
```

### 3. Spin Up the Stack
Run the following single command to build and launch the database, backend, and frontend containers simultaneously:

```bash
docker compose up --build -d
```

Once execution completes, the services will be available at:
-  **Frontend Studio:** `http://localhost`
-  **FastAPI Interactive Docs:** `http://localhost/api/docs`
-  **PostgreSQL:** `localhost:5432`

---

##  Git & Branching Workflow

To maintain a clean tracking history, direct pushes to `main` are disabled via branch protection rules. All changes must go through a Pull Request.

### Branch Naming Conventions
- **New Features:** `feature/t[Task_ID]-short-description` (e.g., `feature/t1.4-postgres-persistence`)
- **Bug Fixes:** `fix/t[Task_ID]-short-description` (e.g., `fix/t2.1-nginx-cors-error`)
- **Infrastructure:** `infra/short-description` (e.g., `infra/ec2-swap-space`)

### How to Propose Changes
1. Branch off `main` using the conventions above.
2. Commit your code in logical increments.
3. Open a Pull Request (the default PR template will auto-populate).
4. Request review from the Tech Lead / CTO.
5. Merge after receiving 1 approval and confirming local builds pass cleanly.

---

##  Database Backups & Data Lake Sync

A nightly cron job handles data persistence by backing up the PostgreSQL instance and streaming raw database snapshots straight to our AWS S3 Data Lake bucket (`s3://intotheopen-data-lake/db-snapshots`).

To manually trigger a snapshot outside the automated cron sequence, run:

```bash
docker exec -t intotheopen-db pg_dumpall -U cto_admin | gzip > ./backups/manual_snapshot_$(date +%Y%m%d).sql.gz
```
