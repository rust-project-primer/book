# Projects

Real-world Rust projects to survey for the patterns they use: repository layout,
tooling, CI, testing, and the other topics the book covers. Selected from the
1000 most-starred Rust repositories on GitHub
(`gh search repos --language=rust --sort=stars`) plus smaller projects the book
discusses, checked on 2026-12-21: not archived, primary language Rust, pushed to
in the last six months.

## Rust toolchain

### Rust

The Rust compiler and standard library.

https://github.com/rust-lang/rust

### Cargo

The Rust package manager and build tool.

https://github.com/rust-lang/cargo

### rust-analyzer

Language server for Rust, used by most editors.

https://github.com/rust-lang/rust-analyzer

### Clippy

The Rust linter.

https://github.com/rust-lang/rust-clippy

### rustfmt

The Rust code formatter.

https://github.com/rust-lang/rustfmt

### Miri

Interpreter for Rust's MIR that detects undefined behaviour.

https://github.com/rust-lang/miri

### rustup

The Rust toolchain installer and manager.

https://github.com/rust-lang/rustup

### mdBook

Builds books from Markdown; this book is built with it.

https://github.com/rust-lang/mdBook

### crates.io

The Rust package registry: an axum backend with an Ember frontend.

https://github.com/rust-lang/crates.io

### RustSec

Advisory database tooling, including cargo-audit.

https://github.com/rustsec/rustsec

### Kani

Model checker for Rust programs.

https://github.com/model-checking/kani

## Cargo plugins and Rust developer tools

### cargo-nextest

Next-generation test runner for Rust.

https://github.com/nextest-rs/nextest

### cargo-deny

Lints dependencies for licenses, advisories, bans and sources.

https://github.com/EmbarkStudios/cargo-deny

### cargo-semver-checks

Detects semver violations in a crate's public API.

https://github.com/obi1kenobi/cargo-semver-checks

### cargo-mutants

Mutation testing for Rust.

https://github.com/sourcefrog/cargo-mutants

### cargo-fuzz

Command-line helpers for fuzzing with libFuzzer.

https://github.com/rust-fuzz/cargo-fuzz

### cargo-hack

Tests feature combinations and other CI helpers.

https://github.com/taiki-e/cargo-hack

### cargo-llvm-cov

LLVM source-based code coverage for Cargo projects.

https://github.com/taiki-e/cargo-llvm-cov

### tarpaulin

Code coverage tool for Rust.

https://github.com/xd009642/tarpaulin

### cargo-machete

Finds unused dependencies quickly, without compiling.

https://github.com/bnjbvr/cargo-machete

### cargo-dist

Builds and publishes release artifacts and installers.

https://github.com/axodotdev/cargo-dist

### release-plz

Publishes crates from CI through a release pull request.

https://github.com/release-plz/release-plz

### cargo-zigbuild

Cross-compiles using Zig as the linker.

https://github.com/rust-cross/cargo-zigbuild

### cargo-xwin

Cross-compiles to the Windows MSVC target from Linux and macOS.

https://github.com/rust-cross/cargo-xwin

### cross

Zero-setup cross-compilation and cross-testing using containers.

https://github.com/cross-rs/cross

### sccache

Compiler cache with local and cloud storage backends.

https://github.com/mozilla/sccache

### samply

Sampling profiler for macOS, Linux and Windows.

https://github.com/mstange/samply

### insta

Snapshot testing library and cargo-insta.

https://github.com/mitsuhiko/insta

### proptest

Hypothesis-like property testing.

https://github.com/proptest-rs/proptest

### Criterion.rs

Statistics-driven benchmarking library.

https://github.com/bheisler/criterion.rs

### typos

Source code spell checker.

https://github.com/crate-ci/typos

### lychee

Fast link checker.

https://github.com/lycheeverse/lychee

### zizmor

Static analysis for GitHub Actions workflows.

https://github.com/zizmorcore/zizmor

## Interop and bindings

### bindgen

Generates Rust FFI bindings to C and C++ headers.

https://github.com/rust-lang/rust-bindgen

### cbindgen

Generates C headers for Rust libraries.

https://github.com/mozilla/cbindgen

### cxx

Safe interop between Rust and C++.

https://github.com/dtolnay/cxx

### PyO3

Rust bindings for the Python interpreter.

https://github.com/PyO3/pyo3

### maturin

Builds and publishes Python packages written in Rust.

https://github.com/PyO3/maturin

### UniFFI

Multi-language bindings generator (Kotlin, Swift, Python).

https://github.com/mozilla/uniffi-rs

### napi-rs

Framework for Node.js add-ons in Rust.

https://github.com/napi-rs/napi-rs

### wasm-bindgen

Interop between Wasm modules and JavaScript.

https://github.com/wasm-bindgen/wasm-bindgen

### Rustler

Safe Rust bridge for Erlang NIFs.

https://github.com/rusterlium/rustler

### windows-rs

Rust bindings for the Windows API.

https://github.com/microsoft/windows-rs

## Languages, compilers and runtimes

### Deno

JavaScript and TypeScript runtime.

https://github.com/denoland/deno

### Gleam

Type-safe language for the Erlang VM and JavaScript.

https://github.com/gleam-lang/gleam

### Typst

Markup-based typesetting system.

https://github.com/typst/typst

### RustPython

Python interpreter written in Rust.

https://github.com/RustPython/RustPython

### Boa

Embeddable JavaScript engine.

https://github.com/boa-dev/boa

### PRQL

Pipelined query language that compiles to SQL.

https://github.com/PRQL/prql

### fish

The user-friendly shell, ported from C++ to Rust.

https://github.com/fish-shell/fish-shell

### Nushell

Shell built around structured data.

https://github.com/nushell/nushell

### Wasmtime

WebAssembly runtime, home of the Cranelift code generator.

https://github.com/bytecodealliance/wasmtime

### tree-sitter

Incremental parsing system for programming tools.

https://github.com/tree-sitter/tree-sitter

## JavaScript and Python tooling

### Ruff

Python linter and formatter.

https://github.com/astral-sh/ruff

### uv

Python package and project manager.

https://github.com/astral-sh/uv

### Biome

Formatter and linter for web projects.

https://github.com/biomejs/biome

### Oxc

JavaScript parser, linter, resolver and transformer.

https://github.com/oxc-project/oxc

### SWC

JavaScript and TypeScript compiler.

https://github.com/swc-project/swc

### Rolldown

JavaScript bundler with a Rollup-compatible API.

https://github.com/rolldown/rolldown

### pixi

Package manager built on the conda ecosystem.

https://github.com/prefix-dev/pixi

## Command-line tools

### ripgrep

Recursive regex search.

https://github.com/BurntSushi/ripgrep

### bat

cat clone with syntax highlighting.

https://github.com/sharkdp/bat

### fd

Fast, user-friendly alternative to find.

https://github.com/sharkdp/fd

### hyperfine

Command-line benchmarking tool.

https://github.com/sharkdp/hyperfine

### Starship

Cross-shell prompt.

https://github.com/starship/starship

### just

Command runner.

https://github.com/casey/just

### mise

Manages dev tool versions, environment variables and tasks.

https://github.com/jdx/mise

### Atuin

Synced, searchable shell history.

https://github.com/atuinsh/atuin

### ast-grep

Structural code search, lint and rewrite.

https://github.com/ast-grep/ast-grep

### watchexec

Runs commands when files change.

https://github.com/watchexec/watchexec

### Hurl

Runs and tests HTTP requests from plain text files.

https://github.com/Orange-OpenSource/hurl

### uutils coreutils

Cross-platform rewrite of the GNU coreutils.

https://github.com/uutils/coreutils

### sudo-rs

Memory-safe implementation of sudo and su.

https://github.com/trifectatechfoundation/sudo-rs

### prek

Git hook manager compatible with pre-commit.

https://github.com/j178/prek

### Zola

Static site generator in a single binary.

https://github.com/getzola/zola

## Version control

### Jujutsu

Git-compatible version control system.

https://github.com/jj-vcs/jj

### gitoxide

Pure Rust implementation of Git.

https://github.com/GitoxideLabs/gitoxide

### Sapling

Scalable source control system (Rust, Python and C++).

https://github.com/meta/sapling

### delta

Syntax-highlighting pager for git diffs.

https://github.com/dandavison/delta

### difftastic

Structural diff that understands syntax.

https://github.com/Wilfred/difftastic

### git-cliff

Changelog generator from Git history.

https://github.com/orhun/git-cliff

### GitButler

Git client built with Tauri.

https://github.com/gitbutlerapp/gitbutler

## Build systems and environments

### Buck2

Build system from Meta, written in Rust.

https://github.com/meta/buck2

### Nix Installer

Installer for Nix with flakes.

https://github.com/DeterminateSystems/nix-installer

### devenv

Declarative developer environments using Nix.

https://github.com/cachix/devenv

### mold

Fast linker.

https://github.com/rui314/mold

## Editors and terminals

### Zed

GPU-accelerated code editor, built on its own GPUI framework.

https://github.com/zed-industries/zed

### Helix

Modal text editor.

https://github.com/helix-editor/helix

### Alacritty

Cross-platform, OpenGL terminal emulator.

https://github.com/alacritty/alacritty

### WezTerm

GPU-accelerated terminal emulator and multiplexer.

https://github.com/wezterm/wezterm

### Zellij

Terminal workspace and multiplexer, with Wasm plugins.

https://github.com/zellij-org/zellij

### Yazi

Terminal file manager built on async I/O.

https://github.com/sxyazi/yazi

## Desktop applications

### RustDesk

Remote desktop application.

https://github.com/rustdesk/rustdesk

### Anki

Spaced repetition flashcard program (Rust core, Python and TypeScript).

https://github.com/ankitects/anki

### Graphite

2D graphics editor running in the browser.

https://github.com/GraphiteEditor/Graphite

### Ruffle

Flash Player emulator, native and Wasm.

https://github.com/ruffle-rs/ruffle

### Rerun

Visualization SDK and viewer for robotics data.

https://github.com/rerun-io/rerun

### Mullvad VPN

VPN client for desktop and mobile.

https://github.com/mullvad/mullvadvpn-app

### niri

Scrollable-tiling Wayland compositor.

https://github.com/niri-wm/niri

## GUI, graphics and games

### Tauri

Framework for desktop and mobile apps with a web frontend.

https://github.com/tauri-apps/tauri

### egui

Immediate mode GUI library.

https://github.com/emilk/egui

### iced

Cross-platform GUI library inspired by Elm.

https://github.com/iced-rs/iced

### Slint

Declarative GUI toolkit, including for embedded devices.

https://github.com/slint-ui/slint

### Vello

GPU compute-centric 2D renderer.

https://github.com/linebender/vello

### Ratatui

Library for terminal user interfaces.

https://github.com/ratatui/ratatui

### winit

Cross-platform window handling.

https://github.com/rust-windowing/winit

### wgpu

Cross-platform graphics API based on WebGPU.

https://github.com/gfx-rs/wgpu

### Bevy

Data-driven game engine.

https://github.com/bevyengine/bevy

### Fyrox

3D and 2D game engine.

https://github.com/FyroxEngine/Fyrox

### Rapier

2D and 3D physics engines.

https://github.com/dimforge/rapier

### Veloren

Multiplayer voxel RPG (GitHub mirror, developed on GitLab).

https://github.com/veloren/veloren

## Web frontend

### Dioxus

Fullstack app framework for web, desktop and mobile.

https://github.com/DioxusLabs/dioxus

### Leptos

Fullstack web framework with fine-grained reactivity.

https://github.com/leptos-rs/leptos

### Yew

Component-based framework for Wasm web apps.

https://github.com/yewstack/yew

### Trunk

Builds and bundles Rust Wasm web apps.

https://github.com/trunk-rs/trunk

## Async, web backend and networking

### Tokio

Asynchronous runtime.

https://github.com/tokio-rs/tokio

### axum

Web framework built on Tokio, Tower and Hyper.

https://github.com/tokio-rs/axum

### tracing

Application-level tracing framework.

https://github.com/tokio-rs/tracing

### hyper

HTTP library.

https://github.com/hyperium/hyper

### Tower

Modular service abstractions for clients and servers.

https://github.com/tower-rs/tower

### reqwest

HTTP client.

https://github.com/seanmonstar/reqwest

### tonic

gRPC client and server implementation (formerly hyperium/tonic).

https://github.com/grpc/grpc-rust

### Actix Web

Web framework.

https://github.com/actix/actix-web

### Rocket

Web framework.

https://github.com/rwf2/Rocket

### Pingora

Cloudflare's framework for building network services and proxies.

https://github.com/cloudflare/pingora

### Linkerd2 proxy

Service mesh data plane proxy.

https://github.com/linkerd/linkerd2-proxy

### quiche

QUIC and HTTP/3 implementation, with a C API.

https://github.com/cloudflare/quiche

### Quinn

Async QUIC implementation.

https://github.com/quinn-rs/quinn

### rustls

TLS library.

https://github.com/rustls/rustls

### Hickory DNS

DNS client, server and resolver.

https://github.com/hickory-dns/hickory-dns

### BoringTun

Userspace WireGuard implementation.

https://github.com/cloudflare/boringtun

### iroh

Peer-to-peer connections dialed by public key.

https://github.com/n0-computer/iroh

### smoltcp

Standalone TCP/IP stack for embedded systems.

https://github.com/smoltcp-rs/smoltcp

## Services and servers

### Vaultwarden

Bitwarden-compatible password manager server.

https://github.com/dani-garcia/vaultwarden

### Vector

Observability data pipeline.

https://github.com/vectordotdev/vector

### Lemmy

Federated link aggregator.

https://github.com/LemmyNet/lemmy

### Stalwart

Mail and collaboration server.

https://github.com/stalwartlabs/stalwart

### Kanidm

Identity management server.

https://github.com/kanidm/kanidm

### Restate

Platform for durable, resilient applications.

https://github.com/restatedev/restate

### kube-rs

Kubernetes client and controller runtime.

https://github.com/kube-rs/kube

### AWS SDK for Rust

Generated AWS SDK, one crate per service.

https://github.com/awslabs/aws-sdk-rust

### workers-rs

Writes Cloudflare Workers in Rust via Wasm.

https://github.com/cloudflare/workers-rs

## Databases and data

### Polars

DataFrame query engine, with Python bindings.

https://github.com/pola-rs/polars

### DataFusion

SQL query engine built on Apache Arrow.

https://github.com/apache/datafusion

### arrow-rs

Rust implementation of Apache Arrow and Parquet.

https://github.com/apache/arrow-rs

### OpenDAL

Unified access layer for storage services.

https://github.com/apache/opendal

### TiKV

Distributed transactional key-value database.

https://github.com/tikv/tikv

### Turso

SQLite-compatible SQL database in Rust.

https://github.com/tursodatabase/turso

### Neon

Serverless Postgres with separated storage and compute.

https://github.com/neondatabase/neon

### Qdrant

Vector database.

https://github.com/qdrant/qdrant

### Meilisearch

Search engine API.

https://github.com/meilisearch/meilisearch

### Tantivy

Full-text search engine library.

https://github.com/quickwit-oss/tantivy

### SurrealDB

Multi-model document-graph database.

https://github.com/surrealdb/surrealdb

### RisingWave

Stream processing database.

https://github.com/risingwavelabs/risingwave

### Materialize

Incrementally maintained SQL views.

https://github.com/MaterializeInc/materialize

### SlateDB

Embedded storage engine on object storage.

https://github.com/slatedb/slatedb

### Garage

S3-compatible object store (GitHub mirror).

https://github.com/deuxfleurs-org/garage

### redb

Embedded key-value database.

https://github.com/cberner/redb

### toyDB

Educational distributed SQL database.

https://github.com/erikgrinaker/toydb

### SQLx

Async SQL toolkit with compile-time checked queries.

https://github.com/transact-rs/sqlx

### Diesel

ORM and query builder.

https://github.com/diesel-rs/diesel

### SeaORM

Async ORM.

https://github.com/SeaQL/sea-orm

### pgrx

Framework for Postgres extensions in Rust.

https://github.com/pgcentralfoundation/pgrx

## Libraries

### Serde

Serialization framework.

https://github.com/serde-rs/serde

### serde_json

JSON support for Serde.

https://github.com/serde-rs/json

### syn

Parser for Rust source code, used by proc macros.

https://github.com/dtolnay/syn

### anyhow

Flexible error type for applications.

https://github.com/dtolnay/anyhow

### thiserror

derive(Error) for libraries.

https://github.com/dtolnay/thiserror

### clap

Command-line argument parser.

https://github.com/clap-rs/clap

### Rayon

Data parallelism library.

https://github.com/rayon-rs/rayon

### Crossbeam

Tools for concurrent programming.

https://github.com/crossbeam-rs/crossbeam

### regex

Regular expressions.

https://github.com/rust-lang/regex

### hashbrown

SwissTable hash map, the std HashMap.

https://github.com/rust-lang/hashbrown

### Jiff

Date and time library.

https://github.com/BurntSushi/jiff

### nom

Parser combinator framework.

https://github.com/rust-bakery/nom

### pest

PEG parser generator.

https://github.com/pest-parser/pest

### image

Image encoding and decoding.

https://github.com/image-rs/image

### indicatif

Progress bars for command-line programs.

https://github.com/console-rs/indicatif

### nix

Bindings to Unix APIs.

https://github.com/nix-rust/nix

### tokenizers

Tokenizers for machine learning, with Python and Node bindings.

https://github.com/huggingface/tokenizers

### Candle

Minimalist machine learning framework.

https://github.com/huggingface/candle

### Burn

Tensor library and deep learning framework.

https://github.com/tracel-ai/burn

### libsignal

Signal Protocol and cryptography, with Java, Swift and TypeScript bindings.

https://github.com/signalapp/libsignal

## Embedded, OS and virtualization

### Embassy

Async embedded framework.

https://github.com/embassy-rs/embassy

### embedded-hal

Hardware abstraction layer traits for embedded systems.

https://github.com/rust-embedded/embedded-hal

### defmt

Efficient deferred formatting for embedded logging.

https://github.com/knurling-rs/defmt

### probe-rs

Debugging and flashing toolkit for embedded targets.

https://github.com/probe-rs/probe-rs

### Tock

Secure embedded operating system for microcontrollers.

https://github.com/tock/tock

### Hubris

Microkernel OS for Oxide's embedded firmware.

https://github.com/oxidecomputer/hubris

### Redox

Microkernel operating system (GitHub mirror, developed on GitLab).

https://github.com/redox-os/redox

### Aya

eBPF library.

https://github.com/aya-rs/aya

### Firecracker

MicroVMs for serverless computing.

https://github.com/firecracker-microvm/firecracker

### Cloud Hypervisor

Virtual machine monitor for cloud workloads.

https://github.com/cloud-hypervisor/cloud-hypervisor

### youki

OCI container runtime.

https://github.com/youki-dev/youki

### Bottlerocket

Operating system for hosting containers.

https://github.com/bottlerocket-os/bottlerocket

## Blockchain

### Reth

Modular Ethereum execution client.

https://github.com/paradigmxyz/reth

### Foundry

Ethereum development toolkit.

https://github.com/foundry-rs/foundry

## Reserve

More candidates, if the main list needs filling out or replacing.

- rustc_codegen_cranelift: Cranelift-based codegen backend for rustc, for faster
  debug builds. https://github.com/rust-lang/rustc_codegen_cranelift
- Salsa: Framework for incremental, on-demand computation, used by
  rust-analyzer. https://github.com/salsa-rs/salsa
- Verus: Formal verification for low-level Rust code.
  https://github.com/verus-lang/verus
- cargo-udeps: Finds unused dependencies using the compiler.
  https://github.com/est31/cargo-udeps
- cargo-edit: Manages dependencies from the command line (cargo upgrade).
  https://github.com/killercup/cargo-edit
- cargo-expand: Shows the result of macro expansion.
  https://github.com/dtolnay/cargo-expand
- cargo-binstall: Installs prebuilt binaries for Rust tools.
  https://github.com/cargo-bins/cargo-binstall
- bacon: Background code checker that reruns cargo on changes.
  https://github.com/Canop/bacon
- flamegraph: Generates flamegraphs, with a cargo subcommand.
  https://github.com/flamegraph-rs/flamegraph
- trybuild: Test harness for compile-fail tests of diagnostics.
  https://github.com/dtolnay/trybuild
- Neon: Rust bindings for native Node.js modules.
  https://github.com/neon-bindings/neon
- rusty_v8: Rust bindings for the V8 JavaScript engine.
  https://github.com/denoland/rusty_v8
- C2Rust: Translates C code to Rust. https://github.com/immunant/c2rust
- Nickel: Configuration language with contracts.
  https://github.com/nickel-lang/nickel
- Rhai: Embedded scripting language for Rust. https://github.com/rhaiscript/rhai
- Wasmer: WebAssembly runtime. https://github.com/wasmerio/wasmer
- Pyrefly: Python type checker and language server.
  https://github.com/pyrefly-org/pyrefly
- Rspack: Webpack-compatible bundler. https://github.com/web-infra-dev/rspack
- Lightning CSS: CSS parser, transformer and minifier.
  https://github.com/parcel-bundler/lightningcss
- Turborepo: Build system for JavaScript monorepos.
  https://github.com/vercel/turborepo
- dprint: Pluggable code formatting platform, with Wasm plugins.
  https://github.com/dprint/dprint
- eza: Modern replacement for ls. https://github.com/eza-community/eza
- zoxide: Smarter cd command. https://github.com/ajeetdsouza/zoxide
- tokei: Counts lines of code. https://github.com/XAMPPRocky/tokei
- bottom: Cross-platform graphical process and system monitor.
  https://github.com/ClementTsang/bottom
- Pagefind: Static search library for websites.
  https://github.com/Pagefind/pagefind
- asciinema: Terminal session recorder. https://github.com/asciinema/asciinema
- gitui: Terminal UI for Git. https://github.com/gitui-org/gitui
- moon: Build system and monorepo tool. https://github.com/moonrepo/moon
- Wild: Fast linker for Linux, written in Rust.
  https://github.com/wild-linker/wild
- Lapce: Code editor. https://github.com/lapce/lapce
- Edit: Microsoft's small terminal text editor.
  https://github.com/microsoft/edit
- Neovide: Graphical Neovim client. https://github.com/neovide/neovide
- Gyroflow: Video stabilization using gyroscope data.
  https://github.com/gyroflow/gyroflow
- espanso: Cross-platform text expander. https://github.com/espanso/espanso
- Smithay: Building blocks for Wayland compositors.
  https://github.com/Smithay/smithay
- A/B Street: Traffic simulation and transport planning.
  https://github.com/a-b-street/abstreet
- Xilem: Experimental native UI framework. https://github.com/linebender/xilem
- Makepad: UI framework and creative development platform.
  https://github.com/makepad/makepad
- macroquad: Simple cross-platform game library.
  https://github.com/not-fl3/macroquad
- h2: HTTP/2 client and server implementation. https://github.com/hyperium/h2
- Loco: Rails-like web framework. https://github.com/loco-rs/loco
- s2n-quic: AWS's QUIC implementation. https://github.com/aws/s2n-quic
- rust-libp2p: The libp2p networking stack.
  https://github.com/libp2p/rust-libp2p
- Svix: Webhooks service. https://github.com/svix/svix-webhooks
- Windmill: Workflow and internal-app platform.
  https://github.com/windmill-labs/windmill
- Mountpoint for S3: Mounts an S3 bucket as a local file system.
  https://github.com/awslabs/mountpoint-s3
- delta-rs: Native Delta Lake library, with Python bindings.
  https://github.com/delta-io/delta-rs
- LanceDB: Embedded retrieval library for multimodal AI.
  https://github.com/lancedb/lancedb
- Quickwit: Search engine for observability data.
  https://github.com/quickwit-oss/quickwit
- InfluxDB: Time series database. https://github.com/influxdata/influxdb
- Databend: Cloud data warehouse. https://github.com/databendlabs/databend
- GreptimeDB: Observability database. https://github.com/GreptimeTeam/greptimedb
- rusqlite: SQLite bindings. https://github.com/rusqlite/rusqlite
- ParadeDB: Postgres extensions for search and analytics.
  https://github.com/paradedb/paradedb
- parking_lot: Compact synchronization primitives.
  https://github.com/Amanieu/parking_lot
- chrono: Date and time library. https://github.com/chronotope/chrono
- Logos: Lexer generator. https://github.com/maciejhirsz/logos
- rkyv: Zero-copy deserialization framework. https://github.com/rkyv/rkyv
- notify: Cross-platform file system notifications.
  https://github.com/notify-rs/notify
- nalgebra: Linear algebra library. https://github.com/dimforge/nalgebra
- ndarray: N-dimensional arrays. https://github.com/rust-ndarray/ndarray
- rage: File encryption tool and library (age). https://github.com/str4d/rage
- OpenSK: Security key firmware. https://github.com/google/OpenSK
- Asterinas: Linux-compatible kernel. https://github.com/asterinas/asterinas
- Lighthouse: Ethereum consensus client. https://github.com/sigp/lighthouse
