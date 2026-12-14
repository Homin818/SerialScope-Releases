# SerialScope

**Lightweight native serial monitor, binary C-struct protocol decoder, and 60fps multi-channel live oscilloscope — built with Rust & Tauri.**

[![Latest Release](https://img.shields.io/github/v/release/Homin818/SerialScope-Releases?style=flat-square)](https://github.com/Homin818/SerialScope-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Homin818/SerialScope-Releases/total?style=flat-square)](https://github.com/Homin818/SerialScope-Releases/releases)
[![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-blue?style=flat-square)](https://github.com/Homin818/SerialScope-Releases/releases/latest)

🌐 **Website:** [serialscope.dev](https://serialscope.dev) &nbsp;·&nbsp; 📦 **Releases:** [Download Latest](https://github.com/Homin818/SerialScope-Releases/releases/latest) &nbsp;·&nbsp; 💬 **Feedback & Bugs:** [Open an Issue](https://github.com/Homin818/SerialScope-Releases/issues)

![SerialScope Demo](./docs/demo.gif)

---

## Why SerialScope?

When debugging MCU firmware over UART, hardware and firmware engineers often end up writing throwaway Python scripts just to unpack binary C structs and plot real-time sensor waveforms. **SerialScope** replaces that ad-hoc workflow with a fast, tiny (~2 MB installer) native desktop app.

### Key Features
- **Native Rust & Tauri Performance** — Low memory footprint and responsive UI even under high-baud-rate continuous streams.
- **Binary C-Struct Protocol Decoder** — Define frame headers and C-style struct layouts directly to unpack framed UART packets in real time without writing parser scripts.
- **60fps Multi-Channel Live Oscilloscope** — Plot decoded sensor and telemetry channels smoothly in real time.
- **Cross-Platform** — Native builds for macOS (Apple Silicon & Intel) and Windows (64-bit).

---

## Downloads (`v0.1.0`)

| Platform | Architecture | Installer | Size |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (M1 / M2 / M3 / M4) | [`SerialScope_0.1.0_aarch64.dmg`](https://github.com/Homin818/SerialScope-Releases/releases/download/v0.1.0/SerialScope_0.1.0_aarch64.dmg) | ~2.0 MB |
| **macOS** | Intel (x64) | [`SerialScope_0.1.0_x64.dmg`](https://github.com/Homin818/SerialScope-Releases/releases/download/v0.1.0/SerialScope_0.1.0_x64.dmg) | ~2.2 MB |
| **Windows** | 64-bit (x64) | [`SerialScope_0.1.0_x64-setup.exe`](https://github.com/Homin818/SerialScope-Releases/releases/download/v0.1.0/SerialScope_0.1.0_x64-setup.exe) | ~1.5 MB |

> Looking for checksums or release notes? See the [Releases page](https://github.com/Homin818/SerialScope-Releases/releases).

---

## Installation Notes

### macOS (Gatekeeper)
If macOS warns about an unidentified developer on first launch, drag `SerialScope.app` into `/Applications` and run:

```bash
xattr -cr /Applications/SerialScope.app
```

### Windows
Run `SerialScope_0.1.0_x64-setup.exe`. If Windows SmartScreen prompts on first launch, click **More info → Run anyway**.

---

## Documentation & Embedded Guides

- [How to Plot Packed C Structs Over UART on macOS & Windows (ESP32 & STM32 Guide)](https://serialscope.dev/guides/plot-c-struct-over-uart)
- [macOS Apple Silicon USB-Serial Debugging Guide (`/dev/cu.usbserial`, CH340, CP210x & 921600 bps)](https://serialscope.dev/guides/macos-usb-serial-debugging)
- [How to Plot Multiple `printf()` Sensor Values Over Serial (ESP32 & STM32 CSV Guide)](https://serialscope.dev/guides/esp32-stm32-csv-serial-plotter)
- [SerialScope vs CoolTerm, Arduino Serial Plotter & Serial Studio (2026 Comparison)](https://serialscope.dev/guides/coolterm-serial-plotter-alternative)

---

## Editions

SerialScope is distributed as a closed-source native desktop application with a **Free** tier for everyday serial monitoring & plotting and a **Pro** license for advanced workflows. See [serialscope.dev](https://serialscope.dev) for full details.

---

## Feedback, Bug Reports & Feature Requests

This repository hosts official release binaries and public issue tracking for SerialScope.
- Found a bug or serial-port compatibility issue? [Open a Bug Report](https://github.com/Homin818/SerialScope-Releases/issues/new)
- Want support for a specific protocol framing format, data type, or OS (e.g., Linux)? [Request a Feature](https://github.com/Homin818/SerialScope-Releases/issues/new)
