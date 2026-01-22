# MC Admin Tool 🚀

![Python](https://img.shields.io/badge/Python-3.14-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Windows-win)
![License](https://img.shields.io/badge/License-MIT-green)

---
**Developed by:**
- **Github**: [netzien5](https://github.com/netzien5)
- **Discord**: [bold]nedeninisorma_[/bold] (İletişim & Destek)
---

A high-performance **Windows-exclusive (.exe)** CLI application for Minecraft Server Administration and Network Diagnostics.

> **Note**: This tool provides advanced network diagnostics and intelligence gathering. Use responsibly.

---

## 📥 Download
Go to the **[Releases](../../releases)** page to download the latest `MCAdminTool.exe`.

### Requirements
- **Windows 8/10/11** (64-bit)
- **Node.js** (for Bot features) - [Download here](https://nodejs.org/)
  - *Optional: Only needed if you want to use the Advanced Bot Connectivity Test feature*

## ✨ Features
- **🌍 Server Intelligence**: Real-time MOTD, Player Counts, Version detection (Ping/Query).
- **📡 Advanced Networking**:
  - IP & DNS Lookup (A, SRV, MX, TXT).
  - Geo-Location Data.
  - Reverse DNS.
- **🔍 Discovery & Auditing**:
  - **Shodan Integration** for finding servers.
  - **Port Scanner** (25565, 80, 443, etc.).
- **🛡️ Secure Admin Console**:
  - **RCON Client**: Remote console access.
  - **Bot Connectivity Test**: Verify server reachability with a probe bot.
- **⚙️ Automation**:
  - Auto-generate `velocity.toml` & `waterfall.yml`.
  - Parse logs for UUID extraction.
- **🎨 UI/UX**:
  - Beautiful ASCII Art Interface.
  - **Multi-page Menu System** for easy navigation.
  - **Multi-language Support** (EN, ES, FR, TR, DE, etc.).
- **🛠️ Advanced Tools (Page 2)**:
  - **Subdomain Scanner**: Find hidden play, mc, dev nodes.
  - **BungeeCord Hunter**: Automated port scanning for backend servers.
  - **RCON Bruteforce**: Password list testing.
  - **Protocol Analyzer**: SRV record and handshake fingerprinting.
  - **Server Icon Downloader**: Saves favicon automatically.
  - **UUID Spoofer**: Get online/offline UUIDs instantly.
  - **SRV Record Bruteforcer**: Discover hidden nodes via common DNS prefixes.
  - **Exploit Intelligence**: Lookup vulnerabilities for specific MC versions.
  - **Subnet IP Scanner**: Discover other servers in the same hosting range.

## 🚀 How to Use
1. Download `MCAdminTool.exe`.
2. Double-click to run.
3. Select your language on the first launch.
4. (Optional) Add your Shodan API Key in the generated `config.json`.

## 🛠️ Build from Source
If you prefer to run from source or build it yourself:

```bash
git clone https://github.com/netzien5/MCAdminTool.git
cd MCAdminTool
pip install -r requirements.txt
python main.py
```
