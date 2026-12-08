# BUILD REPORT — factbase

Clean-room rebuild of `com.factanker/factanker` v1.1.0
(remote-only MCP server at `https://factanker.com/mcp`), regenerated
2026-12-08 as a forwarding client for Publish Wave 35 (the
original build tree was deleted by the 2026-11-27 storage
cleanup; this tree was regenerated from the surviving spec
and parity fixture). Package: `@reneturcios/factbase`
0.1.0, registry name `io.github.CloudCorpRecords/factbase`.

## Surface built

Full surface: **11 of 11 captured tools built**, no omissions.

| Tool | Required fields as served |
|------|---------------------------|
| `query_template` | template |
| `list_templates` | — |
| `lookup_entity` | name_or_id |
| `get_facts` | entity |
| `search_facts` | query |
| `get_timeseries` | entity, predicate |
| `verify_claim` | entity, predicate, value |
| `compare_entities` | entities, predicate |
| `describe_predicate` | predicate |
| `get_source` | — |
| `mcp_server_history` | endpoint |

Each served tool carries exactly the keys
`description, inputSchema, name`, exactly as captured. The tool literals
were generated programmatically from
`harness/fixtures/factanker-tools.json` by
`publish/wave35-work/gen_wave35.py` (parse + re-serialise,
template substitution into `src/forward.ts`) — never
retyped — and a post-generation check (the
registration-integrity test suite, plus the parity
harness) confirmed the served literals deep-equal the
fixture's 11 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, descriptions, required fields and property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://factanker.com/mcp`.
- Env override `FACTBASE_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote:
  no auth header is ever sent, under any environment.
  Tests assert that no `Authorization` header (and no
  `X-API-Key` header) is sent with an empty environment,
  with a key-style variable present, and with
  `AUTHORIZATION` / `API_KEY` variables present.
- Error rendering `factbase error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `isError` and extra fields. tools/call is forwarded as
  streamable-HTTP JSON-RPC: initialize (protocolVersion
  `2025-03-26`) → notifications/initialized → tools/call,
  honouring `Mcp-Session-Id` when issued; plain-JSON and
  SSE replies are both parsed. The forwarding core takes
  an injectable fetch; tests stub the upstream — no live
  network calls in tests.

## Deviations

None beyond the regeneration itself: this tree was rebuilt from the surviving spec + fixture after the 2026-11-27 storage cleanup deleted the original build.

## Lockfile

- Route: generated clean from birth in the build dir with no
  `node_modules` and no pre-existing lockfile:
  `npm install --package-lock-only --ignore-scripts --offline`
  (Route 3), then node_modules populated with `npm ci`.
- Parses as JSON; `name` == `@reneturcios/factbase`.
- Package entries: **128**.
- sha256: `9c3cee7a5fa9243d06e84c6749ad8439c7e63e9bc6e9a7bc7af3e2eb43c5fa3c`.

## server.json

- Description exactly: "Cited facts from US public registers: SEC filings, bank, nonprofit and spending data." — **85 characters**.
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/factbase:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[(type: positional, value: mcp)]` and transport stdio.
  Dockerfile (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/factbase"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/factbase`
  and its smoke test asserts the server name `factbase`.

## Verification (all run 2026-12-06, Publish Wave 35 prep + gates)

1. `npx tsc --noEmit` → exit 0.
2. `npm run build` → exit 0; real `dist/` produced (cli, forward,
   index, mcp, types — .js, .d.ts, .js.map each).
3. `node dist/cli.js --version` → `0.1.0` (covered by the CLI test suite).
4. `npm test` (fixture present) → **53 tests, 53 pass,
   0 fail, 0 skipped** (registration-integrity suite deep-equals the
   served tools/list against the fixture's 11 tools; plus session
   handling/reuse, env override, the no-Authorization-header assertions
   under every environment, verbatim argument forwarding and result
   pass-through including upstream isError, SSE parsing, error
   rendering, MCP-layer validation, and CLI behaviour).
5. In-tree repro (the exact 20 publish files in a scratch tree,
   fixture absent) → 49 pass, 0 fail, exactly
   4 fixture-guard skips.
6. Parity: harness PARTIAL with exactly 6 schema diffs, every one a parameter-description addition; field-by-field strip-proof (live tools/list, descriptions stripped recursively on both sides) deep-equals the fixture -> **PASS-with-approved-deviation (Ruling 1)**, 11/11 tools.
7. Fresh gates: mcpaudit PASS 100/100 grade
   A issues={'SCHEMA_NO_PROPERTIES': 1} (info-only where present);
   mcpvet REVIEW risk 50
   findings ['CAP-ENV-NET', 'CAP-FS-NET'] — the standard pair
   ACCEPTED-WITH-RATIONALE under GATE-POLICY.md (network-API class:
   env evidence is the documented endpoint configuration read in
   src; filesystem and shell evidence solely in test files; network
   is workflow plumbing plus the src fetch to the documented
   upstream).

## Ruling 1 remediation

8 parameter descriptions were added to the served schemas at gate remediation (backup: publish/ruling1-work/W35-factbase-backup, byte-verified before editing; the registration deepEqual test compares description-stripped definitions; no type, required, enum or default changed). Parity stands as PASS-with-approved-deviation under GATE-POLICY (Ruling 1, extended fleet-wide 2026-11-15).

