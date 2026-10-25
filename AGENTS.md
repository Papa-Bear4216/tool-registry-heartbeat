# Agent index

This file is a map. It names checkouts, ports, and the file to open. It does not describe behavior. If a line here and the code disagree, the code wins; then correct this file's path or port.

The launch table is copied from `sovereign-exocortex/apps/daemon/src/mishmash-nodes.ts`. That file is the routing contract. Checkouts sit next to each other. The launcher treats a directory as the repos root when it contains `hermes-api`, `autonomous-triad`, and `pieces-for-all`.

## Family

| Launch id | Directory | Port | Role in the launch table | Mesh entry |
|---|---|---|---|---|
| `exocortexd` | `sovereign-exocortex` | 8788 | gateway | `apps/daemon/src/server.ts` |
| `hermes-api` | `hermes-api` | 3000 | device and phone tasks | `mishmash/delegate.ts` |
| `autonomous-triad` | `autonomous-triad` | 8789 | intent and review | `triad.server` |
| `pieces-for-all` | `pieces-for-all` | 39400 | local memory gateway | `src/server.ts` |
| `agent-mesh-mcp` | `agent-mesh-mcp` | 39401 | local MCP switchboard | `src/mishmash-delegate.ts` |
| `pattern-analyzer` | `pattern-analyzer` | 39402 | pattern lifecycle ranking | `src/mishmash-delegate.ts` |
| `registry-app` | `registry-app` | 39403 | SecondGuess staging | `mishmash/delegate.ts` |
| `gut-instinct` | `Gut-Instinct` | 39404 | on-device coach contract | `mishmash/delegate.mjs` |
| `tool-registry-heartbeat` | `tool-registry-heartbeat` | 39405 | scheduled tool-inventory tasks | `mishmash/delegate.mjs` |

The home proxy (often `:8787`) and PiecesOS (`:39300`) are separate local processes. They are not checkouts in this table.

## This checkout

Mesh launch id `tool-registry-heartbeat`, port 39405, entry [`mishmash/delegate.mjs`](mishmash/delegate.mjs).

| Path | Open when the question is about |
|---|---|
| [`README.md`](README.md) | what the scheduled tasks do, and the live path under `%USERPROFILE%\.claude\` |
| [`scripts/`](scripts) | the wrappers and `register-*.ps1` scripts. Task Scheduler runs the copies in `%USERPROFILE%\.claude\`, not this clone, until those copies are updated. |
| [`mishmash/delegate.mjs`](mishmash/delegate.mjs) | loopback delegate the exocortex gateway launches |
| [`BRANCH-CLEANUP.md`](BRANCH-CLEANUP.md) | branch cleanup notes |

`tool_registry.md` is a memory file outside this repo. Pattern lifecycle math is the `pattern-analyzer` checkout. This repo is the unattended inventory updater.
