<h1 align="center">zgndia</h1>

<p align="center">
  <strong>Windows desktop tooling, systems work, and UI experiments.</strong><br>
  Rust · TypeScript · Python · Win32 / Direct2D / Tauri
</p>

<p align="center">
  <a href="https://github.com/zgndia/glazefork/releases/latest"><img src="https://img.shields.io/github/v/release/zgndia/glazefork?label=GlazeFork&amp;style=flat&amp;color=5c8dff" alt="GlazeFork latest release"></a>
  <a href="https://github.com/zgndia/zefork/releases/latest"><img src="https://img.shields.io/github/v/release/zgndia/zefork?label=ZeFork&amp;style=flat&amp;color=245bcf" alt="ZeFork latest release"></a>
  <a href="https://github.com/zgndia/scoop-glazefork"><img src="https://img.shields.io/badge/Scoop-glazefork-0d244f?style=flat" alt="Scoop bucket glazefork"></a>
  <a href="https://github.com/zgndia?tab=followers"><img src="https://img.shields.io/github/followers/zgndia?label=Followers&amp;style=flat&amp;color=2b3446" alt="GitHub followers"></a>
</p>

I build Windows desktop utilities, CLI tools, and cross-platform input libraries in Rust, TypeScript, and Python. Most of my current work goes into [GlazeFork](https://github.com/zgndia/glazefork) and [ZeFork](https://github.com/zgndia/zefork) — Windows-first forks of GlazeWM and Zebar with prebuilt installers, blue branding, and a Scoop bucket.

## Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [zgndia/glazefork](https://github.com/zgndia/glazefork) | Windows-first tiling window manager (fork of GlazeWM) with vblank `DwmFlush` animations, native Direct2D borders, dwindle/accordion layouts, scratchpad workspaces, and urgency tracking ([`v3.11.1`](https://github.com/zgndia/glazefork/releases/latest)). | Rust |
| [zgndia/zefork](https://github.com/zgndia/zefork) | Windows-first desktop taskbar and widget bar (fork of Zebar) with native Windows CPU/NVIDIA GPU metrics, a floating island starter bar, and GlazeFork workspace urgency breathing ([`v3.4.1`](https://github.com/zgndia/zefork/releases/latest)). | Rust, TypeScript |
| [zgndia/scoop-glazefork](https://github.com/zgndia/scoop-glazefork) | Scoop bucket for installing and updating `glazefork/glazefork` and `glazefork/zefork`. | Scoop |
| [zgndia/native-inputs](https://github.com/zgndia/native-inputs) | Dependency-free Python 3.10+ package (`native-keyboard-inputs`) for injecting native keyboard and mouse events on Windows, Linux, and macOS. | Python, C |
| [zgndia/Study-Tracker](https://github.com/zgndia/Study-Tracker) | Installable terminal study tracker (`stdt`) using configurable daily compound growth and per-user JSON storage. | Python |
| [zgndia/MSC-Helper](https://github.com/zgndia/MSC-Helper) | Windows input automation tool for MapleStory Classic with a Rust settings GUI, live HUD overlay, and optional Tesseract OCR monitoring. | Python, Rust |

## Quick install

Install both via Scoop (existing `%USERPROFILE%\.glzr\` configs work as-is as automatic fallbacks):

```powershell
scoop bucket add glazefork https://github.com/zgndia/scoop-glazefork
scoop install glazefork/glazefork glazefork/zefork
```

## Tech stack

<p align="left">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat&amp;logo=rust&amp;logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat&amp;logo=c&amp;logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat&amp;logo=tauri&amp;logoColor=black" alt="Tauri">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&amp;logo=html5&amp;logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-1572B6?style=flat&amp;logo=css&amp;logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat&amp;logo=powershell&amp;logoColor=white" alt="PowerShell">
</p>

<div align="center">
<br>

**zgndia** · *Windows desktop tooling & open-source forks*

</div>
