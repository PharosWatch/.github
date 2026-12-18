# Security policy

Report vulnerabilities privately to the maintainer before opening a public issue. Include the version and steps to reproduce.

Scope: the monitor code, the deploy files and the docs. Operational security (firewall, DDoS, restore drills) is in `docs/SECURITY.md`.
The status server is read-only and binds to localhost by default. Secrets belong in `deploy/.env` (git-ignored), never in the repo.
