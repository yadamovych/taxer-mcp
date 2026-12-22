---
status: living
updated_at: 2026-12-04
---

# Roadmap — taxer-mcp

> **A decomposition, not a promise.** The overall idea broken into incremental steps: what each
> step is, where it comes from, how big it is — or that nobody has looked at it yet — and in which
> order, and parallel lanes, we walk them. **No dates** (except shipped history), **no scores** —
> order is the prioritization. The *solution* for any step lives in its `docs/features/<slug>/`
> spec, not here.

## Destination

An agent preparing a Taxer print layout can see one document's variable names, read one saved layout, and see the filled page, including an optional PDF, without a draft stored on the document.

## Steps

| # | Step | Source | Size | Status |
|---|---|---|:---:|---|
| 1 | See variable names, a saved layout, and the filled page before a write | `docs/idea-brief.md` ## 7. Recommendation | S | idea |

## Not yet specified

None. The only step is sized.

## Out of scope

- A snapshot of a live template-data response, or the editor field catalog, committed in git — `docs/idea-brief.md` ## 5. Out of scope says the keys come from the document and the response stays in the chat.
- Changing `create_print_template`, `update_print_template`, or `export_document_pdf`, including export's upload onto the document — the brief treats those as the writes that already exist.
- New document types beyond `contract`, `invoice`, and `act` — `docs/architecture-map.md` records that limit, and the brief keeps it.
- Showing an unresolved template name on the rendered page, or treating one document's list-or-not as a catalog for later documents — both were rejected in `docs/idea-brief.md` ## 7. Recommendation.

## Open decisions

None.

## Decisions so far

- The three reads ship together: list keys for one document, return one saved layout to the chat, and fill caller-supplied HTML without upload. → [`docs/idea-brief.md`](idea-brief.md) ## 7. Recommendation
- The HTML result matches the body export stores, and an optional PDF uses the same styled document the converter already receives. → [`docs/idea-brief.md`](idea-brief.md) ## 5. Out of scope
- A missing key stays blank, and list-or-not describes only the document that was loaded. → [`docs/idea-brief.md`](idea-brief.md) ## 5. Out of scope
- One step, one wave, in the existing server package. → this file, ## Execution path

## Dependency graph

```mermaid
flowchart LR
  s1["1 · Template preview"]
```

## Execution path

| Wave | Steps | Zone per step (why parallel-safe) | Unlocks |
|:---:|---|---|---|
| 1 | 1 | `src/taxer_mcp/server.py`, with `src/taxer_mcp/template_pdf.py` and `tests/test_tools.py` in the same package | the destination |

## Shipped

None yet.
