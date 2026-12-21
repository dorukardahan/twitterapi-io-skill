# twitterapi-io-skill

> **Final release.** TwitterAPI.io permanently shut down on December 19, 2026.
> The author will no longer maintain this skill or its read-only Hermes bundle.

Remove `twitterapi-io` from your agent's active skills and disable any jobs that depend on it.
Do not send credentials or requests to the former API.

## Historical reference

The [previous release](https://github.com/dorukardahan/twitterapi-io-skill/tree/v3.8.34) preserves the original installation and usage instructions.
The files in `references/` describe the last documented endpoints. The Hermes bundle in `skills/twitterapi-io/` includes only the public read references.

The final OpenAPI snapshot listed 42 operations across 35 GET requests and 7 writes. Eight webhook and stream operations overlap those totals.

| Category | Count | Examples |
|----------|-------|---------|
| **Read** | 35 | Search, tweets, users, lists, communities, trends, spaces, account info, `/oapi/my/info`, get rules, monitored users |
| **Write** | 7 | List membership, webhook rule changes, monitor user changes |
| **Webhook + Stream** | 8 | Add/update/delete rules, monitor users |

The [discontinued companion MCP server](https://github.com/dorukardahan/twitterapi-io-mcp) preserves a searchable offline copy of the documentation.

## License

MIT

## Publishing

Use the fail-closed release process in [PUBLISHING.md](https://github.com/dorukardahan/twitterapi-io-skill/blob/main/PUBLISHING.md). ClawHub publishing must use a clean release-tag checkout, never an agent workspace.
