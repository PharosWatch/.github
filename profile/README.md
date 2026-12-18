# pharoswatch

Open-source tools that check the health and correctness of Zcash light-wallet servers, so wallet users, wallet developers and server operators can see problems before payments fail.

## What we are building

A Zcash wallet relies on a light-wallet server to see the chain. A server can look online while it is stuck behind, or report the latest height while failing to serve blocks. We are building tools that catch both.

- **Now:** a first version of the monitor, ten conformance checks and a dashboard.
- **Next:** run the monitor continuously and publish its history.
- **Then:** check more server implementations, add alerts and upgrade or expiry warnings, and test the reference deployment end to end.

This is early work. The monitor has no long-running history yet, and the deployment kit has not been run end to end.

## Repositories

| Repo | What it is |
|---|---|
| [monitor](https://github.com/pharoswatch/monitor) | Probes public servers on a schedule; detects stuck chains, old consensus branches and nodes near end of support; serves a JSON API and Prometheus metrics |
| [conformance](https://github.com/pharoswatch/conformance) | `lwd-conformance`: read-only checks that a server answers the lightwallet-protocol consistently |
| [web](https://github.com/pharoswatch/web) | Next.js dashboard that reads the monitor's API |
| [deploy](https://github.com/pharoswatch/deploy) | Reference deployment (Zebra, lightwalletd, Caddy) with security and operations runbooks |

Everything is MIT licensed. The monitor and checks are read-only and never send transactions. Not affiliated with the Zcash Foundation, ECC or any server operator.
