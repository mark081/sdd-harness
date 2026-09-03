# SDD Harness

An organization-neutral reference implementation of the Specification-Driven Development framework defined by:

- [`REQUIREMENTS.md`](REQUIREMENTS.md) — approved intent and normative behavior;
- [`DESIGN.md`](DESIGN.md) — approved architecture and correctness strategy; and
- [`TASKS.md`](TASKS.md) — approved implementation sequence and evidence contract.

The project is in staged implementation. Do not infer implemented behavior from the design documents or empty package directories.

## Developer entrypoint

The canonical developer command is:

```sh
./scripts/dev help
```

It is intentionally offline and toolchain-neutral until task 1.2 records and pins the reference implementation toolchain.

## Repository map

| Path | Purpose |
|---|---|
| `src/` | Reference implementation source. |
| `tests/` | Automated tests and test-specific guidance. |
| `contracts/` | Normative machine-readable schemas and compatibility metadata. |
| `templates/` | Version-matched, human-readable artifact templates. |
| `docs/` | Operator, contributor, reviewer, and adopter documentation. |
| `examples/` | Complete example change workspaces and profile demonstrations. |
| `.sdd/` | Repository-local SDD control state and generated reports. |
| `scripts/` | Stable developer entrypoints and repository automation. |

See [`CONTRIBUTING.md`](CONTRIBUTING.md) before changing contracts, shared configuration, or authoritative SDD artifacts.

## License

Copyright 2026 Mark Cooper and SierraX Technologies.

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for attribution information.
