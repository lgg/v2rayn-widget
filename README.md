<div align="center">

<img src="docs/branding/vpn-widget-logo.webp" width="88" height="88" alt="VPN Client Widget icon">

<h1>VPN Client Widget</h1>

**Your connection, at a glance.**

A compact desktop companion for your VPN and proxy clients on Windows.<br>
Check your connection, monitor your network and manage supported clients without opening their full windows.

[![Download portable v1.0.0](https://img.shields.io/badge/DOWNLOAD%20PORTABLE-v1.0.0-7925D8?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/lgg/v2rayn-widget/releases/download/v1.0.0/v2rayn-widget.exe)

![Windows](https://img.shields.io/badge/platform-Windows-555555)
![Clients](https://img.shields.io/badge/source-v2rayN%20%2B%20Happ-7925D8)
![Languages](https://img.shields.io/badge/languages-EN%20%2F%20RU-555555)

[Features](#features) · [Get started](#get-started) · [Supported clients](#supported-clients) · [Build from source](#build-from-source)

</div>

## A small window for your connection

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/screenshots/widget-full.png" width="260" alt="Full widget with connection status, profile, external IP and latency"></td>
<td align="center"><img src="docs/screenshots/widget-compact.png" width="260" alt="Compact widget with connection status and toggle"></td>
</tr>
<tr>
<td align="center"><b>Full dashboard</b></td>
<td align="center"><b>Compact view</b></td>
</tr>
</table>
<sub>v1.0.0 interface previews with demonstration data. The current source adds a client selector and Happ setup.</sub>
</div>

## Features

- **Connection at a glance** — live status, external IP, latency and optional clock.
- **Quick controls** — toggle v2rayN TUN, refresh status, open the client and copy your IP.
- **Your workspace, your way** — compact or expanded layout, light and dark themes, adjustable transparency and always-on-top mode.
- **Desktop integration** — system tray, optional Windows autostart and automatic status refresh.
- **Flexible diagnostics** — configurable network checks, optional diagnostics page in the current source, and client-specific troubleshooting.
- **English and Russian** — switch languages in Settings; use mockup mode to hide real connection details in screenshots.

## Get started

1. Install or open [v2rayN](https://github.com/2dust/v2rayN).
2. Download `v2rayn-widget.exe` from [Releases](https://github.com/lgg/v2rayn-widget/releases/latest).
3. Launch the portable widget — no widget installer is required.
4. If automatic detection fails, open Settings and select the v2rayN folder containing `v2rayN.exe`, `guiConfigs/` and `guiLogs/`.

Run the widget under the same Windows account and privilege level as your VPN client. Microsoft Edge WebView2 Runtime is required.

> **Release vs. source:** The published v1.0.0 executable is the original v2rayN widget. The current `main` branch adds Happ support and further improvements; build it from source to try those features. A newer binary has not yet been published.

## Supported clients

Capabilities of the **current source**:

| Feature | v2rayN | Happ |
| --- | --- | --- |
| Detection, status and diagnostics | Supported | Baseline supported; UI status experimental |
| Open client | Supported | Supported |
| Connection control | TUN toggle | Experimental, opt-in |
| Profile list / switching | List supported; switching experimental | Not available |
| Subscription management | Not available | Not available |

The widget is a companion to your existing client, not a standalone VPN service. It does not provide VPN servers or subscriptions.

<details>
<summary><b>Set up Happ (current source)</b></summary>

1. Select **Happ** in the client selector and open its setup using the adjacent sliders button.
2. Detect the executable automatically or specify the path to `Happ.exe`.
3. Open Happ and run the setup probe; review the detected window and connection action.
4. Enable experimental Windows UI Automation only after a successful probe.

Connection control is disabled by default and may stop working if Happ changes its interface. The integration does not edit Happ configuration, databases or subscriptions.

</details>

## Build from source

**Requirements:** Windows, Node.js 24+, stable Rust with the x64 MSVC target, Visual Studio C++ Build Tools, and WebView2 Runtime.

Clone the repository and run the portable build from its root in PowerShell:

```powershell
git clone https://github.com/lgg/v2rayn-widget.git
cd v2rayn-widget
./scripts/rust-env.ps1 -Bootstrap
./scripts/build-portable.ps1
```

The executable is written to `dist/portable/v2rayn-widget.exe` (or a timestamped filename if it is in use).

For installer packaging, prerequisites and release details, see the [release guide](docs/release-process.md).

## Development

Built with **Tauri 2 · Rust · React · TypeScript · Vite · Tailwind CSS**.

```powershell
cd src/frontend
npm ci
npm run dev
```

For native development, with the Tauri CLI available, open a terminal in `src/tauri` and run `cargo tauri dev`.

Read [AGENTS.md](AGENTS.md) before contributing. Bug reports and pull requests are welcome; please remove private client configurations, subscription URLs, IP addresses and logs from reports.

[Architecture](docs/architecture.md) · [UI reference](docs/ui-reference.md) · [Roadmap](project-tracking/roadmap/0000-roadmap.md) · [Project tracking](project-tracking/README.md) · [Issues](https://github.com/lgg/v2rayn-widget/issues)

---

<div align="center">
<sub>Less window. More visibility.</sub>
</div>
