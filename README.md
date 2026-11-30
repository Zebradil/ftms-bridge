# ftms-bridge

Bridges a BLE FTMS treadmill to ANT+ (Garmin watches) and re-advertises as a BLE peripheral for mobile app control.

Inspired by [roethigj/blebridge](https://github.com/roethigj/blebridge), which this project started as a fork of. It has since been rewritten in Rust (see [ADR-0001](docs/adr/0001-rust-rewrite.md)) and is maintained independently.

## How it works

A single static Rust binary plays three roles (terms in [CONTEXT.md](CONTEXT.md)):

- **Treadmill Link** (`src/link.rs`) — BLE central: keeps discovering, connects to the treadmill's FTMS service within seconds of it powering on, and subscribes to its notifications
- **ANT Broadcaster** (`src/ant.rs`, `src/sdm.rs`) — broadcasts speed, distance and strides as an ANT+ Stride & Distance Sensor (device type 124) for Garmin watches; silent while no treadmill is connected
- **App Endpoint** (`src/app_endpoint.rs`) — BLE peripheral advertising as `BLE_Bridge_Treadmill`; forwards the treadmill's FTMS notifications to mobile apps verbatim ([ADR-0002](docs/adr/0002-raw-ftms-passthrough.md))

With a single usable Bluetooth adapter the bridge runs in Degraded Mode: the App Endpoint is off, the watch still gets data.

Failures are crash-only: a vanished treadmill is retried, anything unexpected exits nonzero and Docker restarts the container.

## Hardware requirements

| Component                 | Purpose                                       |
| ------------------------- | --------------------------------------------- |
| Bluetooth adapter #1      | Connect to treadmill (BLE FTMS central)       |
| Bluetooth adapter #2      | Re-advertise for mobile app (BLE GATT server) |
| ANT+ USB stick            | Transmit stride/distance data to Garmin watch |
| FTMS-compatible treadmill | Data source                                   |

The Raspberry Pi 3B has one onboard Bluetooth adapter (hci0, BT 5.0). A second USB Bluetooth dongle and an ANT+ USB stick (Dynastream ANTUSB2) must be connected.

## Prerequisites

**On the Raspberry Pi:**

- Docker and Docker Compose
- BlueZ running (`systemctl status bluetooth`)
- Two Bluetooth adapters and one ANT+ USB stick connected
- Recommended BlueZ host config (`/etc/bluetooth/main.conf`, then
  `systemctl restart bluetooth`):

  ```ini
  [General]
  # LE-only: dual-mode adapters otherwise trigger a second (BR/EDR) pairing
  # prompt on phones; everything the bridge does is LE.
  ControllerMode = le
  # Let a phone that "forgot" the bridge re-pair without manually wiping the
  # stale bond on the Pi (default "never" makes re-pairing loop forever).
  JustWorksRepairing = always

  [GATT]
  # Disable EATT. bluetoothd otherwise opens an Enhanced ATT channel (PSM
  # 0x27) to every connected phone; EATT requires encryption, so the kernel
  # follows up with an SMP Security Request and the phone shows a pairing
  # prompt. FTMS needs no pairing at all (a real treadmill never prompts).
  Channels = 1
  ```

- Recommended: auto-restart bluetoothd on crash (BlueZ 5.55 can SEGV on
  disconnects; systemd does not restart it by default):

  ```sh
  sudo mkdir -p /etc/systemd/system/bluetooth.service.d
  printf "[Service]\nRestart=on-failure\nRestartSec=2\n" |
    sudo tee /etc/systemd/system/bluetooth.service.d/restart.conf
  sudo systemctl daemon-reload
  ```

**On the build machine** (only to build your own image; end users pull the published one):

- Nix with flakes (provides the toolchain via the repo devshell / direnv)
- Docker with buildx (used only to wrap the prebuilt binary in a scratch image)

No QEMU needed — the cross-compile is static musl, not emulation.

## Deployment target

Docker commands in this README require `DOCKER_HOST` to point at the Pi:

```bash
export DOCKER_HOST=ssh://pi@<pi-host>
```

Set it in your shell, a `.envrc` (with [direnv](https://direnv.net/)), or your CI environment. Without it, commands run against your local Docker daemon.

## Configuration

All settings are optional environment variables on the container (see `compose.example.yaml`):

| Variable                     | Default                | Description                                                                                                                                  |
| ---------------------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `FTMS_BRIDGE_TREADMILL_MAC`  | unset: first FTMS device found | Pin the treadmill, e.g. when its FTMS UUID only appears after connecting                                                             |
| `FTMS_BRIDGE_BLE_NAME`       | `BLE_Bridge_Treadmill` | Name the App Endpoint advertises to mobile apps                                                                                              |
| `FTMS_BRIDGE_LINK_ADAPTER`   | auto                   | Adapter (`hciN`) for the Treadmill Link                                                                                                      |
| `FTMS_BRIDGE_APP_ADAPTER`    | auto                   | Adapter (`hciN`) for the App Endpoint; must differ from the Link adapter                                                                     |
| `FTMS_BRIDGE_SKIP_ADAPTERS`  | none                   | Comma- or space-separated adapter names or MACs never to touch (e.g. a dongle that crashes BlueZ when probed)                                          |
| `ANT_DEVICE_NUMBER`          | `12345`                | ANT+ device number the watch pairs with                                                                                                      |
| `RUST_LOG`                   | `info`                 | Log filter ([`tracing` `EnvFilter`](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/filter/struct.EnvFilter.html) syntax) |

Automatic adapter selection probes which adapters can advertise: the Link gets first pick, the App Endpoint takes a different advertise-capable adapter. With none left, the bridge runs in Degraded Mode.

## Deployment

### 1. Set up ANT+ udev rules on the Pi

Run the following **on the Pi**:

```bash
sudo tee /etc/udev/rules.d/42-ant-usb-sticks.rules > /dev/null << EOF
SUBSYSTEM=="usb", ATTR{idVendor}=="0fcf", ATTR{idProduct}=="1008", MODE="0666"
SUBSYSTEM=="usb", ATTR{idVendor}=="0fcf", ATTR{idProduct}=="1009", MODE="0666"
EOF
sudo udevadm control --reload-rules && sudo udevadm trigger --subsystem-match=usb --attr-match=idVendor=0fcf
```

### 2. Build and deploy the Rust bridge

The Rust bridge is the deployment target (see `docs/adr/0001-rust-rewrite.md`).
Build the image locally and push it to the Pi in one step — no building on the
resource-constrained Pi:

```bash
mise run deploy-rust          # cross-builds ftms-bridge:local, loads it onto the Pi, then `up -d`
```

Under the hood `deploy-rust` runs `build-rust` (nix pkgsCross → static-musl
binary → `ftms-bridge:local` image tar via buildx) and then loads the tar onto the
Pi and starts `compose.rust.yaml`. Select the arch with `TARGET_ARCH` (default
`arm64`, the Pi):

```bash
TARGET_ARCH=amd64 mise run build-rust   # build only, e.g. for an x86_64 test host
```

`build-rust` uses nix pkgsCross, not `cross`, because `cross` breaks inside the
nix devshell. `mise run build-rust-cross` keeps the CI `cross` recipe for a
clean shell.

**End users** (no repo checkout / mise): copy `compose.example.yaml` to the host
and run the published ghcr image directly:

```bash
docker compose -f compose.example.yaml pull && docker compose -f compose.example.yaml up -d
```

### 3. Check logs

```bash
mise run logs
```

## App Endpoint validation

After deploying the Rust bridge, a Linux laptop with Bluetooth can validate the
same BLE behavior you would inspect with nRF Connect:

```bash
nix run .#test-bt
```

The test scans for `BLE_Bridge_Treadmill`, connects to it as a mobile app would,
reads the proxied FTMS range characteristics (`2AD4`, `2AD5`), subscribes to the
FTMS notification characteristics (`2ACD`, `2ADA`, `2AD3`), prints raw payloads
as hex, and fails if no `2ACD` treadmill measurement notifications arrive during
the capture window.

Use it in two passes:

1. With the treadmill off, run `nix run .#test-bt -- --capture-seconds 5 --allow-no-frames`
   and confirm the bridge advertises and connects while idle. No live `2ACD`
   frames are expected.
2. With the treadmill on and walking, run `nix run .#test-bt`; it should print
   repeated `2ACD` hex frames and exit successfully.

Options:

```bash
nix run .#test-bt -- --name My_Bridge_Name       # if FTMS_BRIDGE_BLE_NAME is set
nix run .#test-bt -- --address AA:BB:CC:DD:EE:FF # skip scan and connect directly
nix run .#test-bt -- --capture-seconds 60        # longer live capture
nix run .#test-bt -- --allow-no-frames           # idle-mode check
```

The script matches by advertised name rather than any FTMS device so it does not
accidentally connect to the physical treadmill when both are visible.

## Troubleshooting

**Container won't start / exits immediately**

Check logs: `docker compose logs ftms-bridge`

**Bluetooth adapter not found / cannot power adapter**

`NET_ADMIN` capability is required to power BT adapters on and off. If it still fails, try `privileged: true` in your compose file.

**ANT+ stick not visible in container**

Verify udev rules applied (on the Pi): `ls -la /dev/bus/usb/001/` — the ANT+ device (`0fcf:1008`) should have `rw` for all users.

If a kernel module has claimed the stick, run on the Pi:

```bash
echo "blacklist ant_usb" | sudo tee /etc/modprobe.d/blacklist-ant.conf && sudo reboot
```

**Wrong adapter used for the Treadmill Link or App Endpoint**

The startup log names the adapter chosen for each role. List the adapters on the Pi (the image is `FROM scratch` and has no `bluetoothctl`):

```bash
bluetoothctl list
```

Pin roles with `FTMS_BRIDGE_LINK_ADAPTER` / `FTMS_BRIDGE_APP_ADAPTER`, or exclude a misbehaving dongle with `FTMS_BRIDGE_SKIP_ADAPTERS` (see [Configuration](#configuration)).

**Treadmill not found (scanning indefinitely)**

- Ensure the treadmill is powered on and advertising FTMS
- Verify no other device is already connected to the treadmill's BLE FTMS service

**D-Bus errors**

Ensure `/run/dbus` is mounted (see `compose.example.yaml`) and BlueZ is running on the Pi:

```bash
systemctl is-active bluetooth
```
