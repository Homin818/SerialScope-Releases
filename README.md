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
- **Native Rust & Tauri v2 Performance** — ~2 MB installer, low memory footprint, and off-UI-thread serial I/O up to **3,000,000 bps** (+ custom baud rates & toggleable DTR).
- **Binary C-Struct Protocol Decoder** — Paste packed C `struct` layouts with **Sync Header**, **Sync + Length** (vendor variable-length frames), **COBS (`0x00`)**, or **SLIP (`0xC0`)** framing, plus optional trailing **CRC-16 (CCITT-FALSE / Modbus)**, **CRC-8**, **XOR-8**, and **Sum-8** validation with 1-byte sliding-window resync.
- **60fps Multi-Channel Live Oscilloscope** — HiDPI Canvas waveform plotter with per-channel normalization, hover crosshair readout, A/B delta (`ΔV` / `Δt`) cursors, ASCII CSV / `key:value` auto-plotting, and a built-in 50Hz hardware-free simulator.
- **Cross-Platform** — Native signed & notarized builds for **macOS (Apple Silicon & Intel)** and **Windows (x64 & ARM64)**.

---

## Downloads (Latest: `v0.1.5`)

| Platform | Architecture | 1-Click Direct Download | Approx. Size |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (M1 / M2 / M3 / M4) | [Download macOS ARM64 (`.dmg`)](https://serialscope.dev/download/mac-arm64) | ~2.3 MB |
| **macOS** | Intel (x64) | [Download macOS Intel (`.dmg`)](https://serialscope.dev/download/mac-x64) | ~2.5 MB |
| **Windows** | 64-bit (x64) | [Download Windows x64 (`.exe`)](https://serialscope.dev/download/win-x64) | ~1.5 MB |
| **Windows** | ARM64 | [Download Windows ARM64 (`.exe`)](https://serialscope.dev/download/win-arm64) | ~1.4 MB |

> Looking for `.msi` installers, `.app.tar.gz` bundles, checksums, or release notes? See the [Latest Release](https://github.com/Homin818/SerialScope-Releases/releases/latest).

---

## Installation Notes

### macOS
Official macOS builds are **signed and notarized with an Apple Developer ID** — drag `SerialScope.app` into `/Applications` and launch directly without Gatekeeper workarounds.

### Windows
Run the downloaded `*-setup.exe` (or `.msi` from the [Releases page](https://github.com/Homin818/SerialScope-Releases/releases/latest)). If Windows SmartScreen prompts on a newly released build, click **More info → Run anyway**.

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
