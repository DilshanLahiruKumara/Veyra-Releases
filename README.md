# Veyra

**Veyra** is a fast, calm, security-hardened Windows desktop proxy & VPN client powered by `sing-box`.

## Download

Get the latest Windows (x64) builds from the **[Releases](https://github.com/DilshanLahiruKumara/Veyra-Releases/releases)** page:

- **Windows Installer (`Veyra-Setup-*-windows-amd64.exe`)** — Recommended. Includes the optional privileged **TUN Helper Service** for system-wide routing (browsers, games, messaging apps, CLI tools).
- **Portable Archive (`veyra-v*-windows-amd64.zip`)** — No installation or administrator rights required. Runs in **System Proxy** mode.

> Every release includes `SHA256SUMS.txt` so you can verify file integrity before running.

## Key Features

- **System Proxy & System-Wide TUN Modes** — Lightweight proxy mode for browsers/apps, or full-device TUN mode via the least-privilege `VeyraTunService`.
- **Zero-Brick Network Recovery** — Journaled proxy and TUN teardown plus standalone `veyra-restore.exe` so your Windows internet never gets stuck.
- **Smart Subscription Sync** — Path-aware syncing (works cleanly even behind FakeIP routers) with strict SSRF protection.
- **Built-in Diagnostics (Doctor)** — Real-time path verification, latency testing, and clear service/IPC diagnostics.
- **Privacy-First Updates** — Passive status bar update indicator (connected-only background checks, zero telemetry, no forced auto-downloads).

## System Requirements

- Windows 10 or Windows 11 (64-bit / x64)
- WebView2 Runtime (pre-installed on Windows 11)

## Feedback & Bug Reports

Found a bug or have a suggestion? Open an issue in the **[Issues](https://github.com/DilshanLahiruKumara/Veyra-Releases/issues)** tab.

## License & Third-Party Notices

Veyra is proprietary software (`Copyright © 2026 Dilshan Lahiru Kumara. All rights reserved.`). Free for personal use of official compiled binaries.

Veyra bundles `sing-box` as an independent sidecar binary under the **GPL-3.0-or-later** license. Full attributions and upstream source references are included in `THIRD_PARTY_NOTICES.txt` inside every release package.
