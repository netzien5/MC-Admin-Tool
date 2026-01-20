# MC Admin Tool 🚀

![Python](https://img.shields.io/badge/Python-3.14-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Windows-win)
![License](https://img.shields.io/badge/License-MIT-green)

**Developed by:**
- **Github**: [netzien5](https://github.com/netzien5)
- **Discord**: nedeninisorma_

A high-performance **Windows-exclusive (.exe)** CLI application for Minecraft Server Administration and Network Diagnostics.

> **Note**: This tool provides advanced network diagnostics and intelligence gathering. Use responsibly.

---

## 📥 Download
Go to the **[Releases](../../releases)** page to download the latest `MCAdminTool.exe`.
*No installation or Python required.*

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
  - **Multi-language Support** (EN, ES, FR, TR, DE, etc.).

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
