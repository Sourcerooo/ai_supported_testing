# Agentic SAP Testing — Phase 1 Design

**Status:** Draft for review
**Date:** 2026-05-25
**Author:** Sebastian Brandt (with Claude)
**Scope:** Phase 1 — FS-Ingestion, Testcase-Generation, Testdata-Planning &amp; -Anlage

---

## 1. Overview

### Vision

Eine Applikation, die mit Hilfe von (Agentic) AI den User Acceptance Test (UAT) und Regression Test von Entwicklungen in einem SAP-System unterstützt und langfristig automatisiert. Das Tool reduziert manuellen Aufwand entlang der gesamten Test-Wertschöpfungskette.

### Aktueller Prozess (vor Tool-Einsatz)

1. Tester erhält eine Functional Specification (FS) — uneinheitliches Template, schwankende Qualität
2. Tester leitet Testfälle händisch aus der FS ab
3. Tester leitet aus FS + Testfällen benötigte Testdaten ab
4. Tester legt Testdaten manuell in SAP an
5. Tester führt die Tests im SAP-System durch
6. Tester dokumentiert Ergebnisse im SAP Solution Manager
7. Tester legt manuell Defects an

### Phase-1-Scope (dieses Dokument)

Das Tool bildet die **Schritte 1 bis 4** ab:

1. **FS einlesen, strukturiert verarbeiten und Qualität analysieren.** Bei unzureichender Qualität: Run-Reject mit konkretem Verbesserungs-Report.
2. **Testcases generieren** auf Basis der extrahierten FS-Informationen.
3. **Testdaten planen** und nach Human-Approval **per Playwright im SAP anlegen**.
4. **Web-Dashboard** zur Steuerung und Live-Monitoring der Runs.

### Out of Scope (Phase 2+)

- Eigentliche Test-Execution (UAT/Regression-Ausführung der Tests gegen den Build)
- SAP Solution Manager Integration (Defects, Testpläne)
- Defect-Management
- Worksoft-Certify-Export der Testcases (nur Format-Mapping vorab dokumentiert)
- Multi-Tenancy, kundenübergreifende Mandanten
- SSO/OIDC-Authentifizierung
- PDF-/Confluence-FS-Quellen
- Vollständige Container-Sandbox für Playwright-Execution

### Glossary

| Begriff | Bedeutung |
|---|---|
| **FS** | Functional Specification — Word-Dokument, das eine Entwicklung fachlich beschreibt |
| **Run** | Vollständige Verarbeitung einer FS vom Upload bis zur Testdaten-Anlage |
| **Approval-Gate** | State im Run-Lifecycle, in dem der Run auf Human-Decision wartet |
| **Stuck** | Eigener Run-State, wenn der Agent nicht weiterkommt — wartet auf User-Unblock-Action |
| **Testdaten-Plan** | Strukturierte Liste der anzulegenden SAP-Objekte mit Feldwerten und Reihenfolge |
| **Playwright-Script** | Generiertes Python-Script, das Playwright-Aktionen gegen Fiori-Apps ausführt |

---

## 2. Stakeholders &amp; Users

### Primärer Nutzungskontext

- Enterprise-Kunde, **5–20 User** in einem Test-Team
- Tool wird als **PoC/Prototyp** ausgeliefert
- Langfristige Option: Ausweitung zu Produkt/Beratungsleistung für weitere Kunden

### User-Personas

| Persona | Beschreibung | Hauptinteraktion |
|---|---|---|
| **Test-Engineer** | Fachlich-technischer SAP-Tester. Erhält FS, soll Testcases ableiten und Testdaten anlegen | Upload, Review, Approval, Run-Monitoring |
| **Admin** | Technisches Setup, Konfiguration LLM-Gateway, SAP-Verbindung, User-Verwaltung | Konfiguration, User-Anlage |

---

## 3. Functional Requirements

User Stories sind aus Sicht des Test-Engineers formuliert, sofern nicht anders markiert.

### Epic A — Functional Specification ingestieren

| ID | Story | Akzeptanz |
|---|---|---|
| A1 | Als Tester möchte ich eine `.docx`-FS hochladen und einen Run starten | Upload via Dashboard, Run-Datensatz wird angelegt, FS-Blob persistiert |
| A2 | Als Tester möchte ich die aus der FS extrahierte Struktur sehen | Sections, Akteure, Geschäftsregeln, Akzeptanzkriterien werden im Run-Detail angezeigt |
| A3 | Als Tester möchte ich einen Quality-Score + Begründung erhalten | Score (0–100) + Liste fehlender/schwacher Bereiche |
| A4 | Als Tester möchte ich, dass der Run bei ungenügender FS-Qualität abbricht und mir einen Rejection-Report mit konkreten Verbesserungspunkten liefert | Run endet in `rejected`-State, Report ist exportierbar |

### Epic B — Testcases generieren

| ID | Story | Akzeptanz |
|---|---|---|
| B1 | Als Tester möchte ich automatisch generierte Testcases erhalten (Happy + Edge + Negative) | Liste von Testcases mit Title, Steps, Expected Result |
| B2 | Als Tester möchte ich Testcases reviewen, editieren oder verwerfen | Inline-Editor, Bulk-Approve, Status pro Case (draft/approved/rejected) |
| B3 | Als Tester möchte ich Testcases als Excel und Word exportieren | Download-Button erzeugt formatierten Export |
| B4 | Als Tester möchte ich pro Testcase die ursprüngliche FS-Stelle sehen (Traceability) | Klick auf Testcase zeigt referenzierte FS-Section, Heading-Path, Text-Auszug |

### Epic C — Testdaten planen &amp; anlegen

| ID | Story | Akzeptanz |
|---|---|---|
| C1 | Als Tester möchte ich einen Testdaten-Plan erhalten (welche SAP-Objekte, mit welchen Werten, in welcher Reihenfolge) | Liste von `TestdataItem`s mit Object-Type, Field-Values, Order |
| C2 | Als Tester möchte ich den Plan freigeben oder ablehnen können (Approval-Gate) | Run pausiert in `awaiting_testdata_approval`, fortfahren nur nach Decision |
| C3 | Als Tester möchte ich, dass nach Freigabe Playwright-Scripts generiert und im Test-Mandanten ausgeführt werden | Ein Script pro `TestdataItem`, Ausführung sequentiell |
| C4 | Als Tester möchte ich bei Stuck-States Text-Logs sehen | Bei `stuck`: Last-Error, ausgeführte Steps, letzter erfolgreicher Wait/Click |
| C5 | Als Tester möchte ich bei Fehler folgende Optionen haben: Script editieren, mit Hint regenerieren, skippen, abort | UI bietet alle 4 Aktionen im `stuck`-State |

### Epic D — Dashboard &amp; Run-Monitoring

| ID | Story | Akzeptanz |
|---|---|---|
| D1 | Als Tester möchte ich alle Runs in einer Übersicht sehen | Tabelle mit Status, FS-Name, Owner, Start-Zeit, Filter/Sort |
| D2 | Als Tester möchte ich in einen aktiven Run live reinzoomen | SSE-Stream zeigt Step-Übergänge, LLM-Tool-Calls, Logs in Echtzeit |
| D3 | Als Tester möchte ich eine Approval-Inbox | Aggregierte Sicht auf alle wartenden Approvals quer über meine Runs |
| D4 | Als Tester möchte ich Run-Historie filtern können | Filter: Status, FS, Datum, Owner |

### Epic E — Konfiguration &amp; Betrieb

| ID | Story | Akzeptanz |
|---|---|---|
| E1 | Als Admin möchte ich LLM-Provider, Modell und Gateway-URL per Config einstellen | Config über `.env` / `pydantic-settings`, ohne Restart pro Run wechselbar |
| E2 | Als Admin möchte ich SAP-Verbindung sicher hinterlegen | Fiori-Launchpad-URL + Test-User in Settings, nur server-side |
| E3 | Als Admin möchte ich User mit lokalem Login anlegen | User-Mgmt-Page mit Create/Disable/Reset-Password |

---

## 4. Non-Functional Requirements

| Aspekt | Anforderung |
|---|---|
| **Concurrency** | Bis zu 5 parallele Runs (5–20 User mit gelegentlicher Überlappung) |
| **Run-Dauer** | Erwartung: 5–15 Minuten pro Run (abhängig von FS-Größe und Anzahl Testdaten-Items) |
| **Latency Dashboard** | Page-Load &lt; 1 s, Live-Update &lt; 500 ms |
| **Persistenz** | Alle Runs und Outputs bleiben dauerhaft erhalten (Soft-Delete) |
| **Cost-Awareness** | Pro Run LLM-Cost im Dashboard sichtbar (Token-Verbrauch × LiteLLM-Cost-Map) |
| **Reproduzierbarkeit** | LLM-Calls per VCR.py in Tests cassettierbar; Run-Replay aus DB möglich |
| **Portabilität DB** | SQLite-fähiges SQL-Schema, kein DB-spezifischer SQL-Operator |
| **Browser-Support** | Chromium-only für PoC (Playwright + Dashboard) |
| **UI-Sprache** | Englisch (multinationaler Konzern). FS-Dokumente können in Deutsch sein, das UI ist Englisch. Internationalisierung-Hook über `next-intl` vorgesehen für spätere Übersetzungen; in Phase 1 nur EN |

---

## 5. Architecture

### High-Level

```
┌──────────────────────────────────────────────────────────────────┐
│  Next.js Dashboard                                               │
│   FS-Upload  · Run-Übersicht · Approval-Inbox · Testcase-View   │
│   Excel/Word-Export · Script-Editor (Monaco)                    │
└──────────┬───────────────────────────────────────────────────────┘
           │  REST (Commands) + SSE (Stream: Run-Progress)
┌──────────▼───────────────────────────────────────────────────────┐
│  FastAPI Backend                                                 │
│                                                                  │
│  Workflow-Engine (Python-Pipeline)                              │
│    parse_fs → quality_check → testcase_gen → testdata_plan      │
│             → script_gen → script_execute → completed            │
│                                                                  │
│  Domain Services                                                │
│    FSParserService, QualityCheckService, TestcaseDesigner,      │
│    TestdataPlanner, ScriptGenerator, ScriptRunner               │
│                                                                  │
│  Persistence (SQLAlchemy + Alembic)                              │
└─────┬──────────────────┬──────────────────────┬─────────────────┘
      │                  │                      │
      ▼                  ▼                      ▼
┌─────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ Customer-   │  │ S/4HANA Fiori   │  │ SQLite (PoC) /  │
│ LLM-Gateway │  │ Launchpad       │  │ Postgres (Prod) │
│ (Anthropic, │  │ via Playwright  │  │                 │
│  OSS)       │  │ (headed/headless)│  │                 │
└─────────────┘  └─────────────────┘  └─────────────────┘
```

### Komponentenstruktur (Repo-Layout)

```
src/
  api/                  FastAPI Routes, SSE-Endpoint
  workflows/            Run-Orchestrator, Step-Implementierungen
  services/
    fs_parser.py        docx → strukturiertes FS-Modell
    quality_check.py    LLM-Call mit Instructor → FSQualityAssessment
    testcase_designer/  claude-agent-sdk-basierter Agent
    testdata_planner/   claude-agent-sdk-basierter Agent
    script_generator.py Playwright-Script-Codegen (deterministisch + LLM)
    script_runner.py    Playwright-Engine
  domain/               Pydantic-Models (FS, Testcase, Testdata, ...)
  db/                   SQLAlchemy-Modelle, Repositories, Alembic-Migrations
  auth/                 LocalAuthProvider, JWT-Handling
  config/               pydantic-settings, .env-Loading
  observability/        structlog-Setup, Health-Endpoints
frontend/
  app/                  Next.js App Router
  components/           shadcn/ui-Komponenten + custom
  lib/                  API-Client, SSE-Hook
tests/
  unit/                 Pure-Logic-Tests
  integration/          Step-Tests mit VCR.py
  fixtures/fs/          Anonymisierte FS-Beispiele
  llm_eval/             Golden-Set, optional CI
docs/superpowers/specs/ Specs (diese Datei)
```

### Datenfluss eines Runs (Sequenz)

1. **Upload**: User lädt `.docx` hoch → `FSDocument` persistiert, `Run` erzeugt im State `created`
2. **Start**: User klickt „Run starten" → Workflow-Engine startet, State → `parsing`
3. **Parse**: `FSParserService` extrahiert Sections/Headings → `FSDocument.parsed_structure` (JSON)
4. **Quality-Check**: `QualityCheckService` ruft LLM via LiteLLM + Instructor → `FSDocument.quality_assessment`. Bei Fail → State `rejected`
5. **Testcase-Gen**: `TestcaseDesigner`-Agent (claude-agent-sdk) erzeugt `Testcase`-Records mit `source_refs`. State → `awaiting_testcase_review`
6. **User reviewt** → State → `planning_testdata`
7. **Testdata-Plan**: `TestdataPlanner`-Agent erzeugt `TestdataPlan` + `TestdataItem`s. State → `awaiting_testdata_approval`
8. **User approves** → State → `generating_scripts`
9. **Script-Gen**: Pro `TestdataItem` wird ein Playwright-Script generiert (`ScriptVersion` source=`agent`, version_no=1)
10. **Execute**: `ScriptRunner` führt Scripts sequentiell aus. Bei Fehler → State `stuck`, `UnblockEvent` wartet auf User-Action
11. **Stuck-Resolution**: User wählt `edit` / `regen_with_hint` / `skip` / `abort`. Bei `edit`/`regen_with_hint` entsteht neue `ScriptVersion`. Run resumed
12. **Completion**: Alle Items `created` oder `skipped` → State `completed`

---

## 6. Tech Stack

### Backend (Python 3.12)

| Bereich | Library | Begründung |
|---|---|---|
| LLM-Provider-Abstraktion | `litellm` | Unified API, Customer-Gateway via `api_base`, Cost-Tracking |
| Strukturierte LLM-Outputs | `instructor` | Pydantic-Schema-Garantie, eliminiert manuelles JSON-Parsing |
| Agentic Tool-Use | `claude-agent-sdk` | Anthropic-native, beste UX für Tool-Use-Loops |
| Web-Framework | `fastapi` + `uvicorn` | Async, Pydantic-native, OpenAPI |
| Domain-Models | `pydantic` v2 | Standard |
| ORM + Migrations | `SQLAlchemy 2.x` + `alembic` | Standard, portabel SQLite ↔ Postgres |
| Browser-Automation | `playwright` (Python) | Industriestandard |
| docx-Parsing | `python-docx` (+ `unstructured` Fallback) | Heading-Extraktion + Fallback komplexe Layouts |
| Excel-Export | `openpyxl` | Standard |
| Auth | `fastapi-users` oder `authlib` | OIDC-Drop-in-Pfad |
| Retry/Resilience | `tenacity` | Standard |
| Logging | `structlog` | JSON-strukturiert |
| HTTP-Client | `httpx` | Async |
| Package-Mgmt | `uv` | Schnell, deterministisch |
| Lint/Type | `ruff`, `mypy` | Standard |
| Tests | `pytest`, `pytest-asyncio`, `VCR.py`, `factory-boy` | LLM-Cassettes für CI |

### Frontend (TypeScript)

| Bereich | Library |
|---|---|
| Framework | Next.js 15 (App Router) |
| Styling | Tailwind CSS |
| Komponenten | shadcn/ui |
| Server-State | TanStack Query |
| Live-Updates | EventSource (SSE) |
| Code-Editor | `@monaco-editor/react` (Stuck-State-Script-Editing) |
| Forms | `react-hook-form` + `zod` |

### Deployment

| Komponente | PoC | Customer-Deploy | Produkt |
|---|---|---|---|
| Container | Docker Compose | Docker Compose | Helm/k8s |
| DB | SQLite-Datei | Postgres-Container | Postgres-Managed |
| LLM-Gateway | Customer-Hosted | Customer-Hosted | Per-Customer-Config |

---

## 7. Run Lifecycle (State Machine)

### Run-States

| State | Bedeutung |
|---|---|
| `created` | Run angelegt, FS hochgeladen, nicht gestartet |
| `parsing` | docx wird strukturiert extrahiert |
| `quality_check` | LLM bewertet FS-Qualität |
| `rejected` | Quality unzureichend, Run beendet mit Report |
| `generating_testcases` | Agent generiert Testcases |
| `awaiting_testcase_review` | Testcases liegen vor, User reviewt |
| `planning_testdata` | Agent erstellt Testdaten-Plan |
| `awaiting_testdata_approval` | Human-Approval-Gate für Plan |
| `generating_scripts` | Playwright-Scripts werden generiert |
| `executing_scripts` | Scripts laufen gegen SAP |
| `stuck` | Agent festgefahren, wartet auf Unblock-Action |
| `completed` | Erfolgreich beendet |
| `failed` | Technischer Fehler |
| `aborted` | User-Cancel |

### Stuck-Resolution

Im `stuck`-State stehen folgende Aktionen zur Verfügung:

| Action | Effekt |
|---|---|
| `edit` | User editiert Script im Monaco-Editor → neue `ScriptVersion` (source=`user`) → Run resumed |
| `regen_with_hint` | User schreibt Kommentar (z. B. „Feld heißt anders") → Agent regeneriert mit Kontext + Error-Log → neue `ScriptVersion` (source=`regen`) |
| `skip` | `TestdataItem.status` = `skipped`, Run resumed mit nächstem Item |
| `abort` | Run → `aborted` |

### Cancel

Jeder Run kann zu jedem Zeitpunkt vom User abgebrochen werden. Bei aktivem Playwright-Script: sauberer Abbruch zwischen Aktionen (kein Mid-Click-Abbruch).

---

## 8. Data Model

### Entitäten

```
User                  (id, username, password_hash, role, created_at)
Run                   (id, user_id, fs_document_id, state, started_at, finished_at, error_message)
FSDocument            (id, filename, blob_path, parsed_structure[JSON], quality_assessment[JSON], uploaded_at)
Testcase              (id, run_id, title, body[JSON], source_refs[JSON], status, created_at)
TestcaseRevision      (id, testcase_id, body_snapshot[JSON], edited_by, edited_at)
TestdataPlan          (id, run_id, summary[JSON], created_at)
TestdataItem          (id, plan_id, sap_object_type, field_values[JSON], order_index, status)
PlaywrightScript      (id, testdata_item_id, current_version_id)
ScriptVersion         (id, script_id, version_no, source, code, parameters[JSON], hint_comment, created_at, created_by)
RunStep               (id, run_id, step_name, status, started_at, finished_at, input_ref[JSON], output_ref[JSON], llm_tokens, error_message)
Approval              (id, run_id, gate_name, decision, decided_by, decided_at, comment)
UnblockEvent          (id, run_id, script_version_id, action, comment, resulting_version_id, decided_at)
LLMCall               (id, run_id, run_step_id, model, provider, prompt, response, tokens_in, tokens_out, latency_ms, cost_estimate, called_at)
```

### Design-Prinzipien

- **JSON-Spalten** für strukturierte Outputs (`parsed_structure`, `body`, `field_values`, …) — keine Postgres-JSONB-spezifische SQL, damit SQLite-portabel
- **Append-only** für `RunStep`, `LLMCall`, `UnblockEvent` — Audit-Trail
- **Soft-Delete** (`deleted_at`) statt Hard-Delete
- **`Testcase.source_refs`** → Traceability (Story B4): zeigt auf `FSDocument`-Section
- **`ScriptVersion`** statt In-place-Update — volle Historie der Iterationen

### Indexes (PoC)

- `Run.state`, `Run.user_id`, `Run.created_at` — für Run-Listing/Filter
- `RunStep.run_id`, `LLMCall.run_id` — für Detail-View
- `Approval.run_id` + Status-Filter — für Approval-Inbox

---

## 9. API Surface (high-level)

### REST

| Methode | Pfad | Zweck |
|---|---|---|
| `POST` | `/api/auth/login` | Lokal-Login |
| `POST` | `/api/fs/upload` | docx hochladen |
| `POST` | `/api/runs` | Run erzeugen (mit `fs_document_id`) |
| `GET` | `/api/runs` | Liste mit Filter |
| `GET` | `/api/runs/{id}` | Run-Detail inkl. Testcases, Plan, Scripts |
| `POST` | `/api/runs/{id}/approve` | Approval-Gate-Decision (gate_name + decision) |
| `POST` | `/api/runs/{id}/abort` | Run abbrechen |
| `POST` | `/api/runs/{id}/unblock` | Stuck-Resolution (Body: `action` ∈ {`edit`, `regen_with_hint`, `skip`, `abort`}, optional `code` für `edit`, `comment` für `regen_with_hint`). Erzeugt bei `edit`/`regen_with_hint` atomar eine neue `ScriptVersion` + `UnblockEvent` |
| `PATCH` | `/api/runs/{id}/testcases/{tc_id}` | Testcase editieren |
| `GET` | `/api/runs/{id}/export?format=xlsx\|docx` | Export |
| `GET` | `/healthz`, `/readyz` | Liveness/Readiness |

### SSE

| Methode | Pfad | Zweck |
|---|---|---|
| `GET` | `/api/runs/{id}/stream` | Live-Events: state-changes, tool-calls, logs |

---

## 10. Adapter Strategy

### Wo abstrahiert wird, wo nicht

| Bereich | Abstraktion | Begründung |
|---|---|---|
| LLM-Provider | **Keine eigene** — direkt LiteLLM | LiteLLM ist bereits die Abstraktion |
| Structured LLM-Output | Keine eigene — direkt Instructor | Library macht es |
| Auth | `AuthProvider`-Protocol | OIDC-Drop-in Phase 2 |
| docx-Parser | `DocParser`-Protocol | PDF/Confluence später, gleiche Form |
| SAP-Interaktion | **Keine eigene in Phase 1** | Phase 1 ist immer Playwright-Script-Generation. Erst Phase 2 mit OData macht ein `SAPClient`-Interface sinnvoll |
| Repository | Eine Repo-Klasse pro Aggregate-Root | Standard, keine Über-Abstraktion |

### `AuthProvider`-Protocol

```python
class AuthProvider(Protocol):
    async def authenticate(self, credentials: Credentials) -> AuthResult: ...
    async def get_user_from_token(self, token: str) -> User | None: ...
```

Impl. Phase 1: `LocalAuthProvider` (bcrypt + JWT via fastapi-users).
Impl. später: `OIDCAuthProvider` (Entra/Keycloak via authlib).

### `DocParser`-Protocol

```python
class DocParser(Protocol):
    def parse(self, blob: bytes, filename: str) -> ParsedDocument: ...
```

Impl. Phase 1: `PythonDocxParser` (+ `UnstructuredParser` als Fallback).

---

## 11. Error Handling &amp; Observability

### Fehler-Klassen

| Klasse | Beispiel | Behandlung |
|---|---|---|
| **Transient (Infra)** | LLM-Gateway 502, DB-Connection-Drop | `tenacity` Retry mit exponentiellem Backoff, max 3 Versuche, dann Step → `failed` |
| **Semantic (LLM-Output)** | Instructor-Schema-Fail, JSON-Parse-Error | Instructor Auto-Retry (max 2) mit Error-Feedback im Prompt |
| **Execution (Playwright)** | Element nicht gefunden, Timeout, SAP-Validierung | Run → `stuck`, **kein Auto-Retry**, User entscheidet |
| **User-Input** | Korrupte docx, falscher Filetype | Sofortige Ablehnung am Upload, kein Run angelegt |

### Prinzipien

- Kein Auto-Retry für Playwright (partial state in SAP würde verschlimmern)
- Fail-fast statt Fail-quiet — keine stillen Defaults
- Jeder Fehler hat `run_step_id`-Bezug → Trace zu Prompt via `LLMCall`
- User-Facing-Errors sind menschlich (kein Stacktrace), enthalten „was passiert ist + was du tun kannst"

### Logging

- `structlog` JSON-Format, ein Event pro Zeile
- Pflicht-Felder: `timestamp`, `level`, `event`, `run_id`, `step_name`, `user_id`
- Keine LLM-Responses ins Log (die landen in `LLMCall`-Tabelle)
- Keine Passwörter, keine PII außerhalb gewollter Audit-Records

### Metriken

- Aus DB query-bar — kein eigenes Prometheus für Phase 1
- Dashboard-„Stats"-Page: Runs pro Status, Ø-Dauer pro Step, LLM-Tokens-Total, Cost-Estimate
- Cost-Quelle: `LLMCall.tokens_in/out` × LiteLLM-Cost-Map

### Health-Endpoints

- `GET /healthz` — Liveness (immer 200 wenn Prozess läuft)
- `GET /readyz` — Readiness (prüft DB-Connection + LLM-Gateway-Reachability)

### LLM-Tracing

- Phase 1: `LLMCall`-Tabelle reicht
- Phase 2: Optional Langfuse self-hosted (LiteLLM-native Integration)

---

## 12. Security

### PoC-Level

| Bereich | Phase 1 |
|---|---|
| **Auth** | Lokal: bcrypt für Passwörter, JWT (8h Lebensdauer) |
| **Secrets** | `.env` lokal (gitignored), `pydantic-settings` |
| **API-Keys** | Server-side only |
| **CORS** | Whitelist auf konkrete Dashboard-URL |
| **Upload-Validation** | File-size 10 MB, MIME + Magic-Bytes-Check für `.docx` |
| **Rate-Limiting** | `slowapi` auf `/runs` POST, `/fs/upload` |
| **Audit-Logs** | `decided_by` auf Approvals/UnblockEvents, `User.last_login` |
| **SAP-Credentials** | Nur Test-Mandant, Pre-Check `Mandant != PRODUKTION` |
| **Playwright-Isolation** | Im Backend-Prozess (PoC) — Sandbox/Container Phase 2 |

### Prompt-Injection-Verteidigung

FS-Dokumente sind User-Uploads und werden von LLMs verarbeitet — Prompt-Injection-Risiko ist real:

1. **System-Prompt und User-Prompt strikt getrennt.** FS-Inhalt steht im User-Prompt mit Frame-Tags (`<fs_content>…</fs_content>`)
2. **Strukturierte Outputs erzwingen** via Instructor — Agent kann nicht „frei laufen", muss in Pydantic-Schema antworten
3. **Human-Approval ist die Sicherheits-Grenze** — selbst bei kompromittiertem Prompt kann der Agent keine SAP-Operation auslösen ohne Freigabe
4. **Playwright-Scripts** sind kein arbitrary Python: vor Execution wird das Script geparst (AST) und nur erlaubte Calls (Playwright-API + bekannte stdlib) zugelassen

---

## 13. Testing Strategy

### Test-Layer

| Layer | Was | Tool | Frequenz |
|---|---|---|---|
| Unit | Pure Logik: parsing, validators, state-transitions, repositories | `pytest` + SQLite in-memory | Jeder Commit |
| Integration (cassetted) | Workflow-Steps mit LLM-Calls aus VCR-Cassettes | `pytest` + `VCR.py` | Jeder Commit |
| LLM-Eval (Golden-Set) | Qualität auf 5–10 echten FS-Beispielen mit echten LLM-Calls | `pytest -m llm_eval` | On-Demand / nightly |
| Frontend E2E | Dashboard-Flows: upload → approve → export | `playwright` (TS) gegen Backend mit gestubbten LLM | Vor Release |
| Smoke gegen SAP | Manuell: ein Testdaten-Anlage-Flow gegen Test-Mandant | Mensch | Vor Demo |

### Coverage-Ziele

- Unit + Integration: ≥ 70% Line-Coverage
- Workflow-State-Transitions: **100%** (kritisch)
- LLM-Prompt-Builder: **100%** (Input-Korrektheit)

### Was nicht getestet wird

- LiteLLM / Anthropic-SDK Internals
- Playwright selbst
- Pydantic-Validierung
- FastAPI-Routing-Internals

### CI-Pipeline

```
1. ruff format --check && ruff check
2. mypy src/
3. pytest -m "not llm_eval and not slow"
4. pytest -m llm_eval                      [optional, push to main / nightly]
5. cd frontend && pnpm lint && pnpm typecheck && pnpm build
6. E2E-Suite via Playwright                [separate Job]
```

---

## 14. Configuration

Konfigurations-Schlüssel (via `pydantic-settings`, `.env`-Loading):

| Schlüssel | Beispiel | Zweck |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./app.db` / `postgresql+psycopg://…` | DB-Connection |
| `LLM_GATEWAY_URL` | `https://llm.customer.local/v1` | Customer-Gateway-Base |
| `LLM_GATEWAY_KEY` | `sk-…` | API-Key |
| `DEFAULT_LLM_MODEL` | `claude-sonnet-4-6` | Default für Quality-Check etc. |
| `AGENT_LLM_MODEL` | `claude-opus-4-7` | Default für Agentic-Steps |
| `FIORI_LAUNCHPAD_URL` | `https://sap-test.customer.local/sap/bc/ui2/flp` | SAP-Login-URL |
| `FIORI_TEST_USER` / `FIORI_TEST_PASSWORD` | … | SAP-Test-Credentials |
| `FIORI_FORBIDDEN_CLIENTS` | `100,200` | Mandanten-Allow-List inverse |
| `JWT_SECRET` | … | Auth |
| `UPLOAD_MAX_BYTES` | `10485760` | 10 MB |
| `CORS_ORIGINS` | `http://localhost:3000` | Dashboard-URL |

---

## 15. Phase 2+ Outlook (informational)

Folgende Erweiterungen sind explizit für nach Phase 1:

- **Test-Execution**: Tatsächliche Durchführung der UAT-Cases gegen Build
- **Solution-Manager-Integration**: Testpläne und Defects in Solman
- **Worksoft-Certify-Export**: Testcases in Worksoft-konsumierbarem Format
- **OData-Adapter** für SAP (Bulk-Performance, parallelisierbar) — dann macht `SAPClient`-Interface Sinn
- **Container-Sandbox** für Playwright-Execution
- **OIDC-Auth** (Entra ID / Keycloak)
- **Multi-Tenancy** (Postgres mit Tenant-ID + Row-Level-Security)
- **Vector-Search** über FS-Historie für Cross-FS-Referenzen (pgvector)
- **Langfuse self-hosted** für LLM-Tracing
- **Multi-Agent-Orchestrierung** ggf. via LangGraph, falls Komplexität steigt
- **Live-Browser-Use-Variante (ii)** falls Apps zu dynamisch für Script-Gen werden
- **PDF / Confluence / SharePoint** als zusätzliche FS-Quellen

---

## 16. Open Questions

| # | Frage | Wann zu klären |
|---|---|---|
| OQ-1 | S/4HANA-Variante (Cloud vs On-Prem) — beeinflusst Netzwerk-Topologie | Vor Customer-Deployment |
| OQ-2 | Konkrete SAP-Test-Mandant-Verfügbarkeit | Vor Demo |
| OQ-3 | LLM-Gateway-Endpoint-Format (Anthropic-API vs OpenAI-kompatibel) — beide werden unterstützt, aber wir konfigurieren je nach Modell | Bei Setup beim Kunden |
| OQ-4 | Konkrete Liste von SAP-Geschäftsobjekten für Phase 1 (welche Stammdaten überhaupt) | Ergibt sich aus ersten FS-Beispielen |
| OQ-5 | Worksoft-Format-Mapping (für Phase-2-Vorbereitung dokumentieren) | Vor Phase 1 Ende |
