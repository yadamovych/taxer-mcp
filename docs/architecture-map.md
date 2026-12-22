---
status: current
mode: current            # current (brownfield scan) | greenfield-bootstrap (target foundation)
updated_at: 2026-12-04
reflects_commit: 6a3fb75
# machine-readable keys — filled by survey from the explorer's findings; "" = unknown, NEVER guessed.
# implement's command-detection cascade reads test_cmd/lint_cmd right after the settings override.
language: "python 3.11"
build_cmd: ""
test_cmd: "uv run pytest"
lint_cmd: ""
migration_tool: ""
frontend: ""
---

# Architecture map — taxer-mcp

> The **current** architecture (what exists today), produced by `survey` and read by
> specify / design / data-model / implement. Refresh with `survey` when the repo drifts past
> `reflects_commit`. This is generated; a hand-maintained `docs/architecture.md`, if present, is
> authoritative and reconciled below — not replaced.

## Stack

- Language / runtime: Python `>=3.11` (`pyproject.toml:6`). CI installs Python `3.11` (`.github/workflows/tests.yml:14`). The patch version is not pinned.
- Package: `taxer-mcp` `0.1.0` (`pyproject.toml:2-3`, `src/taxer_mcp/__init__.py:3`). Console script `taxer-mcp = taxer_mcp.server:main` (`pyproject.toml:13-14`).
- Frameworks, locked in `uv.lock`: `mcp` 2.2.0 (`uv.lock:308-309`, constraint `mcp>=2,<3` at `pyproject.toml:8`), `httpx2` 2.13.1 (`uv.lock:237-238`), `pydantic` 2.13.5 (`uv.lock:385-386`). Dev: `pytest` 9.1.1 (`uv.lock:534-535`). Automation group, not imported by the server: `pypdf` 6.21.1 (`uv.lock:525-526`).
- Build / test / lint: there is no invoked build command. The build backend is hatchling (`pyproject.toml:24-26`), and nothing in CI or the README runs a build. Setup is `uv sync` (`README.md:35`). Tests are `uv run pytest` (`README.md:113`, `.github/workflows/tests.yml:15`), with `testpaths = ["tests"]` (`pyproject.toml:28-29`). No lint command is configured. Invoice-check deps install with `uv sync --group automation` (`README.md:121`).

## C4 — system as it is

```mermaid
C4Container
    title Current containers - taxer-mcp
    Person(operator, "Operator", "Runs an MCP client and supplies the Taxer session cookie")
    Container(server, "taxer-mcp", "Python 3.11, MCP stdio", "Tools for documents, accounts, operations, and print templates")
    System_Ext(taxer, "Taxer.ua", "Internal finance HTTP API")
    System_Ext(converter, "PDF converter", "Turns filled HTML into PDF bytes")
    Rel(operator, server, "Calls tools over stdio")
    Rel(server, taxer, "HTTPS with the session cookie")
    Rel(server, converter, "HTTPS with a converter token, no cookie")
```

## Module inventory

| Module | Path | Layers | Wired at | Responsibility |
|---|---|---|---|---|
| server | `src/taxer_mcp/server.py` | flat module, no layer dirs | `src/taxer_mcp/server.py:25` creates `MCPServer`; tools use `@mcp.tool()` from `src/taxer_mcp/server.py:51`; `main` runs stdio at `src/taxer_mcp/server.py:594` | MCP tools, env, and the process entry point |
| client | `src/taxer_mcp/client.py` | flat module | constructed in `get_client` at `src/taxer_mcp/server.py:28` | Sync HTTP client for taxer.ua |
| models | `src/taxer_mcp/models.py` | flat module | imported by the server at `src/taxer_mcp/server.py:15` | Pydantic payloads, document types, `build_document` |
| template_pdf | `src/taxer_mcp/template_pdf.py` | flat module | imported at `src/taxer_mcp/server.py:13`; called from `export_document_pdf` at `src/taxer_mcp/server.py:459` | Merge-field fill, stylesheets, PDF converter call, then upload of filled HTML |
| tests | `tests/` | pytest modules plus `tests/fixtures/` | `tests/test_tools.py:37` builds a client with `httpx2.MockTransport` and patches `get_client` | Offline tests of tools and PDF export |
| scripts | `scripts/` | CLI scripts, not imported by the server | `README.md:119` and `README.md:121` | Billing-period dates and invoice PDF checks |

## Conventions (cited — the rules a new feature must match)

- **Module wiring / registration:** one process-wide `MCPServer("taxer")`. Each tool is a function with `@mcp.tool()`. The body closes over a client and runs through `_call`. — `src/taxer_mcp/server.py:25`, `src/taxer_mcp/server.py:41`, `src/taxer_mcp/server.py:51`
- **Error handling:** `TaxerError` is the client error. HTTP failures become `TaxerError`. `_call` lets `ToolError` through and wraps `TaxerError` and `ValueError` as `ToolError`. Bad arguments raise `ToolError` before a client call. — `src/taxer_mcp/client.py:53`, `src/taxer_mcp/client.py:407`, `src/taxer_mcp/server.py:45`
- **IDs:** integers assigned by Taxer. `CreatedEntity.id` is an `int`. Create tools return `{"id": created.id}`. A profile `id` is the `user_id` later tools require. There is no local id generator. — `src/taxer_mcp/models.py:237`, `src/taxer_mcp/server.py:500`, `README.md:11`
- **Persistence / DB access:** no database. The only store is Taxer over HTTP. The cookie must include `PHPSESSID`, `session_key`, `session_hash`, and `session_key_hash`. Transient 502, 503, 504, transport, and timeout errors are retried up to three times. — `src/taxer_mcp/client.py:40`, `src/taxer_mcp/client.py:43`, `src/taxer_mcp/client.py:99`
- **Migrations:** none. `pyproject.toml` has no migration dependency, and the repo has no migrations directory. — `pyproject.toml:7`
- **Tests:** pytest with `httpx2.MockTransport`, JSON fixtures, and a monkeypatch of `taxer_mcp.server.get_client`. Live Taxer is not called. The registered tool set is asserted by name. — `tests/test_tools.py:37`, `tests/test_tools.py:48`, `README.md:115`
- **Inter-module communication:** in-process calls from a tool to `TaxerClient`, or from `export_document_pdf` to `template_pdf.export_document_pdf`. Taxer HTTP uses `httpx2`. The PDF converter is a separate POST. The session cookie is not sent. Auth is `X-Taxer-Converter-Token`. The URL override is `TAXER_PDF_CONVERTER_URL`. — `src/taxer_mcp/server.py:459`, `src/taxer_mcp/template_pdf.py:90`, `src/taxer_mcp/client.py:326`
- **UI / styling:** no frontend. The process speaks MCP over stdio. — `src/taxer_mcp/server.py:595`

## Datastores

| Store | Engine | Accessed via | Notes |
|---|---|---|---|
| Taxer.ua | remote HTTP API, not a database in this repo | `TaxerClient` in `src/taxer_mcp/client.py` | Session cookie from the environment. Default base URL `https://taxer.ua` (`src/taxer_mcp/server.py:35`). |
| Local PDF file | filesystem | `src/taxer_mcp/server.py:473` | Caller path or a temp file. Not a datastore. The filled HTML, not the PDF bytes, is what `upload_file` stores on the document (`src/taxer_mcp/template_pdf.py:136`). |

## Frontend / UI foundation

<!-- N/A: no frontend -->

No web, mobile, or desktop UI. `frontend` is `""`. New work does not add a component library, tokens, or a styling approach.

## Where things live / closest precedents

- A new Taxer read or create tool → `src/taxer_mcp/server.py`, modelled on `list_documents` / `create_invoice` (`src/taxer_mcp/server.py:65`, `src/taxer_mcp/server.py:232`). Validate with `ToolError`, call `TaxerClient` inside `_call`, add the HTTP path in `src/taxer_mcp/client.py`, and add a pydantic model in `src/taxer_mcp/models.py` when the payload is structured. Accounts and operations repeat the same page-list plus get shape (`src/taxer_mcp/server.py:137`).
- A print-template change → `list_print_templates`, `create_print_template`, and `update_print_template` (`src/taxer_mcp/server.py:340`). Client paths are `api2/finances/template/load`, `create`, `update`, `load_data`, and `load_public_data` (`src/taxer_mcp/client.py:266`). Allowed template types are `PRINT_TEMPLATE_TYPES` (`src/taxer_mcp/models.py:12`). A public standard template is rejected in the tool (`src/taxer_mcp/server.py:425`).
- A filled-page or PDF change → `export_document_pdf` (`src/taxer_mcp/server.py:437`) and `template_pdf.export_document_pdf` (`src/taxer_mcp/template_pdf.py:110`). The order is load template data, load the saved layout, fill, convert, then upload the filled HTML.
- A check that is not an MCP tool → `scripts/`, modelled on `scripts/validate_invoice_pdf.py`. It is not registered on the server.

## Constraints & known tech-debt

- Taxer publishes no public API. This server calls the same internal endpoints as py-taxer-api and sends the session cookie only to `taxer.ua`. Do not probe undocumented endpoints. — `README.md:5`, `README.md:26`
- `TAXER_COOKIE` is required and must not be printed. — `src/taxer_mcp/server.py:29`, `AGENTS.md`
- Document tools accept `contract`, `invoice`, and `act` only. Waybill, check, and the other print-template types are not document tools in this version. Update and delete of documents are not implemented. — `src/taxer_mcp/models.py:10`, `README.md:26`
- `export_document_pdf` always stores the filled template on the document after building the PDF. — `src/taxer_mcp/template_pdf.py:121`, `README.md:24`
- Tests must keep mocking HTTP. A new tool is expected to appear in the registered-name set. — `tests/test_tools.py:48`, `README.md:115`
- No lint command and no migration tool. `implement` must treat `lint_cmd` and `migration_tool` as unknown, not invent a linter or a database.

## Reconciliation with the authored architecture doc

No authored architecture doc. `docs/architecture.md`, `ARCHITECTURE.md`, root `CLAUDE.md`, and `docs/adr/` are absent. This map is the current reference.

`README.md` and `AGENTS.md` are operational notes, not an architecture doc. They match this map: stdio MCP, cookie session, mocked tests, and the print-template plus PDF export flow.
