# BluHorizon backlog: Dec 2026 to Feb 2027

Owner: Diego · EM: Marta (`engineering-manager`) · Reviewer: Sam (`lead-reviewer`)

The job search comes first: about 4 applications a day, plus interview prep. This project gets about **3 to 4 h a week until Dec 19**, **about 6 h a week from Dec 21 to Jan 8** (off Dec 24, 25 and 31, and Jan 1), and **about 4 h a week from Jan 11**, with a pause during any interview week. In a week with an interview, the EM moves deadlines. Quality stays the same.

Each ticket is small on purpose and teaches one design pattern or one habit. They run from small to large.

## Improvement areas these tickets train

Every ticket trains at least one of three areas. The EM tracks them at `close` and at sprint reviews. The Reviewer tracks them in each review's "Habit check".

| Area | What good looks like | How it is measured |
|---|---|---|
| **Pace**: steady delivery in small increments | Draft PR on day 1, a commit every session, PRs under about 200 lines, tickets inside their timebox | Actual vs timebox (target: at least 80% of tickets within the timebox) and PR size. |
| **Simplicity**: simplest design that works | The smallest pattern that meets the acceptance criteria. No speculative abstraction | Reviewer "Simple design: yes" in the first or second round, and the number of over-engineering comments. |
| **Agreed solutions**: build what was agreed | Design agreed before code, and changes raised out loud as design change requests | Reviewer "Stuck to agreed design" is yes or changed with approval, never "drifted". |

## Team rules (working agreement)

1. **One ticket = one branch (`bh-xx-short-name`) = one PR.** Aim for under about 200 changed lines.
2. **Design before code.** Run `start BH-xx` with the EM. The agreed design is saved in `team/designs/BH-xx.md`.
3. **Change the design out loud.** Raise any change as a "design change request" with the EM, never quietly in the code.
4. **Timeboxes are real.** Check in at 100% of the timebox. Stop and rescope at 150%.
5. **Commit every session.** Open a draft PR (or keep a local branch) on day one.
6. **YAGNI.** Add no abstraction until there are two real uses for it. A port or interface that exists so tests can use fakes counts as a use.
7. **Done** means: every acceptance criterion is met, `pytest -m "not llm_eval"` passes, the Lead Reviewer approved, and the README is updated if behaviour changed.
8. **Parking lot.** Good ideas that come up mid-ticket go to the bottom of this file, not into the current PR.

## Week-by-week plan

Hours are focused BluHorizon time, fitted around about 4 applications a day and the interview prep schedule.

| Week | Dates | BluHorizon work | Hours | Area focus | Checkpoint |
|---|---|---|---|---|---|
| 0 | Thu Dec 3 to Sun Dec 6 | BH-00 | 0.5 | Pace | First `standup` |
| 1 | Mon Dec 7 to Sun Dec 13 | BH-01 | 3 | Pace, Agreed solutions | BH-01 closed by Fri Dec 11 |
| 2 | Mon Dec 14 to Sun Dec 20 | BH-14, BH-15, start BH-16 (AWS) | 3.75 | Pace | Sprint 1 review on Sat Dec 19 |
| 3 | Mon Dec 21 to Sun Dec 27 (off Dec 24 and 25) | BH-16, BH-17 (AWS) | 1.5 | Pace, Simplicity | |
| 4 | Mon Dec 28 to Sun Jan 3 (off Dec 31 and Jan 1) | Finish BH-17 by Wed Dec 30 | 1.5 | Agreed solutions | |
| 5 | Mon Jan 4 to Sun Jan 10 | BH-18, BH-19 (AWS) | 3 | Agreed solutions | DVA-C03 exam Sat Jan 9. Sprint 2 review on Fri Jan 8, plus a **mid-plan check** of all three areas |
| 6 | Mon Jan 11 to Sun Jan 17 | BH-06 | 4 | Simplicity | |
| 7 | Mon Jan 18 to Sun Jan 24 | BH-07 | 5 | Pace, Agreed solutions | Sprint 3 review on Fri Jan 22 |
| 8 | Mon Jan 25 to Sun Jan 31 | BH-08 | 5 | Agreed solutions, Pace | |
| 9 | Mon Feb 1 to Sun Feb 7 | BH-09 | 6 | Pace, Agreed solutions | Sprint 4 review on Fri Feb 5 |
| 10 | Mon Feb 8 to Sun Feb 14 | BH-10 | 5 | Simplicity, Pace | |
| 11 | Mon Feb 15 to Sun Feb 21 | BH-11 | 5 | Simplicity, Agreed solutions | Sprint 5 review on Fri Feb 19 |
| 12 | Mon Feb 22 to Sun Feb 28 | BH-12 | 6 | Simplicity, Agreed solutions | **Final review** of all three areas on Sun Feb 28 |
| 13 | Mar 1 to 5 (stretch) | BH-13 | 6 | Pace, Simplicity | Only if no offer process is in its final rounds |
| BH-14 | AWS guardrails and SAM skeleton | AWS hands-on | XS | 1 h | Dec 15 | To do | | |
| BH-15 | RDS Postgres with pgvector | AWS hands-on | S | 1.5 h | Dec 17 | To do | | |
| BH-16 | Bedrock embeddings and LLM | AWS hands-on | S | 2 h | Dec 21 | To do | | |
| BH-17 | FastAPI on Lambda + API Gateway | AWS hands-on | M | 2.5 h | Dec 30 | To do | | |
| BH-18 | GitHub Actions deploy with OIDC | AWS hands-on | S | 1.5 h | Jan 6 | To do | | |
| BH-19 | Live eval, README numbers | AWS hands-on | XS | 1 h | Jan 8 | To do | | |

Interview weeks: tell the EM in `standup`. That week's ticket moves one week later, and the schedule shifts.

## Sprints

| Sprint | Dates | Tickets | Budget |
|---|---|---|---|
| 0 | Dec 4 to 6 | BH-00 | 0.5 h |
| 1 | Dec 7 to 19 | BH-01, BH-02, BH-03 | 7.5 h |
| 2 | Dec 21 to Jan 8 (holidays) | BH-04, BH-05 | 8 h |
| 3 | Jan 11 to 22 | BH-06, BH-07 | 9 h |
| 4 | Jan 25 to Feb 5 | BH-08, BH-09 | 11 h |
| 5 | Feb 8 to 19 | BH-10, BH-11 | 10 h |
| 6 | Feb 22 to Mar 5 (buffer and stretch) | BH-12, BH-13 | 12 h |

At each sprint's end, run `sprint review` with the EM.

## Status board

| ID | Title | Pattern / skill | Size | Timebox | Deadline | Status | Actual h | Design kept? |
|---|---|---|---|---|---|---|---|---|
| BH-00 | Adopt the team setup | Workflow | XS | 0.5 h | Dec 6 | Done (Dec 4, PR #1: 11 files, +749/-0, docs only) | ~1.3 h (270%) | Yes (agreed late, noted) |
| BH-01 | Merge postgres-migration into main, fix READMEs | Small, honest PRs | S | 3 h | Dec 11 | Done (Dec 7, PR #2: 66 files +2665/-365 incl. merge; hand edits README +73/-29) | 2 h (67%) | Drifted in R1 (extra README edits), reverted before merge |
| BH-02 | Remove legacy duplicate code, fix the stale smoke test | Dead-code removal | S | 2 h | Dec 16 | To do | | |
| BH-03 | File text extractors as a strategy registry | Strategy (dict registry) | S | 2.5 h | Dec 19 | To do | | |
| BH-04 | Agent tools as a command registry | Command + registry | M | 4 h | Dec 30 | To do | | |
| BH-05 | Retrieval modes (HyDE vs raw) as strategies | Strategy | M | 4 h | Jan 8 | To do | | |
| BH-06 | LLM and web-search ports with adapters | Adapter / ports, DI via `Depends` | M | 4 h | Jan 15 | To do | | |
| BH-07 | Conversation repository | Repository | M | 5 h | Jan 22 | To do | | |
| BH-08 | Unit of Work and connection pool for ingest | Unit of Work | M | 5 h | Jan 29 | To do | | |
| BH-09 | Alembic migrations, workspaces and eval_runs entities | Schema evolution | L | 6 h | Feb 5 | To do | | |
| BH-10 | Dev environment: Makefile, pre-commit, CI | Tooling | M | 5 h | Feb 12 | To do | | |
| BH-11 | Grow the eval set, record eval runs | Observer | M | 5 h | Feb 19 | To do | | |
| BH-12 | Real container sandbox for `execute_python` | Strategy + factory | L | 6 h | Feb 26 | To do | | |
| BH-13 | Flutter chat state and UI polish | Observer (ChangeNotifier) | L | 6 h | Mar 5 (stretch) | To do | | |

---

## AWS deployment track (Dec 14 to Jan 8, added Dec 7)

Goal: BluHorizon runs on AWS with a public URL, deploys from GitHub Actions, and the README shows live eval numbers. It doubles as hands-on prep for the **AWS Developer Associate (DVA-C03) exam on Sat Jan 9**. It uses the existing BluHorizon blocks from Dec 14 to Jan 8. BH-02 to BH-05 move to Jan 11 and later (see the plan note below).

**Cost rules:** budget alarm at $10 before anything else. No NAT gateway, no ALB, nothing always-on except the small database. Tear down or stop RDS if the bill passes $15.

**Architecture:** API Gateway (HTTP API) → Lambda (container image from ECR, FastAPI through the AWS Lambda Web Adapter) → RDS PostgreSQL with pgvector. LLM and embeddings through Bedrock. Infrastructure in one AWS SAM template. Why not ECS: Fargate plus a load balancer costs about $25 a month idle, and Lambda, API Gateway and SAM are core exam topics.

| ID | Title | Exam topics | Size | Est. | Blocks |
|---|---|---|---|---|---|
| BH-14 | AWS account guardrails and SAM skeleton | IAM, SAM, CloudFormation | XS | 1 h | Mon Dec 14, Tue Dec 15 |
| BH-15 | RDS Postgres with pgvector, secrets in Secrets Manager | RDS, Secrets Manager, KMS, security groups | S | 1.5 h | Wed Dec 16 to Thu Dec 17 |
| BH-16 | Bedrock for embeddings and the LLM (drop sentence-transformers) | Bedrock, IAM roles, SDK retries | S | 2 h | Fri Dec 18, Mon Dec 21 |
| BH-17 | FastAPI on Lambda behind API Gateway | Lambda, ECR, API Gateway, CloudWatch, X-Ray | M | 2.5 h | Wed Dec 23, Mon Dec 28, Wed Dec 30 |
| BH-18 | CI/CD: GitHub Actions deploys with OIDC | CodeDeploy-style traffic shifting, OIDC, SAM deploy | S | 1.5 h | Mon Jan 4, Wed Jan 6 |
| BH-19 | Live eval against the AWS URL, numbers in the README | CloudWatch metrics, cost | XS | 1 h | Fri Jan 8 (first hour) |

Total about 9.5 h of the 9.75 h of blocks. Fri Jan 8's last 30 minutes stay for the sprint review and mid-plan check.

### BH-14 · AWS account guardrails and SAM skeleton (XS, 1 h, Dec 15)
**Do:** IAM Identity Center user with MFA (never use root), AWS Budgets alarm at $10, AWS CLI and SAM CLI installed. `infra/template.yaml` with one hello-world Lambda behind an HTTP API. `sam deploy --guided` once, curl the URL, then delete nothing yet.
**Done when:** the URL answers, and the budget alarm email is confirmed.

### BH-15 · RDS Postgres with pgvector (S, 1.5 h, Dec 17)
**Do:** RDS PostgreSQL 16, `db.t4g.micro`, 20 GB gp3, single AZ, backups 1 day. Master password managed by Secrets Manager. Publicly accessible, but the security group only allows your IP for now (no NAT gateway, so Lambda stays outside the VPC; write down this trade-off in `team/designs/BH-15.md`). Run `CREATE EXTENSION vector;` and the schema files.
**Out of scope:** RDS Proxy, Multi-AZ, a private VPC setup.

### BH-16 · Bedrock for embeddings and the LLM (S, 2 h, Dec 21)
**Do:** Request model access for Titan Text Embeddings V2 and a Claude model on Bedrock (eu region). An `EmbeddingProvider` and an `LLMClient` interface with a Bedrock implementation each (an early, small slice of BH-06). Change the `vector(...)` column to Titan's dimension and re-ingest the sample documents. Keep the Anthropic API path behind a setting for local dev.
**Why:** sentence-transformers pulls in PyTorch, which makes the Lambda image several GB with slow cold starts.
**Done when:** the unit tests pass with fakes, and one manual question returns a cited answer through Bedrock.

### BH-17 · FastAPI on Lambda behind API Gateway (M, 2.5 h, Dec 30)
**Do:** A `Dockerfile.lambda` (AWS Lambda Python base image plus the Lambda Web Adapter layer), pushed to ECR by SAM. The function gets the DB secret ARN and the Bedrock model IDs as environment variables, and an execution role with only `secretsmanager:GetSecretValue` on that secret and `bedrock:InvokeModel` on those models. Timeout 30 s, memory 1024 MB. Turn on X-Ray tracing. Allow the Lambda to reach RDS (document how: security group rule plus SSL).
**Done when:** `/health` and one chat request work on the API Gateway URL, and a trace shows the Bedrock and DB calls.

### BH-18 · CI/CD with GitHub Actions and OIDC (S, 1.5 h, Jan 6)
**Do:** An IAM role that trusts GitHub's OIDC provider for this repo's `main` branch only. Workflow: on PR, lint and `pytest -m "not llm_eval"`; on push to `main`, also `sam build` and `sam deploy` with `AutoPublishAlias: live` and `DeploymentPreference: Canary10Percent5Minutes`. No AWS keys in GitHub secrets.
**Note:** this covers the CI part of BH-10, which shrinks to the Makefile and pre-commit.

### BH-19 · Live eval and README numbers (XS, 1 h, Jan 8)
**Do:** Run the existing eval cases against the API Gateway URL. Record pass rate, p50 and p95 latency, cold start time, and the estimated cost per question. Add an "Deployed on AWS" README section with a Mermaid architecture diagram, those numbers and the date. These numbers are interview talking points.
**After the exam:** stop RDS (or snapshot and delete it) if the demo URL isn't needed in applications.

**Plan note (Dec 7):** BH-02/03 move to the Jan 11 week, BH-04 to Jan 18, BH-05 to Jan 25, BH-06 to Feb 1, and the rest shifts about three weeks. BH-12 and BH-13 become stretch. The EM adjusts dates at each sprint review.

## Tickets

Each ticket has a **design sketch**. It is the starting point for the design agreement with the EM, not a finished spec. Diego proposes his own version. The EM may simplify it, never make it bigger.

### BH-00 · Adopt the team setup (XS, 0.5 h, Dec 6)
**Trains:** Pace  
**Measured by:** The ticket is closed by Dec 6 and the log has its first standup entry.  
**Why:** Practise the full loop once, on something tiny.
**Do:** Read `team/README.md` and the two agent files. Run one `standup` with the EM. Then merge branch `team/mock-workplace` into `postgres-migration`, so the agents come along to `main` with BH-01.
**Acceptance criteria:** One entry in `team/LOG.md`. `.claude/agents/` (copied from `team/agents/` and committed by you) and `team/` are present on `postgres-migration`.

### BH-01 · Merge postgres-migration into main, fix READMEs (S, 3 h, Dec 11)
**Trains:** Pace, Agreed solutions  
**Measured by:** Docs-only PR (no code changes slipped in), done within 3 h. Merge-commit approach kept as agreed.  
**Why:** `main` is still FAISS + SQLite, but the CV describes Postgres/pgvector, JWT and LLM-as-judge. The two branches have diverged: `main` only has 3 README commits that are not in `postgres-migration`. Both READMEs contradict their code.
**Design sketch:** Merge `postgres-migration` into `main` with a merge commit (do not rewrite history). When resolving README conflicts, the code is the source of truth. Use the README draft `README_BluHorizon.md` (JobFinder project files, `profiles/github/`) as a starting point. Fix the stack table (pgvector, not FAISS/Firebase/SQLite). State the test count as `pytest` actually collects it. Add a one-line caveat that `execute_python` is not a real sandbox (BH-12 fixes this).
**Out of scope:** Any code change. Deleting legacy folders (BH-02).
**Acceptance criteria:**
- `main` contains every `postgres-migration` commit. `git merge-base --is-ancestor postgres-migration main` succeeds.
- The README stack table and architecture match the code: no FAISS/SQLite/Firebase as current tech.
- The README test count matches `pytest --collect-only -q` output.
- The README has the sandbox caveat.

### BH-02 · Remove legacy duplicate code, fix the stale smoke test (S, 2 h, Dec 16)
**Trains:** Pace, Simplicity  
**Measured by:** Only deletions plus the URL fix are in the diff, with evidence that each path was unused. Timebox hit.  
**Why:** Top-level `services/`, `tools/`, `tests/`, `main.py`, `config.py` and the root `Dockerfile` duplicate `Backend/` and confuse readers. `Backend/test_all.py` calls `/agent/run`, but the router is mounted at `/agents`.
**Design sketch:** First *prove* each path is unused: `grep` the Dockerfiles, compose file, imports and README. Then delete it. Fix the URL in `test_all.py`. Decide with the EM whether `Backend/services/legacy/` (FAISS/SQLite) stays. Default: delete it if nothing imports it.
**Out of scope:** Refactoring anything that remains.
**Acceptance criteria:**
- The listed legacy paths are gone. `docker compose build` still works.
- `pytest -m "not llm_eval"` passes from `Backend/`.
- `test_all.py` uses `/agents/run`.
- The PR description lists the evidence that each deleted path was unused.

### BH-03 · File text extractors as a strategy registry (S, 2.5 h, Dec 19)
**Trains:** Simplicity  
**Measured by:** Plain functions in a dict with no classes, a diff under 120 lines, and a reviewer "Simple design: yes".  
**Pattern:** Strategy, in its simplest Python form: a dict from key to function.
**Why:** `Backend/services/file_ingest.py` picks the parsing logic with an `if ext == ...` chain. Adding a format means editing a growing function.
**Design sketch:** One small function per format, each with the same signature `(data: bytes) -> str`. A module-level `EXTRACTORS: dict[str, Callable[[bytes], str]]` maps extension to function. `extract_text_from_upload` looks up the extension and raises the same 400 error for unknown types. **No classes are needed.** Be ready to explain to the EM why functions are enough here.
**Out of scope:** New file formats, async changes, chunking.
**Acceptance criteria:**
- There is no `if ext ==` chain left. Behaviour is unchanged for `.txt/.md` (all `TEXT_EXTENSIONS`), `.pdf`, `.docx` and `.xlsx`.
- There is one unit test per format plus one for an unsupported type, built from small in-memory files.
- The diff is under 120 lines, excluding tests.

### BH-04 · Agent tools as a command registry (M, 4 h, Dec 30)
**Trains:** Simplicity, Agreed solutions  
**Measured by:** One `Tool` dataclass and one dict, with no plugin system. Reviewer "Stuck to agreed design: yes", or a change made with approval.  
**Pattern:** Command plus registry.
**Why:** `Backend/routers/agents.py` keeps tool definitions in one place (`get_all_tools`) and dispatch in another (an `if tool_name == ...` chain inside `run_agent_loop`). The two can drift apart, and the loop can't be tested without real tools.
**Design sketch:** A `Tool` dataclass with `name`, `definition` (the Anthropic tool schema) and `run` (an async callable taking `(tool_input: dict, user_id: int) -> str`). Each `tools/*.py` module exposes one `Tool`. A plain `TOOLS: dict[str, Tool]` registry. `run_agent_loop` gets the enabled tools passed in and dispatches by name. An unknown tool still returns `"Unknown tool: ..."`.
**Out of scope:** Changing tool behaviour, adding tools, plugin discovery, tool permissions.
**Acceptance criteria:**
- There is no `if tool_name ==` chain. Definitions and handlers live together.
- Request flags (`use_web_search`, `use_code`, `use_rag`) still choose the enabled tools.
- Unit test: the loop dispatches to a fake `Tool` and logs its call. Unit test: an unknown tool name is handled. Neither test makes a live API call. Using a stubbed `call_claude_tools` is fine until BH-06.

### BH-05 · Retrieval modes as strategies (M, 4 h, Jan 8)
**Trains:** Agreed solutions, Simplicity  
**Measured by:** No extra strategies were added (ideas go to the parking lot). The API shape is unchanged.  
**Pattern:** Strategy (now with objects, because a strategy has a name and a dependency).
**Why:** `rag_query` branches on `use_hyde` inside a 100-line function. The eval compares the modes, so each mode is a real concept.
**Design sketch:** A `RetrievalStrategy` Protocol with `name: str` and `build_query(question: str) -> str`. Two implementations: `RawQuestion` and `HyDE`. `HyDE` gets the hypothetical answer from the LLM. `rag_query(question, user_id, strategy, system_prompt=None)` uses `strategy.build_query` and puts `strategy.name` in the metrics. The router maps the existing `use_hyde` flag to a strategy, so the API stays the same. `hyde_answer` stays in the response: agree with the EM how HyDE exposes it, and keep it simple.
**Out of scope:** New strategies (multi-query, reranking): put them in the parking lot. Changing `_dynamic_filtering`.
**Acceptance criteria:**
- `rag_query` has no `if use_hyde` branch. The API request and response shapes are unchanged.
- Unit tests for each strategy's `build_query`. HyDE uses a stubbed LLM.
- `rag_eval_test.py` is parametrized over the two strategy objects instead of the boolean.

### BH-06 · LLM and web-search ports with adapters (M, 4 h, Jan 15)
**Trains:** Simplicity  
**Measured by:** Exactly two ports, no DI library, and fakes used in the tests.  
**Pattern:** Adapter (ports and adapters), plus dependency injection through FastAPI `Depends`.
**Why:** Routers and tools import the Anthropic and Tavily SDKs directly through module-level functions. Tests can't swap them, and the SDK's types leak into the agent loop.
**Design sketch:** An `LLMClient` Protocol with the two operations the code already uses (plain completion, and completion with tools). An `AnthropicLLM` adapter that wraps `claude_client.py`. A `WebSearch` Protocol with a `TavilySearch` adapter. Provider functions `get_llm()` and `get_search()` used with `Depends`. A `FakeLLM` in the tests. **No DI container library.**
**Out of scope:** Supporting a second LLM vendor. Streaming. Retries.
**Acceptance criteria:**
- No router imports `anthropic` or `tavily` directly.
- The agent-loop and RAG unit tests use `FakeLLM` through `app.dependency_overrides` or constructor injection. They make no network calls.
- Behaviour is unchanged. The live eval still passes.

### BH-07 · Conversation repository (M, 5 h, Jan 22)
**Trains:** Pace, Agreed solutions  
**Measured by:** Scope stays to conversations only. Draft PR opened on day 1, with at least 3 commits across sessions.  
**Pattern:** Repository.
**Why:** `services/postgres/postgres_store.py` is a set of free functions. Each one opens its own connection and repeats the cursor boilerplate. Routers call SQL-backed functions directly.
**Design sketch:** A `ConversationRepository` class whose constructor takes a connection. Its methods match today's functions: `create`, `append_message`, `history`, `list_for_user`, `clear`. It returns plain dicts or small dataclasses, and you agree with the EM which one. A `get_conversation_repo()` dependency. Routers `chat.py` and `agents.py` use it.
**Out of scope:** Documents, chunks and auth repositories. Connection pooling (BH-08). An ORM.
**Acceptance criteria:**
- `chat.py` and `agents.py` no longer import `postgres_store`. The old module is deleted.
- Integration tests against the compose Postgres, marked `@pytest.mark.db`, cover each method, including that a user can't read another user's conversation.
- Routers are tested with an in-memory fake repository.

### BH-08 · Unit of Work and connection pool for ingest (M, 5 h, Jan 29)
**Trains:** Agreed solutions, Pace  
**Measured by:** The UoW matches `team/designs/BH-08.md`. Check-in held at 50%, and the 150% rule respected if it ran long.  
**Pattern:** Unit of Work.
**Why:** Upload creates a `documents` row and then its `chunks` on separate connections. If embedding fails halfway, a document is left with partial chunks. Every call also opens a new connection.
**Design sketch:** A `psycopg2.pool.SimpleConnectionPool` created at app startup. A `UnitOfWork` context manager that borrows one connection, exposes `documents`, `chunks` and `conversations` repositories that share it, commits on success, rolls back on exception, and returns the connection. Upload runs inside one `UnitOfWork`. Move `document_store` and the chunk writes in `vector_store` into repositories, in the BH-07 style.
**Out of scope:** Async database drivers. Moving auth.
**Acceptance criteria:**
- An integration test forces a failure after the document insert and asserts that no `documents` or `chunks` row remains.
- No module calls `get_connection()` per function any more, except the pool setup.
- Connections are always returned to the pool (test or assertion).

### BH-09 · Alembic migrations and new entities (L, 6 h, Feb 5)
**Trains:** Pace, Agreed solutions  
**Measured by:** Split into 2 PRs (baseline, then new entities), each reviewed separately. No ORM crept in.  
**Skill:** Evolving a schema safely.
**Why:** The schema is created by `docker-entrypoint-initdb.d` SQL scripts, which only run on an empty volume. There is no way to change it in place. New features need workspaces and eval run history.
**Design sketch:** Add Alembic using **raw SQL `op.execute`** migrations (no ORM models). Migration 0001 is a baseline that reproduces `blu_schema.sql` plus 001 to 005. Migration 0002 adds `workspaces (id, owner_id → users, name, created_at)`, a nullable `documents.workspace_id`, `eval_runs (id, started_at, git_sha, strategy, model)` and `eval_results (id, run_id → eval_runs, case_id, passed, score, latency_s, details jsonb)`. The API container runs `alembic upgrade head` on start, and compose stops mounting the initdb scripts. Write down the entity diagram (Mermaid) in `team/designs/BH-09.md`.
**Out of scope:** Workspace endpoints or UI (parking lot). Projects, sharing and roles.
**Acceptance criteria:**
- On a fresh volume, `alembic upgrade head` builds the full schema. `alembic downgrade -1` and then upgrading again works.
- On an existing BH-08 database, `alembic stamp 0001` then `upgrade head` works without data loss. Document the steps in the README.
- Repositories still pass their integration tests.

### BH-10 · Dev environment: Makefile, pre-commit, CI (M, 5 h, Feb 12)
**Trains:** Simplicity, Pace  
**Measured by:** Only ruff in pre-commit and only one CI workflow. Done within 5 h.  
**Skill:** Boring, reliable tooling.
**Design sketch:** A `Makefile` with `up`, `down`, `test`, `test-db`, `lint`, `fmt`, `migrate` and `eval`. `pre-commit` with `ruff` and `ruff-format` only. A GitHub Actions workflow on PRs: install, lint, then `pytest -m "not llm_eval"` with a `pgvector/pgvector:pg16` service container and `alembic upgrade head`. No secrets are needed, because the live eval never runs in CI.
**Out of scope:** Deploying. Docker image publishing. Coverage gates. Flutter CI (parking lot).
**Acceptance criteria:**
- `make test` works from a fresh clone, following the README steps.
- The CI workflow is green on the PR. The first ruff fix-ups go in a separate commit so the review stays readable.
- The README "Development" section lists the make targets.

### BH-11 · Grow the eval set and record eval runs (M, 5 h, Feb 19)
**Trains:** Simplicity, Agreed solutions  
**Measured by:** Exactly two listeners and no event bus.  
**Pattern:** Observer, with exactly two observers.
**Why:** The eval has 4 cases and prints results that are then lost. To compare strategies over time, runs need recording.
**Design sketch:** Grow `eval_cases.json` from 4 to 12 cases, covering fact lookup, multi-chunk synthesis, refusal when the answer is missing, citation required, a distractor document, and a numerical answer. An `EvalRunner` that publishes `on_case_result(result)` and `on_run_finished(summary)` to a list of listeners. Two listeners: `ConsoleReporter` and `DbRecorder` (which writes to `eval_runs` and `eval_results` through a repository). The pytest live eval uses both.
**Out of scope:** A dashboard. Using a judge model other than the current one.
**Acceptance criteria:**
- 12 cases, each with a short comment on what it tests.
- One live run writes one `eval_runs` row and 24 `eval_results` rows (12 cases × 2 strategies).
- Unit test for the runner with a fake listener and a fake LLM.
- The README shows a small results table from a real run.

### BH-12 · Real container sandbox for `execute_python` (L, 6 h, Feb 26)
**Trains:** Simplicity, Agreed solutions  
**Measured by:** Two runners and one factory. No third runner "just in case".  
**Pattern:** Strategy, chosen by a small factory from config.
**Why:** `tools/code_tool.py` runs `exec()` in-process with restricted builtins. That is not a sandbox.
**Design sketch:** A `CodeRunner` Protocol with `run(code: str) -> str`. `InProcessRunner` is today's code, allowed only when `CODE_RUNNER=inprocess` in dev. `DockerRunner` runs `docker run --rm -i --network none --memory 256m --cpus 0.5 --pids-limit 64 --read-only python:3.11-slim python -` with stdin and a timeout. `get_code_runner(settings)` returns one of the two. The default is `docker`. If Docker isn't available, the tool says so and stays disabled.
**Out of scope:** gVisor/Firecracker, package installs inside the sandbox, a persistent session.
**Acceptance criteria:**
- Tests (marked `docker`) show that network access fails, an infinite loop is killed by the timeout, and output and errors come back as text.
- The README sandbox caveat is updated to describe the container limits.
- The factory has a unit test. There is no third runner "just in case".

### BH-13 · Flutter chat state and UI polish (L, 6 h, Mar 5, stretch)
**Trains:** Pace, Simplicity  
**Measured by:** No new state package. The work lands as 2 to 3 small PRs (controller, then UI, then screenshot).  
**Pattern:** Observer, through `ChangeNotifier`, plus a small API interface for fakes.
**Why:** `frontend/lib/screens/chat_screen.dart` is 542 lines, with state, API calls and widgets mixed together. The app title still says "GenAI Agent".
**Design sketch:** `ChatController extends ChangeNotifier` holds messages, loading and error state, and calls an abstract `ChatApi` (implemented by today's `ApiService`). The screen listens and renders. UI changes: show sources and tool calls under each answer, add loading and error states, and set the title to "BluHorizon". Add a screenshot to `docs/screenshot.png` and the README.
**Out of scope:** A state-management package (Riverpod/Bloc), theming systems, new pages.
**Acceptance criteria:**
- `chat_screen.dart` is under 300 lines. `ChatController` has widget-free unit tests with a fake `ChatApi`.
- Sources and tool calls are visible. The README has a screenshot.

---

## Parking lot
(Ideas that came up during a ticket. The EM decides if and when they become tickets.)

- (BH-00, Sam) `Backend/test_rag.py` connects to Postgres at import time, so `pytest -m "not llm_eval"` errors at collection without a live DB. Candidate for BH-02 or BH-08.
- (BH-00) Automated check that `.claude/agents/` matches `team/agents/` (source of truth), e.g. a `diff -r` step. Candidate for BH-10 (CI).
- (Dec 7, outside any ticket) Branch `restore-rag-toggle` (`dc222118`, pushed): restores the RAG toggle in `chat_screen.dart` + `Backend/routers/agents.py`. Code change with no ticket, design or review. EM to decide: own small ticket, or fold into BH-13.
- (BH-01, Sam) README test count is 49 from the repo root, but the Tests section says to work from `Backend/`, where collection gives 60 + 1 error (`test_rag.py`). Align the two in BH-02.
