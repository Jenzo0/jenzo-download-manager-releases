<p align="center">
  <img src="media/jdm-icon.png" alt="Jenzo Download Manager app icon" width="128">
</p>

<h1 align="center">Jenzo Download Manager (JDM &amp; JTM)</h1>

<p align="center">
  <strong>Fast, lightweight download manager for Windows, macOS and Linux</strong><br>
  Multi-connection download acceleration · BitTorrent · Video &amp; audio · AI models
</p>

<p align="center">
  <a href="https://github.com/Jenzo0/jenzo-download-manager-releases/releases/latest"><strong>Download the latest version</strong></a> ·
  <a href="#features">Features</a> ·
  <a href="#speed-and-resource-usage">Performance</a> ·
  <a href="#interface-gallery">Screenshots</a> ·
  <a href="https://github.com/Jenzo0/jenzo-download-manager-releases/issues">Support</a>
</p>

**Jenzo Download Manager (JDM)** is a free desktop download accelerator and download manager built with Rust and Tauri. It combines a high-throughput HTTP/HTTPS download engine, a dedicated BitTorrent workspace (**Jenzo Torrent Manager — JTM**), browser download capture, video and audio tools, and a Hugging Face AI model downloader in one desktop app. It is designed for people looking for a modern alternative to Internet Download Manager (IDM), standalone torrent clients and command-line download utilities — without ads or a required account for ordinary file downloads.

<!-- jdm-release:start -->
## Download v1.1.3

[Windows x64 installer](https://github.com/Jenzo0/jenzo-download-manager-releases/releases/download/v1.1.3/Jenzo.Download.Manager_1.1.3_x64-setup.exe) · [All platforms and browser extensions](https://github.com/Jenzo0/jenzo-download-manager-releases/releases/tag/v1.1.3) · [SHA-256 checksums](https://github.com/Jenzo0/jenzo-download-manager-releases/releases/download/v1.1.3/SHA256SUMS.txt)

If your previous version uses the old update feed, install this version manually once.
<!-- jdm-release:end -->

<p align="center">
  <img src="media/jdm-main-window.png" alt="Jenzo Download Manager desktop interface with download queue, live speed graph and parallel download connections" width="960">
</p>

*Interface preview from the project documentation with illustrative download data; displayed speeds are examples, not benchmark results. The released interface may differ slightly.*

## Why choose Jenzo Download Manager?

- **Make better use of your connection.** Up to 32 parallel connections on compatible servers, adaptive segment scheduling and automatic retries keep the engine working even when individual connections slow down.
- **Resume instead of restarting.** Recover interrupted transfers from saved checkpoints when the server and file support resuming.
- **One app, two workspaces.** Switch between direct HTTP downloads and BitTorrent/magnet downloads without installing a separate torrent manager.
- **Built to be lightweight.** A native Rust engine and the operating system's WebView instead of a bundled Chromium runtime; the v1.1.3 Windows Setup is approximately **13.4 MiB**.
- **Get more than files.** Video/audio quality selection, archive inspection, AI model downloads, scheduling and media conversion are integrated into the desktop workflow.
- **Privacy-first by design.** No ads, analytics, telemetry or automatic crash-report uploads. Download history and settings stay local; online features use the network when needed.

## Features

| Capability | What you can do |
| --- | --- |
| **Download accelerator** | Split compatible downloads across up to 32 connections, adapt segment workloads and write directly to the final file. |
| **Pause, resume and recovery** | Preserve progress, retry transient failures, limit transfer speed and verify file integrity. |
| **BitTorrent client (JTM)** | Open torrent files or magnet links, select individual files, view peer/trackers, use DHT/PEX and configure upload/seeding limits. |
| **Browser integration** | Capture compatible downloads through Chromium and Firefox extensions, including Chrome, Edge and Brave; sites that require browser-only transfers can fall back to the browser. |
| **Video and audio downloader** | Select supported video resolutions (up to 8K when available), codecs and audio formats; use media tools for authorized content. |
| **AI model downloader** | Browse Hugging Face and download GGUF, Safetensors and model shards for local AI workflows. |
| **Remote ZIP inspector** | Preview and retrieve selected archive files when the remote server supports HTTP byte ranges. |
| **Queues and scheduler** | Organize downloads by category, schedule transfers, manage concurrency and speed caps, and choose completion actions. |
| **Live transfer insights** | Monitor individual connections, download speed, progress and bandwidth statistics. |
| **Customizable interface** | Light, Dark and Liquid Glass themes, system matching, 11 accent palettes and independent torrent accents. |

## Speed and resource usage

JDM's download engine uses asynchronous Rust I/O, adaptive work-stealing between connections and positioned writes directly into the destination file. This reduces redundant assembly of downloaded parts and makes efficient use of disk and network bandwidth. On compatible servers, connections can share unfinished work; when a server caps parallel connections, the engine adjusts instead of assuming every connection will succeed.

### Recorded performance benchmarks

Historical project engine benchmarks (Windows 11, 16 logical CPUs, 61 GB RAM, NVMe SSD, October 2026). All completed files in the comparison were SHA-256 verified. MiB/s is mebibytes per second.

| Test scenario | JDM | aria2c | curl |
| --- | ---: | ---: | ---: |
| 1 GiB local server, 4 MiB/s limit per connection | **60.9 MiB/s (16.82 s)** | 61.0 MiB/s | 4.0 MiB/s |
| 2 GiB local server, no network throttling | **1,029.1 MiB/s (1.99 s)** | 323.5 MiB/s | 671.5 MiB/s |
| 756 MiB Debian ISO over a real ~200 Mbit/s connection | 25.1 MiB/s | 25.2 MiB/s | 25.9 MiB/s |

The first controlled test delivered approximately **15.2× the throughput of a single curl connection**, with performance close to aria2c. The unthrottled localhost test measures engine and storage throughput, not internet line speed. On the real connection, all three tools were close to the network's capacity. Actual results depend on the server, bandwidth, disk and hardware; acceleration beyond your internet connection is not possible. This is not a measured comparison with IDM.

### Lightweight download engine

| Recorded metric | Result |
| --- | --- |
| Windows Setup size (v1.1.3) | **13.4 MiB** (14.1 MB) |
| Native engine p95 peak RAM, throttled/capped/unstable local tests | **14.9–29.5 MiB** |
| Native engine p95 peak RAM, unthrottled 512 MiB local test | **102.1 MiB** |
| Browser click to capture dialog (earlier Windows UI test) | 257 ms |
| Multi-trial engine verification | 45/45 completed lab trials matched the expected SHA-256 |

The RAM figures are from an earlier five-trial-per-configuration laboratory test on Windows 11, Intel Core i5-3470 and 14.5 GiB RAM. They measure only the native engine process, **not the full desktop application**, its system WebView or optional media tools. Installer size is not installed disk size. Current desktop idle RAM and CPU usage have not been independently measured for v1.1.3.

## Interface gallery

These project-supplied interface previews use example data and illustrate the workflow, rather than claiming live performance or an exact version-specific screen capture.

### BitTorrent and magnet downloads with JTM

<p align="center">
  <img src="media/jtm-torrent-engine.png" alt="Jenzo Torrent Manager BitTorrent workspace showing torrent downloads and per-file progress" width="960">
</p>

### Live connections, resume and speed control

<p align="center">
  <img src="media/download-details.png" alt="JDM download details window with sixteen parallel segment progress bars and live speed chart" width="760">
</p>

### Video, audio and AI model downloads

<table>
  <tr>
    <td width="50%" align="center"><img src="media/video-downloader.png" alt="JDM video and audio downloader quality and format picker" width="480"><br><strong>Video and audio quality picker</strong></td>
    <td width="50%" align="center"><img src="media/ai-models.png" alt="JDM Hugging Face AI model downloader for GGUF and Safetensors" width="480"><br><strong>AI model discovery and downloads</strong></td>
  </tr>
</table>

### Browser download capture

<p align="center">
  <img src="media/browser-integration.png" alt="Jenzo Download Manager browser integration settings for Chromium and Firefox browsers" width="960">
</p>

## Download and installation

Get the compiled application directly from the [official latest release](https://github.com/Jenzo0/jenzo-download-manager-releases/releases/latest).

| System | Recommended package | Other options |
| --- | --- | --- |
| Windows 10 or 11, x64 | Setup EXE | MSI or Portable ZIP |
| macOS, Apple Silicon | aarch64 DMG | |
| macOS, Intel | x64 DMG | |
| Linux, x86-64 | AppImage | DEB or RPM |

1. Download the recommended installer from the release assets, not GitHub's automatically generated repository ZIP or TAR.GZ.
2. Install the application and launch JDM.
3. For browser capture, download the separate Chromium or Firefox extension ZIP and use **Settings → Browser integration** to configure your browser.
4. Add a URL, start a download or switch to JTM for a torrent or magnet link.

## Frequently asked questions

**Is JDM free?** Yes. Ordinary file downloads do not require a subscription or account. Some third-party sources and gated AI models may require their own authorization.

**Is JDM an IDM alternative?** It is a cross-platform alternative for multi-connection downloads, resume, browser integration and scheduling, with additional BitTorrent and model-download workflows. It is not affiliated with IDM.

**Can JDM make my internet faster?** No app can exceed your actual network capacity. JDM uses available bandwidth efficiently, especially when servers support multiple range requests.

**Can I resume broken downloads?** Yes, for compatible servers and unchanged files. The engine tracks completed ranges and validates resume information.

**Does JDM collect my data?** The application is local-first. It does not include advertising or product telemetry. Downloads, update checks, trackers and optional online tools contact their relevant services.

**Can I download videos or torrents?** JDM supports compatible video/audio sources and BitTorrent. Only download material you are authorized to access.

## Updates and download integrity

Moving from v1.1.0 or another build that uses the old update feed? Download the first published installer from this channel, keep the same installation type and use your existing data directory.

Windows Setup, macOS and Linux AppImage installations check for updates automatically when enabled. The app verifies its update signature before installation. Portable, MSI, DEB and RPM installations use the release page or their package manager. Update signatures are distinct from operating-system installer signing or notarization.

Compare the file digest with the entry in `SHA256SUMS.txt` for the same version. Replace the filename with the file you downloaded.

```powershell
Get-FileHash .\installer.exe -Algorithm SHA256
```

```sh
shasum -a 256 package.dmg
```

## Support and feedback

[Open an issue](https://github.com/Jenzo0/jenzo-download-manager-releases/issues) with your version, operating system, installation type and reproduction steps. Remove private links, cookies, tokens and personal paths from logs and screenshots.

Developed by **Jenzo**. This is the official public distribution repository for JDM and JTM. Application source code is not published here; GitHub's generated repository archives contain documentation and images, not the compiled application. See license and third-party notices included with each official release.

<p align="center">
  <a href="https://github.com/Jenzo0/jenzo-download-manager-releases/releases/latest"><strong>Get Jenzo Download Manager</strong></a> ·
  <a href="https://github.com/Jenzo0/jenzo-download-manager-releases/releases">Release history</a> ·
  <a href="https://github.com/Jenzo0/jenzo-download-manager-releases/issues">Report a problem</a>
</p>
