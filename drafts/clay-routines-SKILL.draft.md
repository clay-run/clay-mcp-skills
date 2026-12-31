---
name: clay-routines
description: Discover existing Clay routines and inspect their interfaces; plan a bounded run and retrieve its status and results when explicitly authorized. Gemini remote MCP 2.0 draft.
---

# Clay routines — provisional Gemini remote-MCP draft

Status: NOT DEPLOYABLE. Tool names, schemas, permissions, side effects, approval and result contracts have not been discovered or validated in Gemini. The source below is pinned CLI guidance at agent-plugins fe9cf1c; do not assume CLI flags exist in remote MCP. Do not fabricate tool names or send credentials.

## Route and discover
Use this skill for an existing runnable function or workflow, its inputs, run status and results. Building a new workflow, registering a routine, starting a run and inspecting results are separate capabilities. Use searches for net-new records and audiences for existing workspace data. Never assume a routine ID.
Discover the connected MCP inventory and inspect schemas before using a tool. If an appropriate read capability is absent, say so rather than substituting a CLI command or inventing a tool. Page a bounded routine inventory before claiming no match. Distinguish managed from custom routines and inspect input/output schema and underlying object; choose by verified fit, not name alone. Disambiguate with the user when necessary. Link the user to the actual object if the live surface provides a safe link.

## Plan before execution
Inspect the underlying routine, destinations, potentially external actions, input mapping and version that would run. Source distinguishes workflow and function identifiers, published interface and draft, a direct manual-trigger snapshot pin, and subworkflow published version. Validate these semantics in Gemini; never silently modify a pin or assume a draft is live. Registration is a separate change, not an automatic discovery step.
Bound item count and scope. Evaluate known cost estimates against each applicable balance. Do not multiply incomplete estimates into a total when branching, fan-out or execution counts are unknown. Unknown is not free. Stop if a reliable estimate exceeds its corresponding balance rather than knowingly running a partial batch. Follow the user's authorized budget and disclose material uncertainty. Never change billing, purchase credits or bypass limits.
Obtain authorization for the actual run and any separate transmission, upload, external step or write. A held approval may itself execute the run: show its details and do not automatically approve or retry. If the live contract is ambiguous, stop and ask instead of guessing.

## Results and recovery
Preserve the returned run ID and mode. Use only the validated Gemini status/result interfaces with bounded waiting. A timeout or in-progress response is not success; partial inline items are not the final result set. Inspect top-level status and per-item results/errors; report partial or failed items accurately. Follow a validated cursor without unbounded polling. For bulk results, verify the actual short-lived URL and retention behavior, and use only authorized retrieval. Do not reuse expired URLs, infer empty results from a failed fetch, or share result data implicitly.
Reconcile any ambiguous start or transport failure before retrying; execution may have occurred. Never duplicate a potentially consequential run merely because its response was lost.

## Validation gates
Replace placeholders only after live discovery proves tool visibility, schemas, permission hints, registration/start/approval side effects, input limits, billing behavior, version selection, asynchronous status, cursor and bulk retention. Run bounded authorized fixture tests RT1–RT6 in the local Golden Test Outline. This draft has not executed or modified a routine.