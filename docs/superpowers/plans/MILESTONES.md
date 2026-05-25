# Phase 1 — Milestone Roadmap

**Erstellt:** 2026-05-25
**Bezug:** [`../specs/2026-05-25-agentic-sap-testing-design.md`](../specs/2026-05-25-agentic-sap-testing-design.md)

Phase 1 wird in 6 Milestones umgesetzt. Jeder Milestone produziert demo-fähige, in sich testbare Software. Pläne werden **pro Milestone einzeln** geschrieben, sodass Erkenntnisse aus dem vorherigen Milestone in den folgenden einfließen können.

## Milestone-Übersicht

| # | Milestone | Plan-Dokument | Status |
|---|---|---|---|
| **M1** | Backbone | [`2026-05-25-m1-backbone.md`](./2026-05-25-m1-backbone.md) | Planning |
| **M2** | FS-Pipeline | _to be written_ | Pending |
| **M3** | Testcase-Generation | _to be written_ | Pending |
| **M4** | Testdata-Plan + Approval | _to be written_ | Pending |
| **M5** | Playwright-Script-Gen + Execute | _to be written_ | Pending |
| **M6** | Polish + Observability | _to be written_ | Pending |

---

## M1 — Backbone

**Ziel:** Lauffähiges Grundgerüst von Backend + Frontend mit lokaler Authentifizierung.

**Demo-Kriterium am Ende von M1:**
- User kann sich am Dashboard einloggen (lokale Auth)
- Leeres Dashboard wird angezeigt
- `/healthz` und `/readyz` antworten korrekt
- Docker-Compose startet API + Dashboard

**Umfasst:**
- Python-Backend-Skeleton (FastAPI + uv)
- SQLite + SQLAlchemy 2.x async + Alembic
- Lokale Auth (bcrypt + JWT) mit `AuthProvider`-Protocol
- Next.js 15 Frontend mit Tailwind + shadcn/ui
- Login-Page + leeres Dashboard
- structlog-basiertes Logging
- Health-Endpoints
- Docker-Compose für local Dev
- Test-Backbone (pytest, conftest, in-memory SQLite)

**Spec-Bezug:** Stories E3 (User-Mgmt), Sections 5 (Architecture), 8 (Data Model — User-Entity), 10 (Adapter — AuthProvider), 12 (Security — Auth)

---

## M2 — FS-Pipeline

**Ziel:** FS-Upload, Parsing und Quality-Check funktionieren End-to-End.

**Demo-Kriterium am Ende von M2:**
- User lädt `.docx` hoch, Run startet
- System extrahiert FS-Struktur (python-docx)
- LLM-Call via LiteLLM + Instructor liefert Quality-Assessment
- Bei niedriger Qualität: Run endet in `rejected` mit Report
- Dashboard zeigt FS-Struktur, Quality-Score und Reject-Report

**Umfasst:**
- Run-Entity + Run-State-Machine (Teil: `created` → `parsing` → `quality_check` → `rejected` oder `generating_testcases`)
- FSDocument-Entity + Blob-Storage
- `DocParser`-Protocol + PythonDocxParser-Impl. + Unstructured-Fallback
- LiteLLM-Integration mit Customer-Gateway-Konfiguration
- Instructor-basierte Quality-Assessment-Pipeline
- RunStep + LLMCall Audit-Tabellen
- SSE-Streaming für Run-Progress
- Upload-Page im Dashboard
- Run-Detail-Page mit FS-Struktur + Quality-View
- Tests mit VCR.py für LLM-Cassettes

**Spec-Bezug:** Stories A1-A4, Section 7 (Run Lifecycle), Section 11 (Error Handling — Transient + Semantic)

---

## M3 — Testcase-Generation

**Ziel:** Agent generiert Testcases mit Traceability, User kann reviewen + exportieren.

**Demo-Kriterium am Ende von M3:**
- Nach erfolgreichem Quality-Check generiert `TestcaseDesigner` (claude-agent-sdk) Testcases
- Source-Refs zeigen pro Testcase die zugrundeliegende FS-Stelle
- Dashboard ermöglicht inline-Edit, Approve/Reject pro Case
- Excel und Word-Export der Testcases funktionieren
- Run-State läuft bis `awaiting_testcase_review` → `planning_testdata`

**Umfasst:**
- Testcase + TestcaseRevision Entities
- `TestcaseDesigner`-Agent via claude-agent-sdk
- Approval-Gate `awaiting_testcase_review` + UI
- Testcase-View mit Source-Ref-Hover (Traceability B4)
- Testcase-Inline-Editor (shadcn-Form)
- Excel-Export via openpyxl
- Word-Export via python-docx
- Approval-API + UI
- Agent-Trace-Streaming via SSE (tool-calls visible)

**Spec-Bezug:** Stories B1-B4, Section 7 (Run Lifecycle), Section 10 (Adapter — keiner für LLM, nur Instructor + claude-agent-sdk)

---

## M4 — Testdata-Plan + Approval

**Ziel:** Agent plant Testdaten, User approves, kein Code-Execution-Schritt.

**Demo-Kriterium am Ende von M4:**
- Nach Testcase-Approval generiert `TestdataPlanner` einen strukturierten Plan
- Plan listet SAP-Objekt-Typen mit Field-Values und Order
- Approval-Gate `awaiting_testdata_approval` + Decision-UI
- Approval-Inbox-Page zeigt alle wartenden Approvals
- Plan ist exportierbar als JSON/Markdown (Vorbereitung M5)

**Umfasst:**
- TestdataPlan + TestdataItem Entities
- `TestdataPlanner`-Agent via claude-agent-sdk
- Approval-Inbox-Page (D3)
- Plan-View mit Edit-Möglichkeit pro Item
- Approval-API für `awaiting_testdata_approval`
- Run-State läuft bis `awaiting_testdata_approval` → `generating_scripts` (NOOP in M4)

**Spec-Bezug:** Stories C1-C2, D3, Section 7 (Run Lifecycle)

---

## M5 — Playwright-Script-Gen + Execute

**Ziel:** Scripts werden generiert und gegen SAP ausgeführt, inkl. Stuck-Resolution.

**Demo-Kriterium am Ende von M5:**
- Pro TestdataItem wird ein Playwright-Script generiert (ScriptVersion v1, source=agent)
- ScriptRunner führt Scripts sequentiell aus
- Bei Fehler: State `stuck`, Text-Log sichtbar
- User kann via UI: `edit` (Monaco-Editor), `regen_with_hint` (Comment-Field), `skip`, `abort`
- Bei `edit`/`regen_with_hint` entsteht neue ScriptVersion, Run resumed
- Run-State läuft bis `completed`

**Umfasst:**
- PlaywrightScript + ScriptVersion Entities
- UnblockEvent Entity
- ScriptGenerator-Service (Agent-basiert)
- ScriptRunner-Service (Playwright Python)
- AST-Validierung der Scripts vor Execution
- Stuck-State + 4 Unblock-Actions
- Monaco-Editor im Frontend
- SAP-Test-Mandant-Pre-Check (`Mandant != PRODUKTION`)
- Run-Detail mit Live-Tool-Call-Stream

**Spec-Bezug:** Stories C3-C5, Section 7 (Stuck-Resolution), Section 12 (Playwright-Sandbox-Light)

---

## M6 — Polish + Observability

**Ziel:** Production-PoC-Reife — Cost-Tracking, Stats, Logging, Filter, UX-Politur.

**Demo-Kriterium am Ende von M6:**
- Stats-Dashboard zeigt Runs nach Status, Ø-Dauer pro Step, LLM-Tokens, Cost
- Run-Listing hat Filter (Status, FS, Datum, Owner)
- structlog produziert JSON-Logs mit Korrelation
- Run-Replay-View aus DB
- README + Setup-Doku für Customer-Deployment
- Optional: Migration auf Postgres-Setup (PoC verbleibt SQLite)

**Umfasst:**
- Stats-Page (D-Stories ergänzen)
- Run-Filter (D4)
- Cost-Tracking-Aggregation aus LLMCall-Tabelle
- structlog-Korrelation per `run_id`/`step_name`
- README, .env.example, Setup-Doku
- Postgres-Migration testen (CI mit beiden DBs)

**Spec-Bezug:** Stories D1, D2, D4, Sections 11 (Observability), 14 (Configuration)

---

## Update-Hinweise

- Diese Datei wird nach Abschluss jedes Milestones aktualisiert (Status-Spalte, ggf. Scope-Anpassungen)
- Wenn ein Milestone splittet oder mergt, Original-Vorschlag mit Strikethrough behalten und Begründung notieren
- Neue Erkenntnisse, die folgende Milestones beeinflussen, hier dokumentieren
