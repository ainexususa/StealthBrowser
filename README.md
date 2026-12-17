# StealthBrowser v2.2.0-beta.1

A free, offline-first, RAM-only desktop privacy browser for **Windows** and **Linux**, built by **AI Nexus USA**. Everything runs locally with no accounts, no cloud sync, no telemetry, and no background update requests.

## Downloads (v2.2.0-beta.1)

| Platform | Package | Download | SHA-256 |
| :--- | :--- | :--- | :--- |
| **Windows x64** | NSIS Installer (90 MB, bundled Tor) | [StealthBrowser Setup 2.2.0-beta.1.exe](https://github.com/ainexususa/StealthBrowser/releases/download/v2.2.0-beta.1/StealthBrowser.Setup.2.2.0-beta.1.exe) | `ab51d0fd7859bf159e69222edac9d4dee43cb9e327578b45101483b57b173ca6` |
| **Windows x64** | Portable (90 MB, bundled Tor) | [StealthBrowser 2.2.0-beta.1.exe](https://github.com/ainexususa/StealthBrowser/releases/download/v2.2.0-beta.1/StealthBrowser.2.2.0-beta.1.exe) | `cf24ed560de5fade7bf469376edff0f452fea98ece01d67bc312874996b264ea` |
| **Linux x64** | AppImage (116 MB) | [StealthBrowser-2.2.0-beta.1.AppImage](https://github.com/ainexususa/StealthBrowser/releases/download/v2.2.0-beta.1/StealthBrowser-2.2.0-beta.1.AppImage) | `780c4e0dea65af9cc494e6ec6025d45b7308d9d16d7924ce9fb29dd2d1dcaf61` |
| **All** | Checksum file | [SHA256SUMS.txt](https://github.com/ainexususa/StealthBrowser/releases/download/v2.2.0-beta.1/SHA256SUMS.txt) | Verify locally |

All releases are published on the [GitHub Releases page](https://github.com/ainexususa/StealthBrowser/releases/tag/v2.2.0-beta.1).

## Privacy Presets (`Low` / `Medium` / `High`)

| Preset | What Changes | Best For |
| :--- | :--- | :--- |
| **Low** | Ad/Tracker Shield & WebRTC leak guard ON; Stealth spoofing & Box Mode OFF | Banking, video streaming, and strict login sites |
| **Medium** *(Default)* | Stealth anti-fingerprinting, Box Mode letterboxing & Shield ON; WebGL allowed | Daily private browsing |
| **High** | Full anti-fingerprinting, Box Mode, Shield & Lockdown mode (disables WebGL, WebAssembly & 3rd-party JS) | Maximum anonymity & high-risk browsing |

Hover over **Burn** (`Ctrl+Shift+X`) or any button in the toolbar to view a plain-English explanation in the live toolbar status strip.

## Key Features

- **Bundled Tor & `.onion` Routing:** Windows packages include Tor 16.0.4 (`tor.exe`, `geoip`, `geoip6`) on `127.0.0.1:9050` with `ControlPort 9051` for 1-click **Rotate IP** circuit switching. On Linux, StealthBrowser connects directly to your local `tor` daemon (`sudo apt install tor`).
- **Isolated Container Tabs (`+🔒`):** Separate cookies, proxy IP, and hardware fingerprint per tab.
- **Authenticated Proxy Rotation:** Supports HTTP/SOCKS5 pools (`http://user:pass@ip:port`, `socks5://ip:port`).
- **Anti-Fingerprinting Suite:** Randomizes Canvas, AudioContext, WebGL GPU, CPU/RAM, and Timezone values, strips WebRTC local IP leaks, and applies Tor-style viewport letterboxing.
- **Offline Ad, Tracker & Phishing Shield:** Runs locally without external filter fetches and strips tracking parameters (`utm_*`, `fbclid`, `gclid`).
- **OPSEC Toolkit:** Automatic EXIF/GPS metadata scrubbing on uploads, virtual camera photo/video streaming, PIN/Duress encrypted local vault, and instant Panic Wipe (`Ctrl+Shift+X`).

## Installation & Checksum Verification

### Windows (10 / 11)
1. Download the Installer or Portable `.exe` above.
2. Verify its SHA-256 hash in PowerShell:
   ```powershell
   Get-FileHash ".\StealthBrowser Setup 2.2.0-beta.1.exe" -Algorithm SHA256
   ```
3. Run the file. Because the release is unsigned, Windows Defender SmartScreen may show a warning — click **More info -> Run anyway** after verifying the hash.

### Linux (Ubuntu / Debian / Arch / Fedora)
1. Download `StealthBrowser-2.2.0-beta.1.AppImage` and `SHA256SUMS.txt` into the same folder.
2. Verify and launch:
   ```bash
   sha256sum -c SHA256SUMS.txt
   chmod +x StealthBrowser-2.2.0-beta.1.AppImage
   ./StealthBrowser-2.2.0-beta.1.AppImage
   ```
   *(If your distro requires disabling Chromium's user-namespace sandbox, append `--no-sandbox`.)*
3. For 1-click Tor and **Rotate IP** on Ubuntu/Debian:
   ```bash
   sudo apt install -y tor
   ```
   Enable `ControlPort 9051` and `CookieAuthentication 0` in `/etc/tor/torrc` and restart `tor` to activate circuit rotation.

## Optional Privacy Partners

StealthBrowser stays free without ads, tracking, or paywalls. If you ever choose to subscribe to dedicated paid privacy services, using the links below (also built offline into the Start Page) helps support development:

- **Webshare Proxies:** [webshare.io](https://www.webshare.io/?referral_code=7qbd8nptkkty)
- **NordVPN:** [nordvpn.com](https://go.nordvpn.net/aff_c?offer_id=15&aff_id=163577&url_id=902)
- **NordPass:** [nordpass.com](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163577&url_id=9356)
- **Proton Mail:** [proton.me/mail](https://proton.me/mail)

*Built with care by AI Nexus USA.*
