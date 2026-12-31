# Clay Gemini MCP 2.0 skill drafts

**Draft only. Not deployable.** This repository contains provisional skill guidance, not a working or validated Gemini plugin. Tool names, schemas, scopes, side effects, approvals, costs and client behavior must be verified against the live Gemini/MCP surface before use.

## Contents

`drafts/` contains entry, search, workspace records, saved audiences, record mutations, approvals and cost, tables, workflows, sequences, signals and routines drafts. Bracketed operations are capability placeholders, not verified tool names. Some draft coverage notes reflect the point at which they were written and may be stale.

The drafts adapt findings from `clay-run/agent-plugins` at `fe9cf1c` (v2.48.0). That source describes CLI behavior and some generic MCP guidance; it is not evidence that Gemini exposes identical contracts. Cross-skill and external references still require reconciliation.

## Work before release

1. Confirm Gemini extension packaging, connection, authentication and remote MCP 2.0 discovery in the target environment.
2. Inventory actual tools and schemas, scopes, error behavior, pagination and effects. Map each draft operation to supported capabilities; explicitly mark gaps.
3. Reconcile source dependencies and update the drafts, preserving distinctions between reads, configuration, paid previews, mutations, publishing and external effects.
4. Run the golden cases in an authorized test workspace with synthetic data. Verify read behavior first, then separately authorized write, cost and lifecycle cases; capture evidence and cleanup.
5. Validate plugin layout, instructions and end-to-end flows in Gemini. Do not claim readiness until tests pass and unresolved limitations are documented.

No tests have been run from these drafts. No release or public installation is implied by this repository.

