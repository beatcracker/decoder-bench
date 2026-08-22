# Runtime contract

## Purpose

Decoder bench answers one narrow question:

```text
Can local webOS NDL decode and present this codec, resolution, FPS, and bitrate
shape when fed directly through SS4S?
```

Everything upstream of the TV decoder — Sunshine, network transport,
GameStream session setup, Moonlight UI — is out of scope.

## Runtime rules

- webOS selects the compatible SS4S NDL video module from `sdkVersion` and
  refuses non-NDL video modules.
- Desktop builds use the SS4S dummy module for parser, suite, and CLI
  validation only.
- The core runtime feeds one complete access unit per frame and records timing
  after the measured loop.
- Direct NDL video is presented behind the app's SDL/Wayland UI plane. The SDL
  video surface remains alive and is cleared and presented transparently once
  per feed iteration so it does not cover the decoded plane.
- SDL event and transparent-surface servicing happens before the absolute
  feeder deadline and outside the measured decoder submission interval. A
  surface-service failure aborts the suite as an infrastructure error rather
  than producing a partial decoder result.
- Fixtures are read through `BenchSource`, which validates the first access
  unit, detects stream metadata, preserves access-unit boundaries, and reports
  the source mode written into logs and summary CSV.
- A one-time storage warmup runs at the start of the first suite per process so
  cold USB latency does not poison the first measured run.
- Decoder failures, invalid fixtures, and storage starvation are reported as
  distinct stop reasons.
- Source reads, prefetch reads, and warmup reads are serialized in 1 MiB chunks
  to avoid USB seek thrash.

## webOS decoder compatibility

One app ID and one IPK carry both NDL backends:

- webOS 4.x selects `ndl-webos4`, which links against NDL v1 and advertises
  H.264 only.
- webOS 5 or newer selects `ndl-webos5`, which links against NDL v2 and keeps
  the existing H.264 and HEVC behavior.

The v1 module index retains the upstream `>=3.5,<5` eligibility range. This
project claims and tests compatibility only for webOS 4.x in that range.

Module selection is video-only. A valid NDL video module may start even when
SS4S declines audio. Startup logs the detected `sdkVersion`, selected module
ID, and any module loader/check failure. Unknown versions and an eligible
module that cannot load stop with a compatibility error.

There is no SMP fallback. After initialization, the runtime queries the video
capability mask. A missing codec bit or
`SS4S_VIDEO_OPEN_UNSUPPORTED_CODEC` produces an unsupported test outcome.

### webOS 4 findings

Verified on one webOS 4.10 TV, so observations are firmware-specific. Module
selection, video open, H.264 submission, and completion callbacks all work
through the vendored NDL v1 backend. The black screen originally reported on
that target was SDL/EGL surface opacity, not a decoder or ABI failure. That is
why the runtime rules above require the alpha-capable EGL surface and the
continuous transparent clear/present. The vendored v4 backend keeps the
original two-field `NDL_DIRECTVIDEO_DATA_INFO_T` (width and height only) that
Moonlight TV v1.4 used successfully.

Moonlight TV history is the useful precedent here. Its v1.4 linked the system
SDL and produced NDL video on webOS 4.4. It bundled SDL in 2023 for input-API
compatibility (first a 2.0.0 polyfill, then an SDL 2.28 webOS backport), not
to make video visible. Its opacity fix (disabling `EGL_EXT_present_opaque`)
came in 2025 and targeted webOS 10+. So bundling a pinned SDL-webOS runtime is
a fallback A/B option, not a webOS 4 requirement. An old system SDL may ignore
the EGL transparency hint, which is why the runtime keeps clearing and
presenting the transparent surface throughout the run instead of relying on
the hint.

If another model shows black output, capture one timestamped launch log with
detected `sdkVersion`, selected module ID, SDL renderer/pixel format, video
open/set-area/feed returns, callback counts, first
surface-manager/ACB/NEWDASS errors, decoder close, SS4S quit, and process
exit. Interpretation: successful feeds and advancing callbacks with black
output point to surface/compositor visibility. Successful feeds with no
callbacks point to NDL decode/feed or callback ABI. Open failure points to
initialization, ABI, or unsupported stream parameters. Remaining A/B options,
each as a separate change: match Moonlight's init order (SDL without video,
SS4S init, then SDL video), bundle a pinned SDL-webOS runtime, set an explicit
H.264 `source` field, or try direct Play versus PlayWithCallback.

## Inputs

- Suite files live under `<bench-root>/suites/*.bench`.
- Samples live under sibling `<bench-root>/samples/`.
- Suite rows require `file`, `fps`, and `run_seconds`.
- Title-card rows may use `skip_stats`. Other row keys are invalid unless the
  runtime documents them.
- An optional `[suite]` section accepts `source_buffer_mib = N` in the range
  `32..512`.
- `--source-buffer-mib N` overrides any suite-level buffer setting.
- Fixture FPS must match the suite row FPS.
- Direct `--file --run-seconds N` is an explicit fixed-workload run.
- Direct `--file` without `--run-seconds` runs in auto mode until EOF or a
  30-second cap.

## Outputs and verdicts

Raw frame CSV and summary CSV are compatibility surfaces.

Summary rows include at least these operator-facing fields:

- `run_length_mode`
- `target_frames`
- `stop_reason`
- `source_mode`
- `source_buffer_mib`
- `source_error`
- `latency_probe_stall_max_frames`
- `verdict_reason`
- `verdict_detail`
- `test_outcome`

Unsupported rows set `test_outcome=unsupported`, leave `verdict` empty, keep
all measured frame metrics at zero, and use
`verdict_reason=unsupported-codec`. They do not produce a raw frame CSV.
Unsupported rows are excluded from PASS/WARN/FAIL aggregation. If every
requested row is unsupported, the overall result is `UNSUPPORTED` with exit
code `0`.

`source_mode` is:

- `complete` when the fixture fits in the initial source fill
- `streaming` when playback uses the loader-backed double-buffer path

Exit codes are:

- `0`: pass, unsupported-only, or stopped by operator
- `1`: warn
- `2`: fail
- `3`: infrastructure, input, or configuration error

Operator-facing verdicts are:

- `PASS`: the configured workload completed cleanly
- `WARN`: the workload completed, but late submits or non-severe decoder
  latency growth were observed
- `FAIL`: the workload could not be completed, or the run hit a hard source or
  decoder failure

## Launcher behavior

The packaged app id is `io.github.beatcracker.decoderbench`.

- No-argument launcher autorun tries external USB suites first.
- If no external suite is found, the launcher falls back to the bundled suite
  set discovered under the packaged bench root.
- Bundled launcher fallback runs the discovered suites in alphabetical order.
- Bundled no-argument fallback runs the discovered suite set once by default.
- Launcher autorun writes CSVs and logs to
  `<usb>/bench-results/<timestamp>/` when it discovers an external suite under
  the managed USB bind root.
- Other runs use `--results-dir` or the platform default results directory.

Launcher mode is visual smoke and automation glue. SSH or CLI remains the
primary measurement interface when you need explicit control.

## Validation gaps

Known gaps that matter when interpreting TV results:

- **SS4S synchronous consume is not validated on target hardware.** The source
  layer assumes `SS4S_PlayerVideoFeed` has consumed an access unit by return.
  If that assumption is wrong, source buffer lifetime rules will need to
  change. TODO: run a targeted on-TV overwrite-after-feed test.
- **Storage contention can still create false `storage-underflow` results.**
  A slow USB path with concurrent prefetch can make the runtime report storage
  starvation even when the decoder path is otherwise fine. TODO: validate with
  a high-bitrate streaming run on slow USB and decide whether prefetch
  deferral or loader-priority changes are needed.
- **Storage warmup deadlines are best effort.** Linux regular-file `read()`
  can block inside I/O, so a wedged USB path may exceed the nominal 5 s warmup
  deadline. TODO: re-test on deliberately misbehaving storage and decide
  whether the operator-facing messaging needs to change.
