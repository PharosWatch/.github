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
| monitor | Every interval, call `GetLightdInfo` and `GetLatestBlock` on each configured server. Decide up or down (reachable and within `max_lag_blocks` of the highest block on the same chain). Flag servers on a minority consensus branch and nodes near or past their support end | Probe history in SQLite (35 days) |
| conformance | Run 13 read-only checks per server: info fields, latest block, tip agreement, block, block range hash chain, hash agreement, transaction lookup, tree state, tree state against the served block, older block samples, latest tree state, subtree roots, error on unknown block (advisory) | None; prints a table or JSON |
| web | Fetch `/api/status` on the server side, render summary, table and warnings | None |
| deploy | Run Zebra, lightwalletd and Caddy for our own reference server | Node data volume |

## Decisions
- **Read-only everywhere.** Nothing sends a transaction or writes to a server.
- **Per-chain comparison.** Heights are only compared with other servers on the same chain.
- **Support dates are data, not code.** `[[node_support]]` entries in the monitor config.
- **Complementary checks.** The monitor sees a server stuck at an old height; conformance does not (a stuck server is still self-consistent). Conformance sees a server that reports the tip but cannot serve blocks; the monitor does not.
- **No shared code between repos.** `web` talks to `monitor` over HTTP only.

## Limits
- One vantage point per monitor instance; latency includes connection setup.
- Conformance v0 samples one block height (tip minus 10), so a server failing only on some blocks can pass.
- Checks are derived from comments in the pinned protos, not from an official test suite.
