# AgenticTesting — Claude Working Context

AI-assisted UAT &amp; Regression Testing for SAP systems. PoC for an enterprise customer with a potential path to a product / consulting offering.

## Authoritative Documents

- **Design spec:** [`docs/superpowers/specs/2026-05-25-agentic-sap-testing-design.md`](docs/superpowers/specs/2026-05-25-agentic-sap-testing-design.md)
- **Milestone roadmap:** [`docs/superpowers/plans/MILESTONES.md`](docs/superpowers/plans/MILESTONES.md)
- **Current milestone plan:** [`docs/superpowers/plans/2026-05-25-m1-backbone.md`](docs/superpowers/plans/2026-05-25-m1-backbone.md)

When making changes, check the spec first. Don't re-derive architecture decisions — they are documented.

## Key Architecture Decisions (don't relitigate)

- **No LangGraph in Phase 1.** Hybrid pipeline: vanilla Python steps + `claude-agent-sdk` for the two agentic nodes (TestcaseDesigner, TestdataPlanner). LangGraph is a possible Phase 2 addition if multi-agent complexity grows.
- **No OData for SAP in Phase 1.** SAP interaction via Playwright + Fiori using script-generation: agent generates Playwright Python, human approves, runner executes deterministically.
- **LiteLLM for direct LLM calls** through the customer's LLM gateway. `instructor` for structured outputs. Don't roll a custom `LLMProvider` abstraction — LiteLLM is the abstraction.
- **SQLite for PoC, Postgres-portable.** Stick to ORM operators only; no Postgres-specific JSONB operators in SQL.
- **`AuthProvider` Protocol** abstracts auth so local bcrypt+JWT today and OIDC (Entra/Keycloak) later are interchangeable.
- **Approval gates are hard stops** — runs wait indefinitely for human decisions, no auto-timeouts.
- **`stuck` is a first-class state**, not failure. Unblock actions: `edit`, `regen_with_hint`, `skip`, `abort`. Plain retry is not offered (re-running a broken script changes nothing).

## Working Conventions

- **Library-first.** Always check for an established library before writing custom code. Examples in this project: `tenacity` (retries), `passlib[bcrypt]` (passwords), `pyjwt` (JWT), `structlog` (logs), `python-docx` (parsing), `instructor` (structured LLM output).
- **TDD for testable units.** Write failing test, watch it fail, implement, watch it pass, commit. Infrastructure tasks (Dockerfile, configs) skip the test step but still verify with a command.
- **Frequent, small commits.** Each task in a plan ends with a commit.
- **UI is in English.** Customer is a multinational corporation. FS documents may be in German, but the dashboard UI is English. Translation may be added later; keep strings centralizable (no inline-hardcoded copy where avoidable).
- **Test data must never touch a production SAP mandant.** Pre-check `Mandant != PRODUKTION` on every SAP-bound action.
- **No emojis in code, docs, or commit messages** unless the user explicitly asks.

## Common Commands

```bash
# Backend
make install                # uv sync
make fmt                    # ruff format
make lint                   # ruff check + format check
make type                   # mypy
make test                   # pytest (excludes llm_eval + slow)
make run                    # uvicorn on :8000
make migrate                # alembic upgrade head
make revision m="message"   # autogenerate alembic revision
make create-admin           # CLI to seed an admin user

# Frontend
cd frontend && pnpm dev         # Next.js dev on :3000
cd frontend && pnpm typecheck   # tsc --noEmit
cd frontend && pnpm build       # production build
```

These commands assume the M1 plan has been executed (Makefile and project skeleton exist). Until then, see the plan for setup steps.

## Resuming Work

Implementation follows the milestone plans. To pick up where the last session ended:

> Continue M1 implementation using subagent-driven-development. Plan: `docs/superpowers/plans/2026-05-25-m1-backbone.md`. Tasks with `- [ ]` are not done yet, `- [x]` are complete.

Once a milestone finishes:
1. Update `docs/superpowers/plans/MILESTONES.md` (status `Done`, add lessons learned)
2. Plan the next milestone via the `writing-plans` skill

## Environment

- Windows 11, **bash** shell (not PowerShell). Use Unix paths and syntax.
- Project path contains a space: `E:\05 Projects\Business\AgenticTesting` — quote arguments where needed.
- Required toolchain: Python 3.12, `uv`, Node 20+, pnpm, Docker Desktop.

## Out of Scope (Phase 1)

These are deferred to Phase 2+; do not pull them into M1-M6 work:
- Actual UAT/Regression test execution against builds
- Solution Manager integration
- Worksoft Certify export (format-mapping doc only, no code)
- OIDC / SSO
- Multi-tenancy
- Container-isolated Playwright sandbox
- PDF / Confluence FS sources
