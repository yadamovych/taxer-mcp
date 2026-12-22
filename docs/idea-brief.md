---
status: Draft
owner: unassigned
updated_at: 2026-12-04
depth: medium
---

# Idea brief — template-preview

## 1. Raw idea

create idea:
template preview

Create and update already accept fields and emit merge-field HTML in [template_pdf.py](src/taxer_mcp/template_pdf.py). What is still missing is a way to see the variable names and the filled page before a write.
**list_template_fields.** Call the existing load_template_data for one document and return each key plus whether the value is a list. Do not snapshot a live response into the repo. The editor's static catalog has 116 name / displayName / multiple entries (customer, bank, account, invoice, act, and line items). Names ending in Tf are the foreign-language versions. Prefer the keys returned for the document over copying that catalog into git.
**get_print_template.** Wrap the existing load_print_template so the agent can read one layout. The response stays in the chat. It is not copied into git.
**preview_print_template.** Fill HTML with load_template_data and return the filled HTML. Optionally run the existing PDF converter and skip upload_file, so a draft is not stored on the document.

## 2. Problem

The agent can already create and update a print template, including merge-field HTML, and can export a PDF. Export stores the filled template on the document. There is no tool that shows the variable names for one document, returns one saved layout, or shows the filled page without that store.

Owner-reported problem and desired outcome: see the variable names and the filled page before a write, and do not store a draft on the document.

Source-verified in this checkout: `create_print_template` and `update_print_template` accept `fields` and append merge-field HTML (`src/taxer_mcp/server.py`, `_template_html` and `_updated_template_html`). `export_document_pdf` loads document values, fills the saved layout, converts to PDF, then calls `upload_generated_file` (`src/taxer_mcp/template_pdf.py`, `export_document_pdf`). The client method is `load_document_template_data`; it calls `api/finances/document/load_template_data` (`src/taxer_mcp/client.py`). No server tool named `list_template_fields`, `get_print_template`, or `preview_print_template` exists.

## 3. Users

The actor named in the idea is the agent using this MCP server, preparing a print layout against one existing document. The person directing that agent needs the names and the filled page without a generated file landing on the document. Owner-reported. No other stakeholder identified.

## 4. Why now

No deadline established. The owner reports that create and update already write layouts, and the remaining gap is seeing names and the filled page before a write.

## 5. Out of scope

The first four constraints are the owner's words in §1. The rest were accepted in this interview:

- Do not commit a snapshot of a live template-data response.
- Do not copy the editor catalog into git. The owner reports 116 `name` / `displayName` / `multiple` entries (customer, bank, account, invoice, act, and line items), and that names ending in `Tf` are the foreign-language versions. Prefer keys returned for the document.
- The `get_print_template` response stays in the chat. It is not copied into git.
- Preview does not call `upload_file`, so a draft is not stored on the document.
- Preview fills HTML the caller supplies. It does not load a saved template. Accepted by the owner on 2026-12-04. The filled page can be seen before `create_print_template` or `update_print_template`.
- Preview matches both export artifacts. Accepted by the owner on 2026-12-04. The HTML result is the body-only HTML export stores (`editor_html` of the filled body, no style block). When a PDF is requested, it is converted from the same styled document HTML export sends to the converter (`build_document_html` plus the stylesheets). This accepts the recommendation. It is not evidence that Taxer previews this way.
- A missing template key stays blank, the same as an empty value. Accepted by the owner on 2026-12-04. The rendered page matches export. The `data-name` attribute still carries the name in the HTML string. Showing the unresolved name on the page was rejected because it would make preview and export disagree.
- List-or-not describes the one document that was loaded. Accepted by the owner on 2026-12-04. It is not the editor catalog's `multiple` flag and it is not a promise about the next document. Requiring a document that already has line items was rejected.
- Create, update, and export stay as they are. The raw idea calls them the part that already writes, and names the missing piece as the read and the preview. Export still stores the filled file on the document.

Existing contract to preserve, source-verified in `src/taxer_mcp/models.py`: document tools accept `contract`, `invoice`, and `act`. Print-template types also include waybill, check, NDS, and foreign types. This change does not add those document types.

The catalog count and the `Tf` rule are owner-reported. A search of this repo found `displayName` only as the HTML attribute written by `merge_field_html`, not as a stored catalog. The count is unused because the catalog stays out of git.

## 6. Risks

Weakest remaining assumption: a document with no line-item lists will not teach the agent which keys repeat. The owner accepted that limit. The check is another `list_template_fields` call on a document that has line items. Do not commit that response. Not an observed incident.

Accepted decisions are owner selections. They are not evidence that Taxer previews unsaved HTML, or that a missing key is blank in the cabinet.

| Claim | Class | Source | Finding / limit |
|---|---|---|---|
| Create and update already emit merge-field HTML from `fields` | source-verified | `src/taxer_mcp/server.py` `_template_html`, `_updated_template_html` | Inspected this checkout. No revision recorded. |
| PDF export stores filled HTML on the document | source-verified | `src/taxer_mcp/template_pdf.py` `export_document_pdf`; `src/taxer_mcp/client.py` `upload_generated_file` posts `api/finances/document/upload_file` | Same checkout. |
| No list, get, or preview tool exists | source-verified | `src/taxer_mcp/server.py` tool definitions | Names above are absent. |
| Editor catalog has 116 entries; `Tf` means foreign-language | owner-reported | §1 | Not in this repo. Not fetched from Taxer. |
| Preview must skip `upload_file` | owner-reported | §1 | Stated intent, not a measured failure. |
| Export builds three strings | source-verified | `src/taxer_mcp/template_pdf.py` `export_document_pdf`: `fill_template`, then `build_document_html` for the converter, then `editor_html` (body, no CSS) for upload. `tests/test_template_pdf.py` asserts the upload starts with `<body>`, contains the filled value, and has no `<style>` | Owner chose: HTML result is the stored body; optional PDF uses the styled converter document. |
| Missing key renders as blank | source-verified | `template_pdf.py` `_field_value` returns `""` when the key is absent or `None` | Owner chose to keep that behavior. Not a live incident. |
| Row repeat follows list values, not a stored catalog flag | source-verified | `fill_template` / `_row_count`; `merge_fields_html` emits one `<tr>` only for `multiple=True` | Owner chose: list-or-not is evidence for that document only. No live payload was saved. |
| Document tools and template types differ | source-verified | `models.py`: `DOCUMENT_TYPES` is contract, invoice, act. `PRINT_TEMPLATE_TYPES` also includes waybill, check, NDS, and foreign types | Preserved. This change does not add document types. |
| Independent critique | source-verified | sdd-devils-advocate, interview mode, 2026-12-04 | Three findings. Premises re-read in this checkout. Failures are hypothetical, not incidents. |

## 7. Recommendation

Direction, accepted by the owner: add the three reads named in §1. `list_template_fields` returns each key from one document and whether that value is a list. `get_print_template` returns one saved layout to the chat. `preview_print_template` fills caller-supplied HTML from that document's values, returns the body-only HTML export would store, and can optionally convert the same styled document export sends to the PDF converter. It does not call `upload_file`.

Rejected: preview a saved template only; HTML if given otherwise a saved template; return only the filled fragment with no match to export; return the styled converter HTML as the HTML result; show unresolved names on the page; require the sample document to already contain line items.

Tradeoff: the agent can see names and the filled page before creating or updating a template. A layout that looked right on a document with no line-item lists can still fail to repeat rows on a later document. List that later document before trusting the layout.

Strongest evidence: create and update already emit merge-field HTML, and export already fills, converts, and uploads (`server.py`, `template_pdf.py`). There is no list, get, or preview tool.

Outcome: ready-for-specify. Next action: specify `template-preview`. No architecture map is on disk; a repo survey is separate and is not required to write the spec from this brief.

## 8. Open questions

None identified. The unverified catalog count does not block: the catalog stays out of git, and list-ness is taken from the document instead.
