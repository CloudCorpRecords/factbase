# Changelog

## 0.1.0 (2026-12-08)

- First release: a forwarding client for the hosted com.factanker/factanker MCP server (v1.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `query_template`, `list_templates`, `lookup_entity`, `get_facts`, `search_facts`, `get_timeseries`, `verify_claim`, `compare_entities`, `describe_predicate`, `get_source`, `mcp_server_history` — the full captured surface, 11 of 11 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `factbase error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
