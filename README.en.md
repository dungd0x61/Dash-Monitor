<div align="center">

[🇻🇳 Tiếng Việt](README.md) · **🇬🇧 English**

<img src="docs/logo.png" width="112" alt="DashMonitor">

# DashMonitor

### ⚡ Lightweight · One screen · Everything at a glance

**Monitor temperatures, load, fans and drives on Windows**

[![Version](https://img.shields.io/github/v/release/dunghkjhhlkk1/Dash-Monitor?label=version&color=0d9488)](https://github.com/dunghkjhhlkk1/Dash-Monitor/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/dunghkjhhlkk1/Dash-Monitor/total?label=downloads&color=2dd4bf)](https://github.com/dunghkjhhlkk1/Dash-Monitor/releases)
![Windows](https://img.shields.io/badge/Windows-64--bit-1d4ed8)

<img src="docs/pulse.svg" width="880" alt="">

## [⬇️ Download the latest release](https://github.com/dunghkjhhlkk1/Dash-Monitor/releases/latest)

Unzip and run `DashMonitor.exe`, no installer needed. The app interface is in Vietnamese.

<img src="docs/demo.gif" width="880" alt="DashMonitor">

<sub>Screenshots of 1.3.0 (coming soon) with sample data. The current download is 1.1.1 and looks different.</sub>

</div>

## ⚡ Why DashMonitor?

- 🪶 **Lightweight:** written in Rust, a download of a few MB
- 👀 **One glance:** key readings on a single screen
- 🔔 **Early warning:** alerts for overheating and nearly full RAM or drives

## ✨ Features

| | |
|---|---|
| 🌡️ **Temperatures** | CPU, GPU, motherboard, drives (depends on hardware) |
| 📈 **Charts** | Live CPU, RAM and GPU history |
| 💾 **Drives** | Capacity, read/write speed, SSD health |
| 🌀 **Fans** | Speed control on supported motherboards |
| 📌 **System tray** | Hover the icon for a quick view |
| 🪟 **Windows** | Start with Windows, full screen (F11) |
| 🌗 **Light / dark** | From 1.3.0 |
| 🧰 **Installs missing components** | From 1.3.0 |

## 🌗 Dark and light

Available from 1.3.0 (coming soon).

| Dark | Light |
|:---:|:---:|
| <img src="docs/toi.png" width="430" alt="Dark"> | <img src="docs/sang.png" width="430" alt="Light"> |

## 🚀 Install

1. Quit the old version and unzip into a new folder.
2. Run `DashMonitor.exe` and accept the administrator prompt.
3. If .NET 8 Runtime is missing: 1.1.1 asks before downloading it from Microsoft. From 1.3.0 the app silently installs .NET 8 and the [PawnIO](https://github.com/namazso/PawnIO.Setup) driver (CPU temperature, fans). Internet required.

## ⚠️ Notes

- If Windows shows **"Windows protected your PC"**: click **More info** → **Run anyway** (the app is not code-signed).
- Setting fans too low can overheat the machine; watch temperatures while adjusting.

## 📦 Third-party components

- [LibreHardwareMonitorLib](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0)
- Be Vietnam Pro (SIL OFL 1.1)
- [Lucide](https://lucide.dev) (ISC)
