# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ftms-bridge** bridges a BLE FTMS treadmill to ANT+ Garmin watches and mobile apps simultaneously:
- Connects to treadmill as a BLE client (FTMS service, UUID 1826)
- Re-advertises treadmill as `BLE_Bridge_Treadmill` BLE peripheral for mobile apps
- Transmits treadmill metrics to Garmin via ANT+ Stride & Distance Sensor (device type 124)

Designed for Raspberry Pi 3B+ (arm64), deployed headless via Docker as a single
static Rust binary. Domain terms are defined in `CONTEXT.md`; use them exactly.
Design decisions live in `docs/adr/`.

## Building and Testing

The crate depends on BlueZ/D-Bus and libusb, so it builds and tests on Linux
only (`cargo test` fails on macOS with "Unsupported platform."). CI runs
`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test`.

## Building and Deploying (Docker)

Build locally and push to the Pi (`DOCKER_HOST` from `.envrc`):

```bash
mise run build-rust        # nix pkgsCross -> static-musl binary -> ftms-bridge:local tar (TARGET_ARCH=arm64|amd64, default arm64)
mise run deploy-rust        # build-rust, then load the tar onto the Pi and `compose -f compose.rust.yaml up -d`
mise run logs
```

- `build-rust` uses **nix pkgsCross**, not `cross`: on a nix-managed host the
  devshell's nix compiler env leaks into `cross`'s build container and breaks it.
  `mise run build-rust-cross` keeps the CI `cross` recipe for a clean shell.
- Deploy paths: `deploy-rust` = locally built `ftms-bridge:local` (dev,
  `compose.rust.yaml`, `pull_policy: never`); `deploy-rust-ghcr` = published
  ghcr image (end users copy `compose.example.yaml`).
- Buildx runs locally (`DOCKER_HOST=''` in the task); load + compose target the
  Pi. No QEMU needed — the cross-compile is static musl, not emulation.

CI: `.github/workflows/ci.yaml` (Rust checks) and `release.yaml` (tagged
`cross` build + multi-arch ghcr push).

## Architecture

`src/main.rs` reads configuration from environment variables, assigns Bluetooth
adapters to roles, and starts the three roles:

- **Treadmill Link** (`src/link.rs`) — BLE central. Continuous discovery,
  connects to the treadmill, subscribes to Treadmill Measurement (`2ACD`) and,
  when the App Endpoint runs, Fitness Machine Status (`2ADA`) and Training
  Status (`2AD3`). Returns to Idle and rediscovers on disconnect.
- **ANT Broadcaster** (`src/ant.rs`) — drives the pure SDM page engine
  (`src/sdm.rs`, no I/O, injected timestamps) over the ANT+ USB stick. Silent
  while Idle.
- **App Endpoint** (`src/app_endpoint.rs`) — BLE peripheral. Forwards the three
  notification characteristics verbatim (ADR-0002) and proxies the treadmill's
  read characteristics (`2ACC`, `2AD4`, `2AD5`), with fallbacks from
  `src/ftms.rs` when the treadmill lacks them or is absent.

`src/ftms.rs` holds FTMS UUIDs and the only parsing the bridge does:
instantaneous speed from `2ACD`, for the ANT Broadcaster.

Adapter selection: overrides win; otherwise the bridge probes which adapters can
register an advertisement. The Link gets first pick, the App Endpoint takes a
different advertise-capable adapter. With one usable adapter it runs in
Degraded Mode (App Endpoint off).

Failure model is crash-only: a vanished treadmill is normal and re-loops; any
unexpected BlueZ/D-Bus error exits nonzero and Docker restarts the container.

## Configuration (environment variables)

| Variable | Default | Purpose |
|----------|---------|---------|
| `FTMS_BRIDGE_TREADMILL_MAC` | first FTMS device found | Pin the treadmill |
| `FTMS_BRIDGE_BLE_NAME` | `BLE_Bridge_Treadmill` | App Endpoint advertised name |
| `FTMS_BRIDGE_LINK_ADAPTER` / `FTMS_BRIDGE_APP_ADAPTER` | auto | Pin adapter roles (`hciN`) |
| `FTMS_BRIDGE_SKIP_ADAPTERS` | none | Adapter names/MACs never touched |
| `ANT_DEVICE_NUMBER` | `12345` | ANT+ device number for watch pairing |
| `RUST_LOG` | `info` | `tracing` filter |

## Test tooling

Standalone Python scripts, not part of the bridge:

- `tools/test_bt.py` (`nix run .#test-bt`) — acts as a mobile app against the App Endpoint
- `tools/fake_treadmill.py` — simulated FTMS treadmill for end-to-end tests without hardware
- `tools/capture_ftms.py` — records real treadmill frames into `tests/fixtures/ftms/`
- `tests/test_ftms_fixtures.py` — self-check for the fixture format
