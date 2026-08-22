# Build and release

## Operating model

Use Ubuntu/WSL or Linux for normal development and packaging. On Windows hosts,
`mise run` hands task bodies to the default WSL distribution so the shared
workflow still runs with Linux tools and POSIX paths.

Shared workflows are exposed through `mise` task names. Normal
configure/build/package flows run through `CMakePresets.json`.

## Common workflows

Initial setup:

```shell
mise install
mise run host-setup
mise run check
mise run build-desktop
```

Package a TV build:

```shell
mise run sdk-install
mise run toolchain-check
mise run package-webos
```

Install on a target TV:

```shell
mise run device-provision
mise run device-check
mise run device-install
```

## Tasks

- `mise run check`: read-only formatting, lint, benchset validation, and tests.
- `mise run fmt`: rewrite owned source, docs, and config formatting.
- `mise run test`: run benchplan unit tests and desktop CTest.
- `mise run build-desktop`: build the desktop dummy benchmark.
- `mise run build-webos`: build the webOS target without packaging.
- `mise run package-webos`: refresh bundled media as needed, then write the IPK
  and matching Homebrew Channel manifest.
- `mise run device-provision`: open `ares-setup-device` to manage aliases and
  set the current ares default TV target.
- `mise run device-check`: verify the active target. Fails if it is unset or
  still points at `emulator`.
- `mise run device-install`: install the current package on the active target.
- `mise run release-prep`: stage the release attachments without forcing an
  external media refresh.
- `mise run external-gen`: generate the standard mixed-codec USB suite.
- `mise run external-webos4-gen`: generate the H.264-only webOS 4 USB suite.
- `mise run bench-plan -- <selector>`: preview or validate a selector.
- `mise run bench-status -- <selector>`: report whether a cache is current,
  missing outputs, dirty, or orphaned.
- `mise run bench-prune -- <selector>`: remove stale generated bench artifacts
  under the selected cache.
- `mise run clean`: remove build output and local state while preserving the
  expensive generated fixture media cache.

For `bench-plan`, `bench-status`, `bench-gen`, and `bench-prune`, selector
`bundled` uses the managed bundled cache by default when `--out` is not set.
Use `--out` only for custom self-contained cache roots.

## Toolchain and dependencies

Managed by `mise`:

- Python 3.14
- Node.js 22 for the webOS CLI
- CMake, Ninja, formatters, linters, and repo utility tools
- webOS CLI

Installed by `mise run host-setup`:

- C/C++ build basics and `pkg-config`
- SDL2 development files for desktop dummy builds
- FFmpeg and FFprobe for generated benchmark fixtures

Installed by `mise run sdk-install`:

- the pinned webOSBrew native SDK release
- default path: `.local/webos-sdk/webos-b17b4cc/`
- override: `DECODER_BENCH_WEBOS_NDK`

Built from pinned upstream source submodules: `ss4s`, `commons`, `inih`,
`opus`. See [dependency-updates.md](dependency-updates.md) for the update
workflow.

Normal CMake configure/build does not download dependencies. The webOS preset
uses `cmake/toolchains/webos-arm.cmake` and the target pkg-config wrapper under
`scripts/toolchain/`.

## Managed bench content

- Bundled fixture cache: `assets/.local/bench/bundled/`
- External fixture cache: `assets/.local/bench/external/`
- webOS 4 H.264 fixture cache: `assets/.local/bench/external-webos4/`
- Managed generator state:
  `assets/.local/bench-state/{bundled,external,external-webos4}/`

`mise run package-webos` refreshes the bundled cache before packaging the app.
`mise run clean` removes build output, managed generator state, and local
script/test caches, but intentionally keeps `assets/.local/bench/` so expensive
generated fixtures survive cleanup.

Generated `.bench`, `.h264`, and `.hevc` files are ignored by git. Prune tasks
only remove generated bench artifacts inside the selected fixture cache.

## Outputs

- Desktop build: `build/desktop/`
- webOS build and package staging: `build/webos/`
- Homebrew Channel manifest: `build/webos/io.github.beatcracker.decoderbench.manifest.json`
- Release attachments: `build/release/`

## CI test artifacts

Successful pushes to `master` and pull requests package the webOS app and
upload one test-only Actions artifact named with the commit SHA. The artifact
contains only the IPK. Stable release creation and Homebrew manifest
publication are manual (see the release checklist below).

To try a test IPK while signed in to GitHub:

1. Open the repository's **Actions** tab and select the successful workflow run.
2. Download `decoder-bench-webos-<commit-sha>` from the run's **Artifacts**
   section and extract the ZIP to get the `.ipk` file.
3. Install it with `ares-install --device <target> <file>.ipk`, or use the
   Install action in webOS Device Manager.

## Release checklist

A manual GitHub Release flow. CI never creates GitHub Releases or changes the
webOS Brew catalog.

Release inputs:

- The app version comes from `project(decoder-bench VERSION ...)` in
  `CMakeLists.txt` and flows into the IPK and Homebrew manifest through
  `assets/webos/appinfo.json.in`.
- Release tags should match the app version, such as `v1.1.0`.

### Preflight

Run from a clean checkout on the release commit:

```shell
mise install
mise run sdk-install
mise run toolchain-check
mise run check
```

If either external suite cache is missing or stale, refresh it:

```shell
mise run external-gen
mise run external-webos4-gen
```

### Stage assets

```shell
mise run release-prep
```

`release-prep` packages the webOS build, checks that both external suites are
ready, and writes four attachments to `build/release/`:

- `io.github.beatcracker.decoderbench_<version>_arm.ipk`
- `io.github.beatcracker.decoderbench.manifest.json`
- `decoder-bench-usb-bench.zip`: standard mixed H.264/HEVC suite for
  webOS 5 and newer
- `decoder-bench-webos4-h264-usb-bench.zip`: H.264-only suite for webOS 4

Each USB ZIP contains a top-level `bench/` directory with `suites/` and
`samples/`. Operators use one archive at a time and never merge the two
`bench/` trees. The suites include deliberate over-limit probes — workloads
expected to fail on most TVs. That's the point of a failure-point benchmark.

### Publish

Create and push the release tag, then create the GitHub Release with the
staged assets and `.github/release-description.md` as the body:

```shell
git tag v1.1.0
git push origin v1.1.0
gh release create v1.1.0 \
  build/release/*.ipk \
  build/release/*.manifest.json \
  build/release/decoder-bench-usb-bench.zip \
  build/release/decoder-bench-webos4-h264-usb-bench.zip \
  --notes-file .github/release-description.md \
  --title "decoder-bench v1.1.0"
```

Or use the GitHub UI: draft a release for the same tag, paste the release
description (GitHub does not auto-load the file), upload the four files from
`build/release/`, and inspect the draft before publishing. Use GitHub
generated release notes only when you want a PR changelog instead of the
static asset description.

The webOS Brew catalog resolves this project's manifest from the latest GitHub
Release. Publishing as stable/latest makes the version available through Brew.
Leaving it as a draft does not.

### Post-publish check

- Confirm the release contains the IPK, manifest, and both USB ZIPs.
- Download both USB ZIPs once and verify each expands to `bench/suites` and
  `bench/samples`.
- Confirm the webOS 4 ZIP contains H.264 files and no HEVC files.
- Keep generated `.bench`, `.h264`, and `.hevc` content out of git.
