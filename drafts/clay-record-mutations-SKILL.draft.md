# Clay record mutations — Gemini remote MCP 2.0 (local draft)

Status: PROVISIONAL, NOT DEPLOYABLE. Do not execute mutations from this draft. Tool names, schemas, scopes, user approval, matching, side effects, delivery and retry semantics must be verified in Gemini. Based on audiences/write-records.md at clay-run/agent-plugins fe9cf1c; source behavior is not a live contract.

## Scope
Use for an explicitly requested one-off create or update of existing workspace people or companies. Distinguish a one-off mutation from a workflow that repeats writes. Do not infer permission for recurring execution or sharing. Deal-write support is not established by the pinned CLI source. Stop if the intended entity, workspace, action, fields or target population is ambiguous.

## Inspect and prepare
Discover connected MCP tools and actual schemas. Verify permissions, field IDs, types, writable status, current values and target identities. Map [find records], [inspect fields], [write records] and [verify results] only to observed tools; these are placeholders. Resolve each record using reliable identifiers. Do not rely on a shared domain or weak fallback as proof of identity. If matching is ambiguous, ask before proceeding. For update-only intent, verify whether the live tool can prevent creation; do not silently turn an update into an upsert.
Prepare a reviewable change set: record identities, create versus update, each field's old and proposed value, overwrite versus fill-if-empty or clearing, number of records, matching rules, expected downstream effects and uncertainties. Avoid modifying unspecified fields. Recheck scope and get the authorization required for the exact operation. Surface any tool approval gate; do not bypass it.

## Execute and reconcile — only after validation
Verify live batch limits, matching precedence, write modes, clearing behavior, delivery and recovery in a safe workspace before enabling this workflow. Follow the verified schema; do not assume source CLI parameters or batch keys apply. Acknowledgment may only mean queued: do not report completed until the results are read back. Treat timeouts and server errors as uncertain, not proof of failure. Inspect each intended record after the appropriate processing interval, reconcile partial results, and retry only still-needed changes if the live contract and authorization allow it. Never blindly replay a potentially non-idempotent batch. Respect observed rate-limit guidance and report unresolved outcomes.

## Release blockers
Live tool discovery and schema mapping; identity-collision and update-only tests; blank/clear and fill-if-empty behavior; per-record outcome and partial-delivery tests; timeout and retry reconciliation; rate-limit, approval and recovery tests. No production mutation until these pass and the local plan is reviewed.