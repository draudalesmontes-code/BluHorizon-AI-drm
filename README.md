# BluHorizon AI

Full-stack agentic RAG application with a Flutter frontend, a Python FastAPI backend, Claude-powered chat, Tavily web search, Postgres/pgvector retrieval, and JWT-backed user accounts.

## What It Does

BluHorizon AI lets users register, log in, upload documents, index them into a user-scoped Postgres vector store, and chat with an agent that can combine Claude responses with document search, web search, and limited Python execution. The app is packaged with Docker Compose so the Postgres database, API, and Flutter web UI can run together.

> **Caveat:** `execute_python` is not a real sandbox: it runs `exec()` inside the API process with a trimmed builtins dict, which is not a security boundary (BH-12 fixes it).

## Main Branch Stack

| Layer | Technology |
| --- | --- |
| Frontend | Flutter, Dart, Material 3, login screen, `http`, `flutter_markdown`, `google_fonts`, `file_picker`, `shared_preferences`, `uuid` |
| Backend API | Python 3.11, FastAPI, Uvicorn, Pydantic, pydantic-settings |
| Auth | JWT bearer auth, `python-jose`, `passlib[bcrypt]`, `bcrypt`, `email-validator` |
| LLM | Anthropic Claude via `anthropic` SDK |
| Agent Tools | Tavily web search, `execute_python` (not sandboxed, see caveat above), RAG document search |
| RAG | HyDE query expansion, Sentence Transformers embeddings, pgvector similarity search, score-gap chunk filtering |
| Embeddings | `sentence-transformers` with `all-MiniLM-L6-v2` 384-dimensional vectors |
| Storage | PostgreSQL 16 with pgvector for users, documents, chunks, embeddings, conversations, and messages |
| File Ingestion | Plain text/code/data files, PDF via `pypdf`, DOCX via `python-docx`, XLSX via `openpyxl` |
| Deployment | Docker, Docker Compose, `pgvector/pgvector:pg16`, Nginx for the Flutter web build |
| Tests | `pytest`: 49 collected in `Backend/tests` (36 service, 13 RAG eval), plus a Flutter widget test scaffold |

The older SQLite/FAISS implementation lives under `Backend/services/legacy/` for reference only; it is not on the active request path.

## Branches

The README describes the current `main` branch, which is the Postgres-backed stack. In older checkouts, the same Postgres work may still appear as `postgres-migration`; treat that branch as the migration/pre-merge version of the current architecture.

| Branch | Purpose | Stack Notes |
| --- | --- | --- |
| `main` | Current full-stack RAG app | Flutter frontend, FastAPI backend, Claude/Tavily tools, Postgres/pgvector retrieval, JWT auth, password hashing, SQL migrations, and user-scoped data. |
| `postgres-migration` | Historical migration branch, if present | Contains the Postgres migration work before it is treated as main: pgvector Docker DB, schema/migrations, Postgres stores, auth, login UI, and RAG evaluation tests. |

If an older clone still has the Postgres implementation only on the migration branch, switch to it with:

```bash
git fetch origin
git switch --track origin/postgres-migration
```

Once that work is merged or fast-forwarded into `main`, use `main` as the source of truth.

The Postgres stack starts a `db` service, initializes SQL files from `Backend/database/`, and maps the Flutter web frontend to `http://localhost:3001`.

## Main Branch Runtime Architecture

`docker-compose.yml` is the main way to run the full stack.

```text
docker-compose.yml
|-- db: PostgreSQL 16 + pgvector, host port 55432 -> container 5432
|   |-- Backend/database/blu_schema.sql
|   `-- Backend/database/migrations/*.sql
|-- api: FastAPI on http://localhost:8000
|   |-- Dockerfile.api
|   `-- Backend/
|       |-- dependencies.py  # JWT bearer-token user dependency
|       |-- main.py
|       |-- routers/
|       |   |-- auth.py      # register/login endpoints
|       |   |-- chat.py      # direct Claude chat and chat history
|       |   |-- rag.py       # document upload, ingest, query, prompt generation, stats
|       |   `-- agents.py    # Claude tool-use agent loop
|       |-- services/
|       |   |-- claude_client.py
|       |   |-- embedding.py
|       |   |-- file_ingest.py
|       |   |-- jwt.py
|       |   |-- rag_pipeline.py
|       |   |-- postgres/
|       |   |   |-- auth_store.py
|       |   |   |-- document_store.py
|       |   |   |-- postgresDB.py
|       |   |   |-- postgres_store.py
|       |   |   `-- vector_store.py
|       |   `-- legacy/       # older SQLite/FAISS implementation, kept for reference
|       `-- tools/
|           |-- code_tool.py
|           |-- rag_tool.py
|           `-- search_tool.py
`-- frontend: Flutter web app served by Nginx on http://localhost:3001
    |-- frontend/Dockerfile
    `-- frontend/lib/
        |-- screens/login_screen.dart
        |-- screens/chat_screen.dart
        |-- screens/documents_drawer.dart
        |-- services/auth_store.dart
        |-- services/api_service.dart
        `-- models/message.dart
```

The Docker Compose API service copies and runs the `Backend/` directory. `Dockerfile.api` and `frontend/Dockerfile` are the active Dockerfiles for the composed stack. The top-level `Dockerfile` and `Dockerfile.flutter` are alternate or legacy build files.

## Data Flow

```text
Register/login
  -> password hash stored in Postgres
  -> JWT access token returned to Flutter
  -> protected API requests include Authorization: Bearer <token>

Document upload or text ingest
  -> authenticated user id from JWT
  -> file/text extraction
  -> token chunking with overlap
  -> Sentence Transformers embeddings
  -> document row in Postgres
  -> chunk text + vector(384) embedding in Postgres/pgvector

User question
  -> authenticated user id from JWT
  -> Claude generates a HyDE hypothetical answer
  -> HyDE answer is embedded
  -> pgvector similarity search retrieves candidate chunks for that user
  -> score-gap filtering chooses the strongest chunks
  -> Claude answers using the retrieved context
```

Agent chat uses the same document search path as a tool and can also call Tavily web search or `execute_python` when those toggles are enabled in the Flutter UI.

## Persistence

Runtime data is stored in Postgres. The Docker Compose `postgres_data` volume persists the database across container restarts.

| Table | Purpose |
| --- | --- |
| `users` | Registered accounts and password hashes |
| `documents` | User-owned uploaded document records |
| `chunks` | Parsed text chunks and `vector(384)` embeddings |
| `conversations` | User-owned chat sessions |
| `messages` | Conversation message history |

The compose file still mounts `./Backend/faiss_data` and sets `FAISS_INDEX_PATH` for the legacy code path, but the active RAG path stores and searches embeddings through Postgres/pgvector.

## API Surface

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Health check |
| `POST` | `/auth/register` | Create a user account |
| `POST` | `/auth/login` | Return a JWT bearer token |
| `POST` | `/chat/` | Direct Claude chat with optional persisted conversation history |
| `GET` | `/chat/history/{conversation_id}` | Fetch messages for one conversation |
| `GET` | `/chat/sessions` | List recent conversations for the current user |
| `DELETE` | `/chat/history/{conversation_id}` | Delete one conversation |
| `GET` | `/chat/models` | Return the configured Claude model |
| `POST` | `/rag/ingest` | Index raw text for the current user |
| `POST` | `/rag/upload` | Upload and index a supported file |
| `GET` | `/rag/documents` | List current user's uploaded/indexed documents |
| `POST` | `/rag/query` | Ask a question against current user's indexed documents |
| `GET` | `/rag/stats` | Return current user's vector stats |
| `POST` | `/rag/generate-prompt` | Generate a reusable system prompt for a use case |
| `POST` | `/agents/run` | Run the Claude tool-use agent loop |
| `GET` | `/agents/tools` | List available agent tools |

Except for `/` and `/auth/*`, application endpoints require an `Authorization: Bearer <token>` header.

## Environment Variables

Copy `.env.example` to `.env` at the project root and fill in real values:

```env
ANTHROPIC_API_KEY=replace_me
TAVILY_API_KEY=replace_me
POSTGRES_PASSWORD=local_dev_password

# For running the backend, tests, or evals on the host (Compose maps Postgres to 55432).
DATABASE_URL=postgresql://postgres:local_dev_password@127.0.0.1:55432/bluhorizon

# docker-compose maps this into DATABASE_URL for the API container.
DOCKER_DATABASE_URL=postgresql://postgres:local_dev_password@db:5432/bluhorizon

SECRET_KEY=replace_me_with_any_long_random_string
CLAUDE_MODEL=claude-haiku-4-5
MAX_TOKENS=4096
FAISS_INDEX_PATH=./faiss_data
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
```

`Backend/config.py` has no defaults for `ANTHROPIC_API_KEY`, `TAVILY_API_KEY`, `DATABASE_URL`, or `SECRET_KEY`, so they must be set when running the backend directly. Under Docker Compose, `docker-compose.yml` supplies placeholder defaults so a fresh clone can build and boot before real API keys are added; live AI features need real keys.

Postgres listens on host port `55432` (not `5432`) to avoid clashing with a local macOS Postgres. Inside the Compose network the API reaches it at `db:5432`.

## Run With Docker Compose

```bash
cp .env.example .env
# Fill in ANTHROPIC_API_KEY, TAVILY_API_KEY, and SECRET_KEY.
docker compose up --build
```

Then open:

- Frontend: `http://localhost:3001`
- Backend health check: `http://localhost:8000/`
- FastAPI docs: `http://localhost:8000/docs`
- Postgres: `localhost:55432`

## Run Locally

Backend:

```bash
docker compose up db
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd Backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Use the host `DATABASE_URL` from `.env.example` (`127.0.0.1:55432`).

Frontend:

```bash
cd frontend
flutter pub get
flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8000
```

For Android emulator builds, the frontend falls back to `http://10.0.2.2:8000` when `API_BASE_URL` is not provided. For web builds, it falls back to `http://localhost:8000`.

## Supported Upload Types

The backend accepts:

- Text-like files: `.txt`, `.md`, `.json`, `.py`, `.java`, `.csv`, `.yaml`, `.yml`, `.xml`
- Documents: `.pdf`, `.docx`, `.xlsx`

The Flutter document picker currently exposes `.txt`, `.md`, `.json`, `.py`, `.java`, `.csv`, `.pdf`, `.docx`, and `.xlsx`.

## Tests

`pytest --collect-only -q` from the repo root collects **49 tests** in `Backend/tests`:

| File | Tests | Notes |
| --- | --- | --- |
| `services_unit_test.py` | 36 | Service unit tests; legacy FAISS tests skip automatically if `faiss` is not installed |
| `rag_eval_test.py` | 13 | 5 free harness checks + 8 live `llm_eval` checks (4 eval cases, each run with HyDE and raw-question retrieval) |

`Backend/test_all.py` holds 11 older manual smoke checks. It is not part of the pytest suite or the runner, and it is stale: it calls `/agent/...` instead of `/agents/...` and sends no JWT.

### Test runner

From `Backend/`, run the grouped backend suite with area headers and RAG metric output:

```bash
python3 run_test_suite.py
```

It runs the service unit tests and the free RAG eval harness, and skips paid/live Claude and Postgres-backed checks by default. To include them, start Postgres, configure `.env`, and opt in:

```bash
python3 run_test_suite.py --include-live
```

For local macOS runs, use Python 3.12 and install the test dependencies without legacy FAISS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.eval.txt
cd Backend
python run_test_suite.py
```

You can run the same suite inside Docker after the image is built:

```bash
docker compose run --rm api python run_test_suite.py
docker compose run --rm api python run_test_suite.py --include-live
```

### LLM evaluations

From `Backend/`, run the free evaluator/harness tests:

```bash
SHOW_RAG_METRICS=1 python3 -m pytest tests/rag_eval_test.py -v -s -m "not llm_eval"
```

To run the end-to-end RAG quality cases against Postgres and Claude (uses API tokens), start the database, configure `.env`, and opt in:

```bash
RUN_LLM_EVALS=1 SHOW_RAG_METRICS=1 python3 -m pytest tests/rag_eval_test.py -v -s -m llm_eval
```

The live suite runs every eval case twice, once with HyDE retrieval and once with raw-question retrieval. Its metric output includes deterministic answer accuracy gates, LLM judge scores, chunks/sources used, and timings for HyDE generation, retrieval, answer generation, and total RAG time.

Evaluation cases live in `Backend/tests/eval_cases.json`; add cases there to expand the benchmark without changing the runner.

### Flutter tests

```bash
cd frontend
flutter test
```

## Key Implementation Notes

- The chat screen sends messages through `/agents/run`, not the simpler `/chat/` endpoint, so the UI can expose web search, code, and RAG toggles.
- The Flutter frontend stores the JWT locally and attaches it as a bearer token for protected API calls.
- Uploaded files are parsed in memory, chunked with `tiktoken`, embedded with Sentence Transformers, and stored in Postgres.
- pgvector stores 384-dimensional embeddings and supports user-scoped similarity search across uploaded document chunks.
- RAG retrieval uses a floor score, minimum chunk count, maximum chunk count, and largest score-gap cutoff instead of a fixed top-K response.
- `execute_python` trims the builtins passed to `exec()`, but that is not isolation; see the caveat at the top (BH-12).
- `.env`, `faiss_data/`, `venv/`, and Python cache files are ignored by Git.
