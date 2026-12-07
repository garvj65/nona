<div align="center">

# NONA

**Your phone is the controller. Your PC runs the game.**

NONA turns an Android phone into a low-latency game controller for Windows—supporting touch/tilt racing, dual-stick gamepad, and move-and-look layouts—over either a QR-paired local WebSocket companion or direct Bluetooth HID with no PC install. Every control path is designed around stateless 50 Hz state snapshots and deterministic fail-safe neutralization so dropped packets or silent wireless disconnects never leave stuck inputs.

[![NONA checks](https://github.com/garvj65/nona/actions/workflows/ci.yml/badge.svg)](https://github.com/garvj65/nona/actions/workflows/ci.yml)
[![Android preview](https://github.com/garvj65/nona/actions/workflows/android.yml/badge.svg)](https://github.com/garvj65/nona/actions/workflows/android.yml)
![Version](https://img.shields.io/badge/version-0.6.1--preview-ff6b2c)
![Platforms](https://img.shields.io/badge/platforms-Android%209%2B%20%C2%B7%20Windows%2010%2F11-1f2428)
[![License](https://img.shields.io/badge/license-Apache%202.0-1f2428)](LICENSE)

</div>

## Systems & real-time performance

| Metric / property | Verified specification | Evidence / notes |
|---|---|---|
| **Streaming rate** | **50 Hz** coalesced full-state snapshots (20 ms loop) | Button edges sent immediately; 100 ms heartbeat; server caps payload at 1 KB and 120 msg/s (`web/controller.js`, `server.py`) |
| **Measured RTT** | **10–40 ms** round-trip on real hardware | Measured on vivo Y33T (Android 13, Chrome) + Windows laptop (2026-11-16); phone-to-companion ACK RTT, not motion-to-photon ([VALIDATION.md](VALIDATION.md)) |
| **Packet-loss recovery** | **Stateless full-state snapshots** + monotonic `seq` | Dropped frame self-corrects within 20 ms on the next frame with zero state drift; camera deltas bounded (`±96`) and consumed once |
| **Link-drop safety** | **800 ms watchdog** (25 ms tick in `server.py`) | Releases all owned keys, mouse buttons, and axes and disarms output on silence; Stop and window focus loss release immediately |
| **Dual transport** | **Wi-Fi WebSocket** (optional local TLS / WSS) **+ Bluetooth HID** | Wi-Fi: QR-paired browser → FastAPI companion → Windows `SendInput` or virtual Xbox 360 pad. Bluetooth: Kotlin Android app → native HID keyboard/mouse (no PC install) |
| **Automated verification** | **91 unit tests** (55 Python, 23 Node, 13 JVM) + **18 browser smoke** + **Android UI test** | GitHub Actions CI (`ci.yml` on Ubuntu + Windows, `android.yml` with emulator UI test) and `0.6.1-preview` preview APKs |

<div align="center">

<img src="docs/assets/hero.png" alt="NONA laptop dashboard with the phone racing controller in front; Gas is held on the phone and the matching binding lights up on the laptop" width="100%">

<sub>Hold Gas on the phone, and the matching binding lights up on the laptop in the same moment.</sub>

</div>

---

## Choose how to connect

| | **Bluetooth app** | **Wi-Fi browser controller** | **Wi-Fi + virtual Xbox pad** |
|---|---|---|---|
| **Phone** | NONA Android app (`0.6.1-preview` APK) | Chrome; nothing to install | Chrome |
| **PC** | Nothing to install | NONA companion (Python/FastAPI) | Companion + optional driver |
| **PC sees** | A Bluetooth keyboard + mouse | Keyboard + mouse input sent to the game window you choose | An Xbox 360 controller with analog sticks and triggers |
| **Best for** | Roblox-style move & look, quick setup | Racing with tilt, custom key maps, the built-in demos | Games that want a real gamepad |
| **Status** | Preview: CI-tested, first device test pending | Tested on a real phone and laptop (racing + tilt) | CI-tested with a mocked driver |
| **Guide** | [Android Bluetooth](docs/ANDROID_BLUETOOTH.md) | [Quick start](#quick-start-wi-fi) | [Xbox output](docs/GAMEPAD_SETUP.md) |

## Protocol & systems design trade-offs

```mermaid
flowchart LR
  subgraph Phone["Android phone"]
    UI["Chrome controller<br/>touch · tilt · gyro<br/>50 Hz state snapshots"]
    APP["NONA Android app (Kotlin)<br/>InputSession + BluetoothLink"]
  end
  subgraph PC["Windows PC"]
    COMP["FastAPI companion (server.py)<br/>QR token · schema check · 800 ms watchdog"]
    KB["Windows SendInput<br/>keyboard / mouse"]
    XB["Virtual Xbox 360 pad<br/>(optional vgamepad)"]
    HID["Windows Bluetooth HID stack<br/>(no PC install)"]
    GAME(["Game window"])
  end
  UI -- "LAN WebSocket (WS or local TLS WSS)<br/>full snapshots ≤50 Hz · seq · 100 ms heartbeat" --> COMP
  COMP --> KB --> GAME
  COMP --> XB --> GAME
  APP -- "Bluetooth HID reports<br/>8B keyboard + 4B mouse" --> HID --> GAME
```

- **Why 50 Hz full-state snapshots beat delta/event encoding over jittery Wi-Fi:** Edge-triggered key-down/key-up streams accumulate permanent state drift if a single release packet is dropped or reordered over wireless LAN—leaving a key held down indefinitely. NONA instead coalesces continuous state into complete snapshots (held buttons + normalized sticks/triggers) at up to 50 Hz (20 ms interval, with button edges dispatched immediately) tagged with a strictly increasing `seq`. Stale/out-of-order packets close the socket cleanly, and any dropped frame self-corrects within one 20 ms tick with zero state drift. Relative camera movement (`pointer.dx/dy`, bounded to `±96`) is consumed once and never replayed.
- **Why the 800 ms watchdog exists:** Mobile Wi-Fi links fail silently during radio sleep, access-point handoff, or screen lock without sending a clean WebSocket close frame. The companion polls `last_seen` every 25 ms (`server.py`) and releases every owned key, mouse button, and virtual axis—then disarms output—after 800 ms of silence (paired with a 100 ms client heartbeat). Key ownership tracking in `windows_input.py` ensures shared bindings only release when their last mapped action clears, and failed releases are retried before re-arming is allowed.
- **Dual-transport boundary:** The Wi-Fi path uses a Python/FastAPI companion (plain LAN WS by default, or optional local TLS/WSS via `local_tls.py` / `PREPARE_MOTION_HTTPS.bat` when browser motion sensors require a secure context) and supports focus-locked window guarding and optional virtual Xbox output. The Kotlin Android app speaks native Bluetooth HID directly (kept alive across screen lock by a `connectedDevice` foreground service, pausing input immediately off-screen) so Windows requires zero companion software. Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/PROTOCOL.md](docs/PROTOCOL.md) for wire schemas and timing limits.

## Quick start: Wi-Fi

You need Windows 10/11, [Python 3.10+](https://www.python.org/downloads/windows/) (tick **Add python.exe to PATH**), and an Android phone on the same Wi-Fi.

1. **Download** this repo (**Code → Download ZIP**) and extract the whole folder.
2. **Run** `START_WINDOWS.bat`. The first launch installs dependencies, and the dashboard opens at `http://localhost:8765`. Allow Python on **Private** networks if Windows Firewall asks. (For tilt steering over local HTTPS/WSS, run `PREPARE_MOTION_HTTPS.bat` once and launch with `START_MOTION_WINDOWS.bat`; see [docs/MOTION_TEST.md](docs/MOTION_TEST.md).)
3. **Scan** the dashboard QR code with your phone and open it in Chrome. Turn the phone sideways.
4. **Play** the built-in **NONA Sprint** racer straight away. For any other game, pick a profile, click **Enable output**, then click the game window within 4 seconds.

> [!TIP]
> Test the key path before a real game. Pick **Racing · WASD**, click **Enable output**, focus Notepad and press **Gas**. You should see `w`.

## Quick start: Bluetooth

1. Download `nona-android-preview` (`0.6.1-preview`) from the latest green [Android preview run](https://github.com/garvj65/nona/actions/workflows/android.yml) and install the APK.
2. Open NONA → **Set up Bluetooth** → **Pair a new computer**.
3. On the PC: **Settings → Bluetooth & devices → Add device → Bluetooth**, pick the phone and confirm the PIN.
4. NONA connects automatically. Tap **Open controller**, focus your game, then tap **Play**.

The full walkthrough, including Vivo battery settings and the acceptance checklist, is in [docs/ANDROID_BLUETOOTH.md](docs/ANDROID_BLUETOOTH.md).

## Controller layouts

<img src="docs/assets/controller-layouts.png" alt="Four phone layouts: Move & look, Gamepad, Racing and Dual stick" width="100%">

| Layout | Controls | Typical use |
|---|---|---|
| **Move & look** | Floating 8-way stick, swipe camera, optional gyro aim, A/B/X/Y | Roblox and third-person games |
| **Gamepad** | D-pad, diamond face buttons, shoulders, Start/Select | Platformers, browser games |
| **Racing** | Touch wheel or calibrated tilt, pedals, handbrake, nitro | NONA Sprint, JavaScript Racer |
| **Dual stick** | Two analog sticks, A/B/X/Y, LB/RB, LT/RT sliders | Virtual Xbox output |

There are **11 built-in profiles**: Gamepad, Racing, Platformer, Celeste Classic, three Roblox variants, Mouse look and two Xbox. You can remap any of them, save it under the game's name, and export or import it as JSON. Read [how profiles work](docs/ADAPTIVE_PROFILES.md).

## What's in the box

**Input**
- **Steering:** proportional touch steering, plus tilt steering with neutral calibration, dead zone and 20/30/45° range.
- **Movement:** an 8-way stick with equal 45° sectors and hysteresis, so an angled thumb still walks straight.
- **Camera:** relative swipe camera with bounded, consume-once deltas. Optional gyro aim is active only while your thumb is on the look area.
- **Bluetooth racing:** the arrow key is pulsed in proportion to how far you steer (120 ms cycle), so keyboard games get analog-like steering.

**Output**
- **Wi-Fi:** Windows `SendInput` keyboard and mouse, locked to the window you chose.
- **Xbox:** optional virtual Xbox 360 pad with analog sticks and triggers.
- **Bluetooth:** standard keyboard + mouse reports, so Windows needs no driver.

**Safety** (see [Safety by design](#safety-by-design))
- One **Stop** releases everything: keys, buttons, mouse and axes.
- Input stops on timeout, focus change, disconnect, screen lock and profile change.
- Nothing pressed before an interruption is replayed after it.

**Included games**
- **NONA Sprint:** a lap-timed canvas racer with checkpoints, nitro and a pacer car.
- **Neon Run:** a button-response test game.
- **Controller diagnostics:** shows host-side input next to what the operating system detects.

## Project status

Each claim below carries the strongest evidence behind it. [VALIDATION.md](VALIDATION.md) has the full evidence record.

| Capability | Evidence |
|---|---|
| Wi-Fi racing: touch and tilt (NONA Sprint, JavaScript Racer) | **Tested on a real phone and laptop** (vivo Y33T + Windows, Chrome, 10–40 ms controller round trip) |
| Stop / release on Wi-Fi | **Tested on a real phone and laptop** |
| Wi-Fi move & look (Roblox profile) | CI-tested; keyboard-only Roblox play reached, camera path not yet tested on a device |
| Android Bluetooth keyboard + mouse | CI-tested (13 unit, lint, emulator UI); **first device test pending** |
| Virtual Xbox output | CI-tested with a mocked driver; real game not yet tested |
| Native Wi-Fi app pairing, Windows installer, Play Store release | Designed, not built ([roadmap](docs/ROADMAP.md)) |
| Phone as a PS5 DualSense replacement | Later, separate product ([roadmap](docs/ROADMAP.md)) |

## Safety by design

A controller that sticks is worse than no controller. NONA treats key release as a core feature:

- **Output is opt-in.** Wi-Fi output starts off, follows a single window you choose, and stops if that window loses focus.
- **The watchdog releases on silence.** No packet for 800 ms means every key, mouse button and axis is released.
- **No replay.** After any interruption, input stays neutral until you press **Play** or **Enable output** again.
- **Pairing is scoped.** The pairing token rotates on every launch, admin routes accept loopback connections only, and the Bluetooth app sends input only to a computer you chose.

Read [SECURITY.md](SECURITY.md) for the threat model and known limits, such as plain HTTP on the local network for the browser path unless local TLS is enabled.

## Documentation

| Guide | |
|---|---|
| [Android Bluetooth app](docs/ANDROID_BLUETOOTH.md) | Install, pair and run the device acceptance test |
| [Move & look controls](docs/MOBILE_CONTROLS.md) | Floating stick, swipe camera, gyro aim, Roblox setup |
| [Tilt steering](docs/MOTION_TEST.md) | Trusted local HTTPS, calibration, first tilt test |
| [Xbox output](docs/GAMEPAD_SETUP.md) | Optional virtual Xbox controller and driver status |
| [Game profiles](docs/ADAPTIVE_PROFILES.md) | Presets, remapping, saving and import/export |
| [Compatibility](docs/COMPATIBILITY.md) | Tested games, candidates (Roblox, Celeste, TrackMania) and how to report a result |

| Reference | |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Components, transports, input pipeline, design decisions |
| [Protocol](docs/PROTOCOL.md) | WebSocket packets, limits and admin API |
| [Native app pairing](docs/APP_PAIRING.md) | Planned per-device TLS pairing contract |
| [Development](docs/DEVELOPMENT.md) | Run from source, test suites, Android build, CI |
| [Validation](VALIDATION.md) · [Changelog](CHANGELOG.md) · [Roadmap](docs/ROADMAP.md) · [Security](SECURITY.md) | |

## Repository layout

```text
server.py               Companion: pairing, WebSockets, watchdog, profile and output control
windows_input.py        Windows SendInput keyboard/mouse adapter with key ownership tracking
virtual_gamepad.py      Optional virtual Xbox 360 backend (vgamepad / ViGEmBus)
controller_profiles.py  Built-in templates, validation, atomic profile storage
local_tls.py            Optional local HTTPS certificates for browser motion sensors
web/                    Phone controller, laptop dashboard, NONA Sprint, Neon Run, diagnostics
android/                Native Kotlin app: Bluetooth HID link, input session, play surface
tests/                  Python, Node and rendered-browser suites; Android tests live in android/
docs/                   Guides, references and design records
```

## Contributing

Start with [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). Every change runs the Python, Node, browser and Android suites in CI. A pull request should say what it verified on a real device and what it didn't. Contributions are accepted under the Apache License 2.0 (Section 5).

## License

Copyright 2026 Garv Jhajharia. Licensed under the [Apache License 2.0](LICENSE). You may use, modify and distribute it, including commercially, as long as you keep the copyright notice and [NOTICE](NOTICE) and state your changes. The license includes an explicit patent grant. It doesn't grant use of the **NONA** name or logo: forks must ship under their own name.
