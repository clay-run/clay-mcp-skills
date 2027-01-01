# Clay for Gemini Enterprise

Use Clay through the Gemini Enterprise connector to find prospects, inspect workspace data and manage go-to-market operations. The [plugin manifest](.gemini-plugin/plugin.json) lists eleven standalone skills. All operations use remote MCP tools.

## Connect

1. Ask your administrator to enable the Clay connector and plugin in Gemini Enterprise. The [server configuration](.mcp.json) uses the registered endpoint `https://api.clay.com/v3/mcp`.
2. Sign in through the managed OAuth flow and select the intended Clay workspace. Clay MCP access requires the `public-endpoints:mcp` grant, workspace enablement and the `UseCliPlugin` ability. Individual tools also require their corresponding workspace permissions. Reading a resource does not grant edit, billing or launch permissions.
3. Ask “Which Clay workspace is connected?” Check the returned workspace before acting. If the connector still lists only legacy tools, ask the administrator to check the MCP 2.0 rollout. The skills only use tools discovered in the current session.

## Try a workflow

| Skill | Example request |
| --- | --- |
| [Workspace routing](skills/clay-gemini-entry/SKILL.md) | Which Clay workspace is connected, and where should I look for existing customers? |
| [Prospecting](skills/clay-search/SKILL.md) | Estimate how many fintech companies in France have 50–200 employees. |
| [Workspace records](skills/clay-workspace-records/SKILL.md) | Count our open deals by stage. |
| [Record changes](skills/clay-record-mutations/SKILL.md) | Fill missing domains for these company IDs without creating records. |
| [Saved audiences](skills/clay-saved-audiences/SKILL.md) | Show how excluding existing customers would change this segment. |
| [Tables](skills/clay-tables/SKILL.md) | Why did this enrichment cell fail? |
| [Workflows](skills/clay-workflows/SKILL.md) | Find the first failed step in this lead routing run. |
| [Routines](skills/clay-routines/SKILL.md) | Check this bulk run and summarize failed items. |
| [Signals](skills/clay-signals/SKILL.md) | Show job changes in this segment over the past week. |
| [Sequences](skills/clay-sequences/SKILL.md) | Preview the follow-up email without sending it. |
| [Approvals and costs](skills/clay-approvals-cost/SKILL.md) | Explain what this pending approval would execute. |

## Release checks

The tool tables reflect Clay MCP 2.0 at `clay-base@46a0c0d6d173`. They list execution requirements even when discovery marks inputs optional to support help requests. A write label means the operation lacks a read-only guarantee. Creating or advancing a prospect search changes state. Counting matches is read-only.

Before catalog submission, compare authenticated Gemini discovery with these tables using a workspace with the intended permissions. Exercise reads first, then approved changes on synthetic records. Verify held actions, costs and partial failures. Submit a pinned repository revision and the separate evaluation dataset described in [Google’s partner guide](https://services.google.com/fh/files/misc/gemini-partner-plugin-best-practices-guide-v3.pdf).

See the [changelog](CHANGELOG.md) and [MIT license](LICENSE.txt).
