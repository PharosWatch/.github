# Architecture

```
 public light-wallet servers (run by others)         our reference server (deploy)
        │  gRPC, read-only                                   │
        ├──────────────► monitor ◄───────────────────────────┤
        │                 │  SQLite history                  │
        │                 │  /api/status  /metrics  /healthz │
        │                 ▼                                  │
        │               web (Next.js) ── public dashboard    │
        │                                                    │
        └──────────────► conformance (CLI, run on demand or in CI)
```

## Components
| Component | Job | Data it keeps |
|---|---|---|
| monitor | Every interval, call `GetLightdInfo`, `GetLatestBlock` and, for two recent blocks, `GetBlockRange` on each configured server. Decide healthy or not, with a reason code (reachable, within `max_lag_blocks` of the other servers on the same chain, and serving linked blocks). Flag servers on a minority consensus branch and nodes near or past their support end | Probe history in SQLite (35 days) |
| conformance | Run 14 read-only checks per server: info fields, latest block, tip agreement, block, block range hash chain, hash agreement, transaction lookup, transparent address history, tree state, tree state against the served block, older block samples, latest tree state, subtree roots, error on unknown block (advisory) | None; prints a table or JSON |
| web | Fetch `/api/status` on the server side, render summary, table and warnings | None |
| deploy | Run Zebra, lightwalletd and Caddy for our own reference server | Node data volume |

## Decisions
- **Read-only everywhere.** Nothing sends a transaction or writes to a server.
- **Per-chain comparison.** Heights are only compared with other servers on the same chain.
- **Support dates are data, not code.** `[[node_support]]` entries in the monitor config.
- **Complementary checks.** The monitor sees a server stuck at an old height; conformance does not (a stuck server is still self-consistent). Both catch a server that reports the tip but cannot serve recent blocks; only conformance samples older blocks and cross-checks tree state, transactions and subtree roots.
- **No shared code between repos.** `web` talks to `monitor` over HTTP only.

## Limits
- One vantage point per monitor instance; latency includes connection setup.
- Conformance samples a few heights, so a server failing only on other blocks can pass.
- Checks are derived from comments in the pinned protos, not from an official test suite.
