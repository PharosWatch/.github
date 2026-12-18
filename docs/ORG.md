# How the organisation is organised

| Repo | Language | Owns | Depends on |
|---|---|---|---|
| `.github` | Markdown, YAML | Org profile, contributing and security policy, issue and PR templates, reusable CI workflows, architecture docs | nothing |
| `monitor` | Python | Probing, history store, status JSON API, Prometheus metrics, old-branch and node-support flags | server protocol (vendored protos) |
| `conformance` | Python | The checks and the `lwd-conformance` CLI | server protocol (vendored protos) |
| `web` | TypeScript, Next.js | The public dashboard | the monitor's `/api/status` over HTTP only |
| `deploy` | Docker, Caddy, Markdown | Reference node stack, security, incident and operations runbooks | upstream images |

## Rules that keep the repos independent
1. `web` talks to `monitor` only through `/api/status`. No shared code.
2. `monitor` and `conformance` each vendor the protocol files and note their upstream version; a protocol change is a pull request in each.
3. Anything that touches a server we do not run is read-only and rate limited.
4. Every repo has its own tests, lint, CI, license and changelog.

## Versioning and releases
Each repo uses semantic versions and tags `vX.Y.Z`. The `monitor` JSON API is versioned in its path once a second consumer exists.

## Known gaps
`monitor` has no history endpoint yet, so `web` has no charts. Conformance v0 samples one block height. Nothing has been run for more than a few minutes yet.
