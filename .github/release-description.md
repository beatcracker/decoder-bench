# decoder-bench v1.1.0

Native decoder benchmark for rooted LG webOS TVs.

This release adds experimental webOS 4.x support through the NDL v1 H.264
backend. The same IPK dynamically selects the webOS 4 or newer NDL module.

## Assets

- `*.ipk`: webOS package.
- `io.github.beatcracker.decoderbench.manifest.json`: Homebrew Channel manifest.
- `decoder-bench-usb-bench.zip`: standard mixed H.264/HEVC USB benchmark
  suite for webOS 5 and newer.
- `decoder-bench-webos4-h264-usb-bench.zip`: H.264-only USB benchmark suite
  for webOS 4.

Use one USB suite at a time. Unpack the selected archive so the drive contains
`bench/suites` and `bench/samples`.

Both suites intentionally go beyond published limits and community reports,
up to absurd 8K120 probes. Expect some workloads to fail — they exist to find
the failure point on your TV, which varies by model and firmware.

Launcher mode runs USB suites first when HBC root support can expose the USB
stick to the app. Results are written beside the USB `bench/` directory under
`bench-results/<timestamp>/`.
