# CLAUDE.md — AI Assistant Guide for Sudo for Windows

This file provides context and conventions for AI assistants working in this repository.

---

## Project Overview

**Sudo for Windows** is a Microsoft-developed implementation of the `sudo` command for Windows 11 (build 26045+). It allows users to run elevated commands from unelevated terminal sessions without spawning a new window.

- **Primary language:** Rust (2021 edition)
- **Supporting languages:** C (RPC and ETW event logging)
- **Platform:** Windows only (x86_64 and i686; ARM64 mentioned but not CI-tested)
- **Current version:** 1.0.1

---

## Repository Structure

```
sudo/
├── sudo/                     # Main Rust binary crate
│   ├── src/
│   │   ├── main.rs           # CLI entry point, argument parsing
│   │   ├── run_handler.rs    # Process spawning and stdio handling
│   │   ├── elevate_handler.rs# Elevation RPC server setup
│   │   ├── rpc_bindings.rs   # RPC data structures
│   │   ├── rpc_bindings_client.rs  # RPC client bindings
│   │   ├── rpc_bindings_server.rs  # RPC server bindings
│   │   ├── helpers.rs        # Utility functions, SudoMode, path handling
│   │   ├── logging_bindings.rs     # ETW event logging integration
│   │   ├── tracing.rs        # Tracing support
│   │   ├── messages.rs       # User-facing messages
│   │   ├── r.rs              # Resource string helpers
│   │   └── tests/mod.rs      # Unit tests
│   ├── Resources/en-US/Sudo.resw   # Localized strings (Win32 resource file)
│   ├── build.rs              # Build script: MIDL, ETW, resource embedding
│   └── Cargo.toml
├── sudo_events/              # ETW event logging library crate
├── win32resources/           # Win32 resource string loading library
├── cpp/
│   ├── rpc/                  # RPC interface definition and C wrapper
│   │   ├── sudo_rpc.idl      # MIDL interface definition
│   │   ├── sudo_rpc.acf      # ACF configuration for MIDL
│   │   └── RpcClient.c       # C wrapper for RPC client (SEH handling)
│   └── logging/              # ETW provider implementation
│       ├── EventViewerLogging.c
│       └── instrumentation.man     # Windows Event manifest
├── docs/                     # Documentation and images
├── tools/                    # Testing utilities (tests.ipynb)
├── scripts/                  # Build and utility scripts (PowerShell)
├── .github/
│   ├── workflows/pr-build.yaml     # CI pipeline
│   └── actions/fix-environment/    # MSVC/SDK path setup action
├── .pipelines/               # Microsoft internal OneBranch pipelines
├── Cargo.toml                # Workspace root
├── .cargo/config.toml        # Compiler flags, CRT linking, shadow stack
└── Building.md               # Build setup instructions
```

---

## Architecture

### Two-Process Elevation Model

The core design uses two cooperating processes:

1. **Unelevated client** — The `sudo` process the user invokes. It connects to an already-running elevated instance (or requests UAC elevation to create one) via RPC.
2. **Elevated server** — Spawned via UAC, listens on a local ALPC RPC endpoint, creates and manages the elevated target process.

### Operational Modes (`SudoMode` in `helpers.rs`)

| Mode | Behavior |
|------|----------|
| `Disabled` | sudo is policy-disabled |
| `ForceNewWindow` | Always opens a new elevated window |
| `DisableInput` | Elevated process has no stdin |
| `Normal` | Full inline elevation (stdin/stdout/stderr inherited) |

### RPC Communication

- Uses Windows ALPC-based local RPC (defined in `cpp/rpc/sudo_rpc.idl`)
- MIDL compiler generates C stubs; `RpcClient.c` wraps them to handle SEH exceptions (which cannot cross Rust FFI boundaries)
- Nonce-based anti-spoofing to prevent ALPC endpoint hijacking
- **Important:** Changes to `.idl`, `RpcClient.c`, and `rpc_bindings_*.rs` must be kept in sync manually

### ETW Event Logging

- `cpp/logging/EventViewerLogging.c` implements an ETW provider
- `instrumentation.man` defines the event manifest
- `sudo_events/` crate wraps the provider via macros
- Used for security audit trails in Windows Event Viewer

---

## Build System

### Prerequisites

- Rust toolchain (stable, via `rustup`)
- Windows SDK (for MIDL compiler and headers)
- MSVC C/C++ compiler (`cl.exe`)
- Visual Studio (for SDK path detection in `build.rs`)

See `Building.md` for full setup instructions.

### Common Commands

```bash
# Build (Dev branding — all features enabled, default)
cargo build

# Build for specific architecture
cargo build --target x86_64-pc-windows-msvc
cargo build --target i686-pc-windows-msvc

# Build with specific branding
cargo build --no-default-features --features Inbox
cargo build --no-default-features --features Stable

# Run tests
cargo test
cargo test --target x86_64-pc-windows-msvc

# Code quality
cargo fmt --all
cargo fmt --all -- --check    # Check only (used in CI)
cargo clippy --all

# Full quality check (mirrors CI)
cargo fmt --all -- --check && cargo clippy --all && cargo test
```

### Build Script (`sudo/build.rs`)

The build script handles:
1. **SDK detection** — Finds Windows SDK via Visual Studio registry keys
2. **MIDL compilation** — Generates RPC stubs from `sudo_rpc.idl`
3. **C compilation** — Compiles `RpcClient.c` and `EventViewerLogging.c`
4. **Resource embedding** — Embeds Windows manifest and `.resw` resources
5. **ETW manifest processing** — Generates event logging code

### Feature Flags / Brandings

Defined in `sudo/Cargo.toml`. Mutually exclusive — use exactly one:

| Feature | Description |
|---------|-------------|
| `Dev` (default) | All features enabled, local development builds |
| `Stable` | Stable GitHub release builds |
| `Inbox` | Ships with Windows OS — most restrictive, most stable |

When adding new features (especially behavior changes), gate them behind feature flags. Community contributions should use feature flags as described in `CONTRIBUTING.md`.

---

## Development Conventions

### Rust

- Edition 2021
- Use `windows::Win32` crate bindings for Windows API calls
- Use `unsafe` blocks only where required by FFI or Win32 API
- Handle errors via `windows::core::HRESULT` / `windows::core::Result`
- Use RAII patterns for handle management (see `OwnedReghandle`)
- String resources must go through the Win32 resource system (`win32resources`) for localization — do not hardcode user-visible strings

### C Code

- Formatted with `.clang-format` (Microsoft style, no column limit)
- RPC client wrapper (`RpcClient.c`) exists specifically to catch SEH exceptions before they cross the FFI boundary — do not call MIDL-generated stubs directly from Rust
- Any new C functions called from Rust must be declared with `extern "C"` and added to the corresponding `rpc_bindings_*.rs`

### Localization

- User-visible strings are stored in `sudo/Resources/en-US/Sudo.resw`
- Loaded at runtime via `LoadStringW` through the `win32resources` crate
- `clap` is configured without `suggestions` feature to avoid non-localizable output
- ETW event messages are defined in `instrumentation.man`

### Security

- Never bypass nonce validation in RPC communication
- Security vulnerabilities must be reported to MSRC (not GitHub issues) — see `SECURITY.md`
- Any change to elevation logic, process creation, or token handling requires careful review
- Use Windows audit logging (`logging_bindings.rs`) for elevation events

---

## CI/CD

### GitHub Actions (`.github/workflows/pr-build.yaml`)

Triggered on pull requests and pushes to `main`. Runs on `windows-2022` runners.

**Matrix:**
- Architectures: `x86_64-pc-windows-msvc`, `i686-pc-windows-msvc`
- Brandings: `Inbox`, `Stable`, `Dev`

**Steps:**
1. `cargo fmt --all -- --check` — Formatting must pass
2. `cargo test --no-default-features --features <branding> --target <arch>` — All tests must pass
3. `cargo clippy` — No lint warnings allowed

**All three checks must pass before merging.**

### Internal Pipelines (`.pipelines/`)

Microsoft OneBranch pipelines for official builds. These are internal and not runnable in the open-source context.

---

## Testing

### Unit Tests

Located in `sudo/src/tests/mod.rs`. Run with:

```bash
cargo test
```

Tests cover:
- `SudoMode` enum conversions (from registry values, string parsing)
- `generate_rpc_endpoint_name()` and related helpers
- Path validation utilities

### Manual Testing

`tools/tests.ipynb` — A Jupyter notebook with manual test scenarios for interactive testing on a real Windows system.

### ETW Logging (local testing)

To verify Event Viewer integration locally:
1. Register the manifest: `wevtutil im cpp/logging/instrumentation.man /rf:<path-to-exe> /mf:<path-to-exe>`
2. Run sudo commands and check the `Microsoft-Windows-Sudo/Operational` log channel

---

## Key Files Quick Reference

| File | Purpose |
|------|---------|
| `sudo/src/main.rs` | CLI parsing, mode routing |
| `sudo/src/run_handler.rs` | Core process execution logic |
| `sudo/src/elevate_handler.rs` | RPC elevation server |
| `sudo/src/helpers.rs` | `SudoMode`, utilities, env handling |
| `sudo/src/logging_bindings.rs` | ETW audit logging |
| `cpp/rpc/sudo_rpc.idl` | RPC interface (source of truth for protocol) |
| `cpp/rpc/RpcClient.c` | C wrapper (SEH bridge) |
| `sudo/build.rs` | Build orchestration (MIDL, C compilation, resources) |
| `sudo/Resources/en-US/Sudo.resw` | Localized user-facing strings |
| `.cargo/config.toml` | Linker flags, CRT, shadow stack |
| `Building.md` | Developer setup instructions |
| `CONTRIBUTING.md` | Contribution process and feature flag policy |
| `SECURITY.md` | Vulnerability reporting (MSRC) |

---

## Important Warnings

1. **Windows-only:** This project does not build on Linux/macOS. All development and CI runs on Windows. Do not attempt cross-platform abstractions.
2. **RPC IDL sync:** `sudo_rpc.idl`, `RpcClient.c`, and both `rpc_bindings_*.rs` files must stay manually synchronized. Changes to the IDL require regenerating and updating all three.
3. **No hardcoded strings:** User-visible text must use the Win32 resource system for localization.
4. **Security sensitivity:** The elevation mechanism is a security boundary. Changes to token handling, process creation, or RPC validation need extra scrutiny.
5. **Feature flag discipline:** New behaviors (especially those changing elevation semantics) must be gated behind feature flags — see `docs/versions.md` and `CONTRIBUTING.md`.
