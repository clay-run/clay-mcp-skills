# Clay MCP skills

Use the Clay MCP connector to find prospects, inspect workspace data and manage go-to-market operations. The [plugin manifest](.gemini-plugin/plugin.json) lists eleven standalone skills.

## Connect

1. Enable the Clay connector in your MCP client. The [server configuration](.mcp.json) points to `https://api.clay.com/v3/mcp`.
2. Sign in through OAuth and select the intended Clay workspace. Clay MCP access requires the `public-endpoints:mcp` grant, workspace enablement and the `UseCliPlugin` ability. Individual tools also require their corresponding workspace permissions.
3. Ask “Which Clay workspace is connected?” Verify the workspace before acting. Use only tools exposed by the current connection.

## Try a workflow

| Skill | Example request |
| --- | --- |
| [Workspace routing](skills/clay-workspace-routing/SKILL.md) | Which Clay workspace is connected, and where should I look for existing customers? |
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

## Tool permissions

Each skill lists required inputs for execution. Clay supports help requests without those inputs, so discovery can mark them optional. A write label means the operation lacks a read-only guarantee. For example, counting prospects is read-only, while creating or advancing a search changes state.

See the [changelog](CHANGELOG.md) and [MIT license](LICENSE.txt).
