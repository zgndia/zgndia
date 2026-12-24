<h1 align="center">zgndia</h1>

<p align="center">
  <strong>Windows desktop tooling, systems work, and UI experiments.</strong><br>
  Rust · TypeScript · Python · Win32 / Direct2D / Tauri
</p>

<p align="center">
  <a href="https://github.com/zgndia/glazewm/releases/latest">
    <img src="https://img.shields.io/github/v/release/zgndia/glazewm?label=zgndia%2FGlazeWM&amp;style=flat&amp;color=5c8dff" alt="zgndia/GlazeWM latest release">
  </a>
  <a href="https://github.com/zgndia/zebar/releases/latest">
    <img src="https://img.shields.io/github/v/release/zgndia/zebar?label=zgndia%2FZebar&amp;style=flat&amp;color=5c8dff" alt="zgndia/Zebar latest release">
  </a>
  <a href="https://github.com/zgndia/scoop-glzr">
    <img src="https://img.shields.io/badge/Scoop-glzr-2b3446?style=flat" alt="Scoop bucket glzr">
  </a>
  <a href="https://github.com/zgndia?tab=followers">
    <img src="https://img.shields.io/github/followers/zgndia?label=Followers&amp;style=flat&amp;color=2b3446" alt="GitHub followers">
  </a>
</p>

I build Windows desktop utilities, CLI tools, and cross-platform input libraries in Rust, TypeScript, and Python. Most of my current work goes into unofficial Windows-first forks of [GlazeWM](https://github.com/zgndia/glazewm) and [Zebar](https://github.com/zgndia/zebar) with prebuilt installers and a Scoop bucket.

## Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [zgndia/glazewm](https://github.com/zgndia/glazewm) | Unofficial Windows fork of GlazeWM with vblank `DwmFlush` animations, native Direct2D borders, dwindle/accordion layouts, scratchpad workspaces, and urgency tracking ([`v3.10.2`](https://github.com/zgndia/glazewm/releases/latest)). | Rust |
| [zgndia/zebar](https://github.com/zgndia/zebar) | Unofficial Windows fork of Zebar with native Windows CPU/NVIDIA GPU metrics, a floating island starter bar, and GlazeWM workspace urgency breathing ([`v3.3.2`](https://github.com/zgndia/zebar/releases/latest)). | Rust, TypeScript |
| [zgndia/scoop-glzr](https://github.com/zgndia/scoop-glzr) | Scoop bucket for installing and updating `glzr/glazewm` and `glzr/zebar`. | Scoop |
| [zgndia/native-inputs](https://github.com/zgndia/native-inputs) | Dependency-free Python 3.10+ package (`native-keyboard-inputs`) for injecting native keyboard and mouse events on Windows, Linux, and macOS. | Python, C |
| [zgndia/Study-Tracker](https://github.com/zgndia/Study-Tracker) | Installable terminal study tracker (`stdt`) using configurable daily compound growth and per-user JSON storage. | Python |
| [zgndia/MSC-Helper](https://github.com/zgndia/MSC-Helper) | Windows input automation tool for MapleStory Classic with a Rust settings GUI, live HUD overlay, and optional Tesseract OCR monitoring. | Python, Rust |

## Quick install

Install both Windows forks via Scoop (existing `%USERPROFILE%\.glzr\` configs work as-is):

```powershell
scoop bucket add glzr https://github.com/zgndia/scoop-glzr
scoop install glzr/glazewm glzr/zebar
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
