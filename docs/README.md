# Documentation

| Document                                       | What's inside                                                                     |
| ---------------------------------------------- | --------------------------------------------------------------------------------- |
| [build-and-release.md](build-and-release.md)   | Toolchain setup, building/packaging/installing, CI artifacts, release checklist.  |
| [dependency-updates.md](dependency-updates.md) | Updating pinned source submodules and shared `mise` tools.                        |
| [runtime-contract.md](runtime-contract.md)     | Runtime behavior, suites, CSV outputs, exit codes, webOS 4 findings, gaps.        |
| [tv-usb-operation.md](tv-usb-operation.md)     | Rooted-TV launcher behavior, USB visibility, HBC helper flow, app-jail debugging. |

## Repo map

- `src/`: C runtime and platform integration.
- `scripts/bench/`: benchmark planning, rendering, and generated-content orchestration.
- `scripts/tasks/`: task helpers used by `mise`.
- `scripts/toolchain/`: WSL, SDK, and device-facing helpers.
- `assets/webos/`: packaged app metadata, icons, and USB mount helper.
- `third_party/`: pinned upstream source submodules.
