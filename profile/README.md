# PharosWatch

**Open-source health and correctness checks for Zcash light-wallet servers.**

## The problem

Zcash light wallets do not download the whole chain. They ask a light-wallet server for it. If that server is wrong, the wallet is wrong, and "online" does not tell you enough:

- A server can answer requests while it is **stuck behind** the rest of the network.
- A server can report the latest height and still **fail to serve blocks**.
- A server can run node software that is **close to its end of support**.

## What we are building

| Tool | Question it answers |
|---|---|
| [monitor](https://github.com/PharosWatch/monitor) | Which servers are up, caught up and on the current consensus branch? |
| [conformance](https://github.com/PharosWatch/conformance) | Does this server answer the wallet protocol consistently? |
| [web](https://github.com/PharosWatch/web) | How can anyone see the results at a glance? |
| [deploy](https://github.com/PharosWatch/deploy) | How do you run a server with sensible defaults? |

```
light-wallet servers ──gRPC, read-only──► monitor ──/api/status──► web
          ▲
          └───────────── conformance (run on demand)

deploy: Zebra + lightwalletd + Caddy, for running your own server
```

## A first sample

One round of probes against public servers on 18 December 2026, from one machine, found one server far behind the chain tip and one that could not serve a block although it reported the tip. A single sample is not an uptime measurement or a ranking of operators.

## Where we are

| Stage | Contents |
|---|---|
| **Built** | First versions of the monitor, 14 conformance checks and the dashboard |
| **Next** | Run the monitor continuously and publish its history |
| **Planned** | More server implementations, alerts, upgrade and expiry warnings |
| **Not yet verified** | The deployment kit has run end to end on a local test chain only, not on mainnet or testnet |

## Try it

```sh
git clone https://github.com/PharosWatch/conformance && cd conformance
make install
.venv/bin/lwd-conformance check zec.rocks:443
```

## Principles

- **Read-only.** The monitor and checks never send transactions.
- **Honest results.** No claim without data we can publish.
- **Neutral** across server implementations.
- **Opt-out.** Operators can ask to be removed from public listing.

## Get involved

Report a bug or dispute a check result by opening an issue in the relevant repository. Everything is MIT licensed.

*Not affiliated with the Zcash Foundation, ECC or any server operator.*
