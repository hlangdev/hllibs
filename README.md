# hllibs

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Official library collection for the [H](https://github.com/hlangdev/h-lang) programming language and its security-hardened userspace dialect, [HV ("H Vigil")](https://github.com/hlangdev/hv-lang). Packages cover desktop windowing and graphics, GPU compute, game math and simulation, networking, cryptography, compression, serialization formats, concurrency, repository analysis, and tensor inference.

## Quick Start

Requires the [H toolchain](https://github.com/hlangdev/h-lang) (`hlc` and `hlpkg`).

Pin an individual package with `hlpkg`:

```sh
hlpkg pin hl_image
hlpkg sync --locked
```

Import it in H:

```hln
import "hl_image" as img
```

You can also pin the full repository (`hlpkg pin hllibs`) and import packages as `"hllibs/<pkg>"`, or point `h.toml` at a local checkout:

```toml
[dependencies]
hl_image = { github = "hlangdev/hllibs", subdir = "hl_image" }
```

See [Getting Started](wiki/Getting-Started.md) for manifest configuration and submodule imports.

## Using with HV (`.hlv`)

[HV ("H Vigil")](https://github.com/hlangdev/hv-lang) (`hvc`) imports these packages directly with `-I <path/to/hllibs>/<pkg>/src`. No separate fork is needed.

Pure H packages for math, parsing, and crypto (`hl_linalg`, `hl_crypto`, `hl_yaml`, `hl_xml`, `hl_markdown`, and similar) compile and run inside an HV Target sandbox under strict policy. (Note: `hl_crypto` has not been thoroughly tested or audited; do not rely on it to protect real secrets yet.) Packages that touch files or sockets directly (like `hl_sqlite`, `hl_web`, `hl_ws`, or `hl_redis`) pass FFI checks, though the Target sandbox blocks direct OS calls. Use their in-memory helpers or route I/O through the HV Broker instead.

A few packages declare `extern "C"`. Strict builds reject those unless you pass `--allow-trusted-ffi`, which makes sense for compute or compression libraries like `hl_zip` and `hltensor`. Windowing, GPU, and hardware packages (`hlwin`, `hlgpu`, `hlgraphics`, `hlgui`, `hlshaders`, `hl_gamepad`, `hl_tui`, `hlev`, `hlflock`, `hl_nogc_io`) are meant for plain H host code rather than a sandboxed Target.

## Packages

Package guides and API summaries are organized by area in the [wiki](wiki/Home.md) and indexed at [h-lang.dev/hllib](https://h-lang.dev/hllib/):

- **[Desktop and Graphics](wiki/Desktop-and-Graphics.md):** Windowing, software and Vulkan rendering, GPU compute, immediate-mode GUI, shaders, image codecs, glTF, and terminal UI.
- **[Game and Simulation](wiki/Game-and-Simulation.md):** Linear algebra, 2D/3D physics, ECS, audio codecs and playback, and controller input.
- **[Networking and Web](wiki/Networking-and-Web.md):** Async event loop, HTTP web framework, WebSockets, Redis client, SQLite bindings, and `@[nogc]` I/O.
- **[Data, Crypto, and Compression](wiki/Data-Crypto-and-Compression.md):** Cryptographic primitives, compression codecs, binary wire formats, YAML, XML, and Markdown.
- **[Concurrency, CLI, and AI](wiki/Concurrency-CLI-and-AI.md):** Thread pools and channels, CLI argument parsing, date/time handling, repository analysis (`hl_prism`), and quantized tensor inference.

Each package resides in its own top-level directory with `h.toml`, `Makefile`, `README.md`, `src/`, and `tests/`.

## Building and Testing

From the repository root:

```sh
make test     # run package test suites
make test-c   # build libhlev and run C11 smoke tests
make sig      # regenerate the hllibs.sig API signature index
make clean    # remove build artifacts
```

Some packages also provide CLI binaries, C ABI targets, and manual pages (`man/man3/<pkg>.3`). See [Getting Started](wiki/Getting-Started.md) or the individual package `README.md` for package-specific build targets.

## Documentation

- **[Wiki](wiki/Home.md):** Package guides and usage examples.
- **[Library Catalog](https://h-lang.dev/hllib/):** Searchable API index on `h-lang.dev`.
- **[CHANGELOG.md](CHANGELOG.md):** Release history.
- **[CONTRIBUTING.md](CONTRIBUTING.md):** Build, test, and contribution guidelines.
- **[GitHub Releases](https://github.com/hlangdev/hllibs/releases):** Release archives.

## License

Apache License, Version 2.0 (`Copyright (c) 2026 The H Project Contributors`). See [LICENSE](LICENSE). `hlgpu` is licensed under the [BSD 3-Clause License](hlgpu/LICENSE).
