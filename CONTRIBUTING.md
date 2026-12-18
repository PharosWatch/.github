# Contributing

- `make install`, then `make test` and `make lint` must pass before a pull request.
- Run `make proto` only when the pinned protos in `monitor/proto/` change, and say which upstream version they came from.
- Changes to `deploy/` must keep Zebra RPC internal-only; never publish port 8232.
- Pin versions, and note the Zebra support end block in `docs/OPERATIONS.md` when you bump Zebra.
- Add a test for every monitor behaviour change; tests use a fake gRPC server in `monitor/tests/`.
