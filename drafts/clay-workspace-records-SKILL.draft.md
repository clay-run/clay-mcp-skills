---
name: clay-workspace-records
description: Finds and summarizes existing people or company records in the connected Clay workspace. Use clay-search for net-new discovery; this skill does not create, edit, enrich, export or enroll records.
---

# Clay workspace records — Gemini MCP 2.0 draft
DRAFT ONLY — a workflow hypothesis, not deployable. The pinned audiences SKILL.md was reviewed at fe9cf1c; queries.md was also reviewed; other linked references remain unaudited. Replace bracketed operations with exact verified 2.0 tool names, fields and annotations after source and live-contract review. Do not run local CLI commands or create a session as hidden bootstrap.

## 1. Inputs and boundary
Determine whether the user wants existing workspace records rather than net-new prospect discovery. Obtain a person/company identifier, name, audience or other supported filter and the desired fields/count. Ask if workspace, target or ambiguous identities are unclear. Preserve requested filters and exclusions; do not invent IDs or merge similarly named records.

## 2. Prepare
Confirm the connected workspace and discover the verified remote read operations and schemas. Use only operations whose behavior is confirmed read-only and whose live annotation supports a read-only classification. If a scope, operation or permission is missing, explain the blocker rather than substituting a write or a shell command. No credentials are requested or stored in the skill.

## 3. Read
Call [VERIFIED_2_0_WORKSPACE_RECORD_QUERY_TOOL] using only supported fields and the user's criteria. Resolve an ambiguous record with [VERIFIED_2_0_RECORD_DETAIL_TOOL] only if the API provides a read-only lookup; otherwise ask the user. Page through [VERIFIED_2_0_PAGE_OPERATION] only as required by the verified contract and requested count. Do not assume search pagination and workspace-record pagination are identical. Stop at the requested bound and preserve filters.

## 4. Return and handle failures
Summarize the returned fields with record identifiers or links from the response. Separate missing data, no matches, partial results and access errors. State when results are incomplete or additional pages exist. If the user asks to modify, enrich, export or enroll records, route to a separately verified write workflow; summarize target and effects and obtain the required confirmation before any write. Never infer success from a failed call.

## Before this draft can ship
Audit agent-plugins@fe9cf1c clay/skills/audiences/SKILL.md and referenced files; map actual 2.0 operations and input/output schemas; confirm readOnlyHint, scope, pagination, selection and workspace semantics. Test identity ambiguity, no match, insufficient scope, requested count, filters and partial failure in the dedicated test workspace. Replace placeholders and remove this draft notice only after validation.

## Historical candidate map (not verified contract)
Derek's Dec 22 mcp-2.0-tool-names.csv labels audiences_get, audiences_list, audiences_records_get, audiences_records_search, audiences_records_search_calls, audiences_records_search_count and audiences_records_search_ids read-only; audiences_records_write is write. These are candidates, not proof of live names, schemas, pagination, annotations or side effects. Validate against implementation and live tools/list before substituting any placeholder.

## Local implementation evidence (not a deployed contract)
In the ~/Workspace/clay-base working tree at branch derekni/mcp/claude-legacy-chat-tools, HEAD 315d51f470e080b74201573d62196fdd4b8fce76, audiences/records/search.ts requires a nonempty query and accepts an optional nonempty cursor. Its help describes up to 300 rows per page, the same query on subsequent pages, and a null cursor on the last page. It can return records, counts or grouped counts; field IDs are safer than names because names can repeat. It declares workspace read capability and readOnlyHint:true, destructiveHint:false and idempotentHint:true.
In audiences/records/get.ts, the strict input takes entityType and one to 100 integer IDs. Its help says missing records can be silently omitted, null or unset fields may be omitted, and related references may be capped or absent even when relationships exist. It also declares workspace read capability and read-only, non-destructive, idempotent hints. Do not equate a missing record or reference with a definitive absence.
These are local working-tree observations; file status was not checked. They do not establish live Gemini tool exposure or deployed schemas, authorization and behavior. Validate discovery, schemas, pagination, field metadata, visibility, side effects and failure handling before replacing placeholders or shipping.

## Source-derived guardrails to validate
The pinned audiences/SKILL.md routes existing workspace records to Audiences and net-new discovery to Search. A saved audience is a live filter, not a copied set. Resolve ambiguous segment or record choices instead of merging unlike records. Use discovered field IDs and categorical values, never guessed display names.
For counts, prefer a verified server-side count; decide whether a full bounded read is necessary before paging. Preserve the requested filters and scope. Stop at the returned terminal cursor; disclose a sample or partial result. Source CLI guidance documents 300 query rows per page and up to 100 IDs per get, with missing records and unset fields potentially omitted. Treat these as validation candidates, not as guaranteed live Gemini limits.
Company-level call search returns companies rather than call evidence in the source; do not quote it as a transcript. Call-level activity search, signal history and deals are outside this draft until their tool visibility, scope and schemas are verified. Never broaden an empty scoped result into a workspace-wide search. Distinguish signal definitions from captured events if either is later enabled.
Source: clay-run/agent-plugins clay/skills/audiences/SKILL.md at fe9cf1c. queries.md was reviewed; the filter and write references remain to be reviewed. This draft does not create, update, archive, delete or write records, fields or saved audiences.

## Query semantics to verify before enabling
The pinned audiences/queries.md describes an Audiences-specific DSL, not general SQL or net-new search. Retain the requested population and predicates across count and read. Search support does not imply saved-segment support. An omitted field, a null value and an unpopulated field must not be conflated.
For “top N,” rank server-side only if the discovered contract supports it and the field's actual type is appropriate. Numeric-looking text sorts lexically in the source, not numerically. Do not pass off a sorted first page as a workspace-wide ranking or silently change field type. Preserve expected same-related-record semantics; separate relationship predicates can match different people. Text contains is substring rather than a semantic category.
The source distinguishes a query-wide limit from page size and describes count as covering the full scope even with a query limit. Zero-related-record cases require careful handling in relationship counts. Verify these behaviors, null semantics, pagination and error handling against the deployed Gemini tools with fixtures before relying on them.

## Coverage and ambiguity
Review existing permitted data before suggesting enrichment. Report denied or failed checks separately from a successful empty result. If an unfamiliar field or zero result matters, use verified coverage and categorical-value discovery where available. Resolve ambiguous fields by entity, type and coverage with the user instead of guessing. Disclose sparse or partial coverage; never present the populated subset as the entire population.
Observed values are not necessarily an exhaustive enum. Label truncated vocabularies and do not confuse workspace-wide value counts with the requested scoped count. A null fill-rate value may mean coverage is unavailable rather than empty; label stale coverage. High cardinality alone is not a type error. No enrichment or field/schema changes are performed by this read-only draft.
Source: audiences/answering-data-questions.md at fe9cf1c; these source-level behaviors still need live Gemini capability and schema validation.

## Deal and relationship questions — provisional
For existing deals, choose the result entity deliberately: deals for deal counts and rows; people or companies for associated contacts/accounts. Do not present a count of accounts as a deal count. Discover workspace fields, types and values; distinguish deal close dates from creation/update dates and rolling from calendar windows. For recent wins, a missing close date does not establish recency. Prefer validated normalized won/closed flags over guessed CRM stage labels.
Preserve deal-to-company mappings and report unavailable associations. A contact linked with an empty role array has no recorded assignment; it is not evidence of activity or proof of no role elsewhere. A negative search for one role only rules out that label. Do not broaden scope when an optional roster capability is unavailable.
In the pinned audiences/custom_objects.md source, deal predicates in the same AND group apply to the same deal. Two independent existential conditions can yield different accounts; ask which meaning is intended and validate live behavior. Rank only the full intended scope using a verified numeric field and supported server ordering, not an arbitrary first page. Deal writes are unavailable in the source CLI snapshot; do not infer a write capability or workaround in Gemini. Verify tools and semantics before enabling any path.