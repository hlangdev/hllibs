# hl_prism

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Multi-language repository architecture, license guardrail, and dependency analyzer for H, with native `hlgui` desktop dashboard, 24-bit `hl_tui` terminal dashboard, interactive HTML, standalone SVG, JSON, and optional HV dual-plane worker isolation.

## Features

- **82 languages with canonical brand colors:** Covers major systems, web, application, scripting, GPU/shader, schema, and build languages, including H, HV, Blood, Fire, Alien, and Metal.
- **Native GUI & TUI dashboards:** Built directly on `hlgui` (`--gui`, `--gui-screenshot`, Midnight & Warm Paper themes) and `hl_tui` (`--tui`, `--tui-snapshot`), alongside self-contained HTML, vector SVG, and JSON exports.
- **Binary & license guardrails:** Skips compiled binaries via extension and magic-byte sniffing and inspects `LICENSE` files and SPDX headers against configurable policies (`open`, `strict`, `warn`, `allow-all`).
- **Optional HV worker isolation:** Speaks the 16-byte `HVHM` binary IPC protocol directly in pure H with an optional `prism_worker.hlv` sandboxed worker.

## Build & Test

```sh
make build
make test
```

Build the optional HV worker when `hvc` is installed:

```sh
make worker
```

## Usage

```sh
./build/prism /path/to/repo --gui
./build/prism /path/to/repo --gui-screenshot out.png --theme dark
./build/prism /path/to/repo --tui
./build/prism /path/to/repo --out-dir out --json out/prism.json
```

## License

Licensed under the [Apache License 2.0](LICENSE).
