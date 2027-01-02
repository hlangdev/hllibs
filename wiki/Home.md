# hllibs Wiki

`hllibs` is the official library collection for the [H programming language](https://github.com/hlangdev/H), licensed under the Apache License, Version 2.0 (`hlgpu` is licensed under the BSD 3-Clause License).

The repository contains 45 packages covering windowing, GPU compute, 2D/3D graphics, immediate-mode GUI, terminal UIs, multi-language repository visualization, game engines, networking, web servers, DNS, PostgreSQL, zero-GC I/O and parsers, classical and post-quantum cryptography, JWT/TOTP/PKCE auth, compression, data/document formats (YAML, XML, Markdown, MIME, SVG, PDF), arbitrary-precision math, diffs, cron, globs, property testing, observability metrics, concurrency, CLI parsing, date/timezones, and tensor inference/LoRA training. Each package lives in its own subdirectory with an `h.toml`, `Makefile`, `README.md`, and test suite, most ship a section-3 manual page under `man/man3/`, and the root `hllibs.sig` index (`make sig`) catalogs public API signatures across all 45 packages (199 modules, 9,411 symbols).

## Documentation Map

| Guide | Topics & Packages |
| :--- | :--- |
| [Getting Started](Getting-Started.md) | Pinning packages with `hlpkg`, `h.toml` setup, import paths, running tests, `hllibs.sig`, CLI tools, C ABI targets, and man pages |
| [HV Compatibility](HV-Compatibility.md) | Using `hllibs` packages with HV (`hvc`), strict FFI status, Target sandbox limits, and Host-Worker Mode |
| [Desktop and Graphics](Desktop-and-Graphics.md) | `hlwin`, `hlgpu`, `hlgraphics`, `hlgui`, `hlshaders`, `hlflock`, `hl_image`, `hl_gltf`, `hl_tui`, `hl_prism` |
| [Game and Simulation](Game-and-Simulation.md) | `hl_linalg`, `hl_physics`, `hl_ecs`, `hl_audio`, `hl_gamepad` |
| [Networking and Web](Networking-and-Web.md) | `hlev`, `hl_web`, `hl_ws`, `hl_redis`, `hl_sqlite`, `hl_nogc_io` |
| [Data, Crypto, and Compression](Data-Crypto-and-Compression.md) | `hl_crypto`, `hl_zip`, `hl_zbench`, `hl_wire`, `hl_yaml`, `hl_xml`, `hl_markdown` |
| [Concurrency, CLI, and AI](Concurrency-CLI-and-AI.md) | `hl_pool`, `hl_cli`, `hl_datetime`, `hltensor` |

## Package Index

### Desktop and Graphics

- `hlwin` — Native `@[nogc]` Wayland wire client (Linux, FreeBSD, macOS, optional `zxdg_decoration_manager_v1` SSD), dynamic X11/XWayland, dynamic Win32, and dynamic macOS Cocoa backends with 256-bit held-key tracking, focus state, hidden cursor, pointer lock, and clipboard
- `hlgpu` — Standalone pure-H Vulkan 1.1+ compute runtime, SPIR-V 1.3 `KernelBuilder`, structural verifier, disassembler, memory sub-allocator, external Vulkan interop, and built-in math/ML compute kernels (BSD 3-Clause)
- `hlgraphics` — `@[nogc]` 2D SDF canvas, UTF-8 FreeType text rasterizer with sans-serif/editorial serif discovery (96-bucket alpha cache) and fallback font support, CPU Z-buffer and Vulkan 3D offscreen/swapchain renderers, zero-copy `hlgpu` compute interop, and GPU quirk probe
- `hlgui` — Immediate-mode GUI toolkit built on `hlwin`, `hlgraphics`, and `hlshaders` with 11 built-in `@[nogc]` themes, `ThemeStyle`/`ThemePack` + external TOML/JSON theme files, HiDPI scaling, keyboard shortcuts, tables, trees, splitters, menus, tooltips, toasts, color picker, numeric scrubbers, multiline text input, and dashboard/chart widgets (`stat_card`, `donut_chart`, `treemap`, `node_graph`, `stacked_bar`, `search_input`)
- `hlshaders` — `spirv-val`-verified SPIR-V 1.0 shader packs, pure-H SPIR-V assembler, PBR materials, ocean grid generators, `@[nogc]` Verlet cloth, and SPIR-V 1.3 GPU compute simulation kernels (`gpu_sim`)
- `hlflock` — 100,000-bird murmuration demo with `@[nogc]` worker-thread CPU boids, zero-copy `hlgpu` Vulkan compute boids (`--gpu` / `--cpu`), and `hlwin` + `hlgraphics` Vulkan instanced rendering
- `hl_image` — Pure-H RGBA8 image container, transforms, 3x3 filters, optional Vulkan compute filters (`ImageGpu`), and PPM/QOI/PNG/BMP/TGA/JPEG codecs
- `hl_gltf` — Pure-H glTF 2.0 and GLB v2 loader, sparse accessors, cameras, skinning, morph targets, animation sampling, geometry helpers, and `GltfBuilder` glTF/GLB export
- `hl_tui` — Terminal UI cell buffer with wide-character/emoji width tracking, minimal ANSI diff renderer, constraint/grid layout, dashboard widgets (`draw_stat_card`, `draw_key_hints`, `draw_markdown`, `draw_dep_graph`), charts (`draw_stacked_bar`, `draw_hbar_chart`, `BrailleCanvas`), mouse/paste/focus event parser, Linux/FreeBSD/macOS raw mode, and `VirtualTerminal`
- `hl_prism` — Multi-language repository architecture analyzer and visualizer (82 languages with canonical brand colors, binary/license guardrails, HTML/SVG/JSON exports, native `hlgui` desktop dashboard with 17 built-in + custom themes, 24-bit `hl_tui` terminal dashboard, and pure-H `HVHM` worker IPC with optional `prism_worker.hlv`)
- `hl_svg` — Typed SVG scene builder, XML-escaped serializer, and safe parser built on `hl_xml`
- `hl_pdf` — Multi-page PDF 1.4 writer with Base-14 Type1 fonts, vector primitives, RGB image XObjects, string escaping, and exact byte-offset `xref` generation

### Game and Simulation

- `hl_linalg` — `@[nogc]` 2D/3D/4D vectors, `Mat3`/`Mat4`, quaternions, rays, planes, frustums, AABBs, and `F64` variants
- `hl_math_big` — Arbitrary-precision signed `BigInt` (Knuth Algorithm D division, shifts, two's-complement bitwise ops, `modpow`, `gcd`) and exact base-10 scaled `Decimal` (scientific notation, 6 rounding modes)
- `hl_physics` — `@[nogc]` 2D/3D collision shapes, `Obb2D`, sweeps, flat BVH, layers/sensors, sleeping, 3D joints, rigid-body simulation, and optional GPU batched ray-sphere queries (`PhysicsGpu`)
- `hl_ecs` — Generational entity allocator, sparse-set stores, change-detection ticks, staged `Scheduler`, `Hierarchy`, `CommandBuffer`, and queries
- `hl_audio` — `@[nogc]` sample DSP, WAV/QOA/FLAC/HLAV (`.hlav` v1 LMS/MDCT/Lossless + `HlavStream`) codecs, biquad/delay/reverb, 3D spatial audio, ring buffer, mixer, and dynamic OS audio sinks (Linux, FreeBSD, Windows)
- `hl_gamepad` — Normalized gamepad input with IMU/battery fields, SDL2/3 `gamecontrollerdb.txt` mappings, `@[nogc]` DualSense/DS4/generic USB HID decoders, Linux/FreeBSD `evdev`, Windows XInput and macOS IOKit probes, `InputMap` actions/chords, and `GamepadManager`

### Networking and Web

- `hlev` — Cross-platform `epoll` / `kqueue` / IOCP event loop with H and C11 APIs (Linux, FreeBSD, macOS, Windows)
- `hl_web` — HTTP/1.1 web framework with `:param`/`*wildcard` router, cookies, gzip/auth/body-limit/rate-limit middleware, static `ETag`/`Range`, SSE, chunked decoding, and bounded worker-pool server
- `hl_ws` — RFC 6455 WebSocket framing, `permessage-deflate`, streaming fragments, heartbeat tracking, `ws://`/`wss://` client, and TCP server
- `hl_redis` — Pure-H Redis RESP2/RESP3 wire codec, `redis://`/`rediss://` URLs, TCP/TLS client covering Strings/Hashes/Lists/Sets/Sorted Sets/Streams/Scans/Lua/PubSub, pipelining, transactions, and thread-safe `RedisPool`
- `hl_dns` — RFC 1035 DNS wire codec (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `SRV`, `NS`, `PTR`) with compression-pointer loop guards, `/etc/resolv.conf` parsing, and UDP client with TCP fallback on `TC=1`
- `hl_pg` — PostgreSQL v3 wire framing, `SSLRequest` + `std/tls`, cleartext and SCRAM-SHA-256 (RFC 5802/7677), simple and extended queries, typed row decoders, and literal escaping
- `hl_sqlite` — Dynamic SQLite3 driver (`libsqlite3` / `sqlite3.dll`) via `std/ffi` with WAL `SqlitePool`, streaming `SqliteBlob`, migrations, statement cache, `batch_insert`, `query_map`, and custom scalar/aggregate functions
- `hl_nogc_io` — `@[nogc]` and `--no-gc` file I/O (`NogcFile`, `SliceLineReader`, arena/heap readers), cross-platform IPv4 TCP/UDP sockets, and zero-copy/arena byte, KV, HTTP, CSV, and JSON parsers

### Data, Crypto, and Compression

- `hl_crypto` — SHA-384/512, SHA-3, HMAC, HKDF, PBKDF2, Argon2id, BLAKE3, ChaCha20/XChaCha20-Poly1305, AES-128/256-GCM, X25519, Ed25519, NIST FIPS 203 ML-KEM, IETF X-Wing hybrid KEM, and NIST FIPS 204 ML-DSA
- `hl_auth` — JWT/JWS (`HS256`, `HS512`, `EdDSA`) on `hl_crypto` with `alg: none` and alg-mismatch rejection, JWKS parser, RFC 4226/6238 HOTP/TOTP, and RFC 7636 PKCE S256
- `hl_zip` — Parallel `HLZ1`, `LZ4`, and `Zstandard` (RFC 8878) lossless compression library and `hlz` CLI
- `hl_zbench` — Compression and CPU/GPU tensor benchmark library and `hl-zbench` CLI
- `hl_wire` — MessagePack, CBOR (RFC 8949), and Protobuf binary wire codecs with dynamic `WireVal` tree
- `hl_yaml` — YAML 1.2 Core Schema parser with tags (`!!binary`, custom `!tag`), DoS-bounded anchors/merges, `to_json`/`from_json`, `deep_merge`, path mutations, and pretty emitter
- `hl_xml` — Streaming XML 1.0 tokenizer, W3C Namespaces (`parse_ns`), DOM tree with mutations and cloning, streaming `XmlWriter`, XPath-lite selector, entity codec, and serializer
- `hl_markdown` — CommonMark and GFM Markdown parser with YAML/TOML frontmatter, footnotes, autolink literals, optional smart punctuation, TOC extraction, AST walking, canonical `to_markdown`, and safe HTML/plain-text renderers
- `hl_mime` — RFC 2045/2046 MIME headers (folding and CRLF rejection), quoted-printable, boundary-checked multipart, and RFC 5322 email message builder
- `hl_diff` — Myers line diff, unified diff formatting/parsing/patch apply, and 3-way `merge3` with conflict markers
- `hl_glob` — Glob matcher (`*`, `?`, `**`, char classes, escapes), `.gitignore` matcher, and recursive `walk_dir` / `glob_walk`

### Concurrency, CLI, Date/Time, and AI

- `hl_pool` — Thread pool with optional bounded queue, timed waits, `WaitGroup`, `Barrier`, `Once`, `RwLock`, `Semaphore`, `Latch`, `Channel[T]`, `Future[T]`, `CancelToken` deadlines, `TaskScope`, typed parallel combinators, `ScheduledExecutor`, and `@[nogc]` `AtomicFlag`
- `hl_cli` — Declarative CLI flags, typed options, range/delimited validators, `ArgGroup` constraints, global args, `parse_with_defaults` precedence, subcommands, `--help`, shell completions, and manpage/Markdown docs
- `hl_datetime` — Proleptic Gregorian calendar dates, nanosecond timestamps, business days, ranges, RFC 8536 TZif v1–v4 and POSIX TZ timezones (52 bundled zones + host zoneinfo), RFC 3339, RFC 2822, HTTP dates, and `format_pattern`/`parse_pattern`
- `hl_cron` — 5-field UTC cron expression parser (shorthands, names, `0`/`7` Sunday, Vixie DOM/DOW), `matches_epoch`, and `next_fire`
- `hl_prop` — Deterministic SplitMix64/xoshiro256** property-based testing PRNG, generators, `for_all_*` runners, greedy shrinking, and seed replay
- `hl_metrics` — `Counter`, `Gauge`, `Histogram`, Prometheus text exposition, and W3C Trace Context (`traceparent`/`tracestate`)
- `hltensor` — Tensor compression, CPU SIMD and Vulkan `TensorGpu` GEMV/GEMM + single-submit decode graph, `GpuPrefill`, LoRA I/O, `vram_planner`, hybrid Mamba-2/MoE (`nemotron_h`) and `qwen3_moe` expert streaming, `.safetensors` I/O, BPE tokenizer, and Transformer inference
- `hlqlora` — Pure-H Vulkan LoRA/QLoRA SFT trainer library and CLI (`Q4_K_REP`/`Q8_K_REP`/`F32`, activation caching, `VK_KHR_cooperative_matrix` WMMA acceleration, chunked CE, fused AdamW, atomic `.safetensors` export)

## Quick Links

- Repository: [github.com/hlangdev/hllibs](https://github.com/hlangdev/hllibs)
- API Signature Index: [`hllibs.sig`](https://github.com/hlangdev/hllibs/blob/main/hllibs.sig) (`make sig`)
- Changelog: [CHANGELOG.md](https://github.com/hlangdev/hllibs/blob/main/CHANGELOG.md)
- Contributing: [CONTRIBUTING.md](https://github.com/hlangdev/hllibs/blob/main/CONTRIBUTING.md)
- H compiler and toolchain: [github.com/hlangdev/H](https://github.com/hlangdev/H)
- Per-package manuals: `<pkg>/README.md` and `<pkg>/man/man3/<pkg>.3`
