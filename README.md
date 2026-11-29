<div align="center">
<img src="https://nothingjustacode.github.io/images/icons/iAether.png" width="100"/>
  
# Aether

**The download manager that bonds every network you own into one.**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=38BDF8&center=true&vCenter=true&width=640&lines=Wi-Fi+%2B+Ethernet+%2B+Hotspot+%3D+one+download;Up+to+16+parallel+connections+per+file;Pause.+Resume.+Never+lose+progress.)](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager)

[![Release](https://img.shields.io/github/v/release/Nothing-Just-a-Code/Aether-Download-Manager?style=for-the-badge&color=38BDF8)](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Nothing-Just-a-Code/Aether-Download-Manager/total?style=for-the-badge&color=22C55E)](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager/releases)
[![Platform](https://img.shields.io/badge/Windows_10_%7C_11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-installation)
[![Price](https://img.shields.io/badge/price-Free-22C55E?style=for-the-badge)](#-installation)
[![Stars](https://img.shields.io/github/stars/Nothing-Just-a-Code/Aether-Download-Manager?style=for-the-badge&color=EAB308)](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager/stargazers)

[Overview](#-overview) · [Features](#-features) · [Install](#-installation) · [Screenshots](#-screenshots) · [Changelog](#-changelog) · [FAQ](#-faq)

</div>

---

## 📖 Overview

Aether combines multiple internet adapters on your machine — Wi-Fi, Ethernet, mobile hotspots — into a single bonded connection. Downloads split across all available networks simultaneously, giving you the combined bandwidth of every active connection.

```text
 one file, three networks (example)

 Wi-Fi      ───  80 Mbps ─┐
 Ethernet   ─── 300 Mbps ─┼──▶  A E T H E R  ──▶  ~420 Mbps
 Hotspot    ───  40 Mbps ─┘
```

No special router. No configuration rituals. Plug in a second adapter and watch the throughput graph climb.

## ✨ Features

| | Feature | What it does |
|---|---|---|
| 🔗 | **Multi-Adapter Bonding** | Detects every active network interface and pools their bandwidth into one unified connection. |
| 🧵 | **Parallel Downloads** | Files split into segments with up to 16 concurrent connections per file, spread across bonded adapters. |
| ⚖️ | **Smart Load Balancing** | Segments are assigned by live speed and latency, and re-balanced automatically as conditions change. |
| 🗂️ | **Queue Management** | Priority levels, drag-to-reorder, per-download bandwidth limits, and batch handling. |
| ⏸️ | **Pause & Resume** | Stop anything without losing progress. Resume survives network changes and system restarts. |
| 🌐 | **Browser Integration** | One-click capture from Chrome, Firefox, and Edge with automatic link detection and smart filtering. |
| 📊 | **Live Throughput Stats** | Real-time speed and per-download statistics, always visible. |
| 🔔 | **System Tray** | Quiet background operation with full control one click away. |

## 📥 Installation

1. Download the latest installer from the [**Releases page**](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager/releases/latest).
2. Run it and follow the setup.
3. Launch Aether and add your first download.
4. Connect a second adapter (Ethernet + Wi-Fi, hotspot, anything) — bonding engages automatically.

<details>
<summary>🖥️ <strong>Minimum system requirements</strong></summary>

| Component | Requirement |
|---|---|
| OS | Windows 10 64-bit (1809+) or Windows 11 |
| Processor | 1 GHz dual-core or faster |
| Memory | 4 GB RAM |
| Storage | 100 MB for the app, plus free space for downloads |
| Network | One active adapter; two or more for bonding |
| Display | 1280×720 |

</details>

## 🧭 How it works

1. **Detect** — Aether enumerates every active network adapter on launch and on change.
2. **Split** — Each download is divided into segments sized for parallel transport.
3. **Assign** — The scheduler scores adapters by live speed and latency and routes segments accordingly.
4. **Recover** — Progress is persisted continuously, so pauses, drops, and reboots never cost you bytes.

## 📸 Screenshots

<div align="center">

![Aether main interface](https://nothingjustacode.github.io/images/screenshots/aether/aether-1.png)

*Active downloads with bonded adapters and live throughput.*

</div>

## 🗒️ Changelog

<details>
<summary><strong>v1.0.0</strong> — 2026-11-28 · Initial release</summary>

- Multi-adapter bonding engine
- Parallel download segments (up to 16)
- Queue management with drag ordering
- System tray integration
- Basic browser link capture
- Pause and resume support
- Live throughput statistics

</details>

Full history on the [Releases page](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager/releases).

## ❓ FAQ

<details>
<summary><strong>Do I need a special router or ISP support?</strong></summary>

No. Bonding happens on your machine, per download segment. Any combination of ordinary adapters works.
</details>

<details>
<summary><strong>Does Aether modify or re-encode my files?</strong></summary>

Never. It moves bytes exactly as the server sends them, as fast as your networks allow.
</details>

<details>
<summary><strong>Which browsers are supported?</strong></summary>

Chrome, Firefox, and Edge, with automatic link detection and smart filtering.
</details>

<details>
<summary><strong>Is it free?</strong></summary>

Yes. Free to download and use.
</details>

## 🔗 Links

[📦 Releases](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager/releases) · [📚 Documentation](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager/wiki) · [🐛 Report a bug](https://github.com/Nothing-Just-a-Code/Aether-Download-Manager/issues)

<div align="center">

---

**Nothing Just A Code**

If Aether saves you time, leave a ⭐ — it helps more than you think.

</div>
