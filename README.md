<div align="center">

# Lingula

**Zero-dependency, offline-first, verifiable software — built to outlast its stack.**  
*Named after a ~450-million-year-old living fossil: small shell, minimal moving parts, still running.*

[![Live: NewsMatrix](https://img.shields.io/badge/Live-NewsMatrix.news-0ea5e9?style=for-the-badge)](https://newsmatrix.news)
[![Sandbox: TEPEGÖZ KYC/AML](https://img.shields.io/badge/Sandbox-TEPEG%C3%96Z%20KYC%2FAML-f59e0b?style=for-the-badge)](https://deswear.github.io/tepegoz-workbench/?lang=en)
[![Play: Life Marathon 2D](https://img.shields.io/badge/Play-Life%20Marathon%202D-22c55e?style=for-the-badge)](https://deswear.github.io/yasam-maratonu-2d/)
[![Zero Dependencies](https://img.shields.io/badge/Architecture-Zero--Dependency-10b981?style=for-the-badge)](#engineering-standards)
[![Strict SHA-256 CSP](https://img.shields.io/badge/Hardening-Strict%20SHA--256%20CSP-ef4444?style=for-the-badge)](#engineering-standards)

</div>

---

## Verification & Grounded AI

| Project | What It Does | Link |
|---|---|---|
| **[agent-pr-gate](https://github.com/deswear/agent-pr-gate)** | Deterministic, zero-dependency verification gates for AI-authored pull requests. | Source |
| **[EvidenceRAG](https://github.com/deswear/EvidenceRAG)** | Evidence-grounded LLM research assistant with hybrid retrieval, strict citations, claim verification, and runtime diagnostics. | Python / RAG |
| **[NewsMatrix](https://newsmatrix.news)** | Multilingual AI news analysis platform comparing how press across countries frame the same story — extracting shared facts and contradictions. | **[Live App](https://newsmatrix.news)** |

---

## Security & Compliance

| Project | What It Does | Live / Demo |
|---|---|---|
| **[TEPEGÖZ Workbench v7](https://github.com/deswear/tepegoz-workbench)** | Local-first, zero-dependency corporate KYC / AIDD / ESR (Law 5549 / MASAK / FATF) & OSINT compliance workbench with an offline, zero-egress UBO graph, Cyrillic homoglyph sanctions screening, Wolfsberg NNS, and FATCA/CRS sandbox *(EN/TR)*. | **[Live Sandbox](https://deswear.github.io/tepegoz-workbench/?lang=en)** |
| **[FATCA / CRS Pre-Check v2](https://github.com/deswear/fatca-crs-kontrol)** | Single-file offline HTML pre-check tool for FATCA and OECD CRS self-certifications (142-country TIN rules, R10, EIN, bulk CSV) hardened with SHA-256 CSP. | **[Open Tool](https://deswear.github.io/fatca-crs-kontrol/FATCA-CRS-Kontrol.html?lang=en)** |
| **[Threat Hunter](https://github.com/deswear/threat-hunter)** | PowerShell threat-hunting and persistence scanner suite for Windows PCs (Autoruns, WMI, ScriptHunt, Sigma/YARA, EventHunt, local attack-surface audit) and Android via ADB. | PowerShell / DFIR |
| **Citadel Core** *(Private Source)* | Hardened zero-dependency Node.js personal assistant core with encrypted secrets, prompt-injection taint tracking, and hash-chained audit logs. See **[TEPEGÖZ Workbench](https://github.com/deswear/tepegoz-workbench)** for public code. | **[Live Demo](https://tepegoz-demo.onrender.com)** *(may cold-start)* |

- **Security Patch:** **[trafficmonitor-pawnio-fix](https://github.com/deswear/trafficmonitor-pawnio-fix)** — Replaces the vulnerable `WinRing0` kernel driver (`CVE-2020-14979`) in TrafficMonitor with `PawnIO` via `LibreHardwareMonitorLib 0.9.6`.

---

## Playable Browser Games & 3D Simulations

| Project | Highlights | Play |
|---|---|---|
| **[Life Marathon 2D v14](https://github.com/deswear/yasam-maratonu-2d)** | Zero-dependency 60 FPS HTML5 Canvas open-world life RPG: Hardcore Marathon mode, Mastery reflex bar, live market, rush courier, and moral crossroads *(EN/TR, desktop + mobile)*. | **[Play](https://deswear.github.io/yasam-maratonu-2d/)** |
| **[Street Grudge v3.3](https://github.com/deswear/street-grudge)** | Split-screen open-world brawler + 2D fighting arena: 6-stage arcade ladder, 5 fighters, hydrant air-juggle geysers, boss fight, parry & super system *(EN/TR)*. | **[Play](https://deswear.github.io/street-grudge/)** |
| **[Magic Machine](https://github.com/deswear/sihirli-makine)** | Bilingual *(EN/TR)* reverse-engineering and number-pattern puzzle game: 20 levels, Daily Machine, custom rule builder, offline PWA & strict SHA-256 CSP. | **[Play](https://deswear.github.io/sihirli-makine/)** |
| **[Life Marathon 4D](https://github.com/deswear/yasam-maratonu-4d)** | Godot 4.3 3D isometric life & time RPG exported to WebAssembly/WebGL2 for instant browser play *(EN/TR)*. | **[Play](https://deswear.github.io/yasam-maratonu-4d/oyna.html)** |
| **[GOLIATH v4.1](https://github.com/deswear/goliath-v4)** | Multi-agent Standard Model particle chaos lab, 13.6 TeV antimatter singularity collider, and 3D Einstein-Rosen wormhole simulation. | **[2D Lab](https://deswear.github.io/goliath-v4/)** · **[3D Wormhole](https://deswear.github.io/goliath-v4/goliath-wormhole-3d.html)** |
| **[3D Orbital Governance Map](https://github.com/deswear/orbital-governance-3d)** | Three.js interactive orbital governance & org-chart visualizer with live search (`/`), ring filters, fly-to camera, and What-If seat simulator *(EN/TR, strict CSP & SRI)*. | **[Open 3D Map](https://deswear.github.io/orbital-governance-3d/)** |

### Mobile Arcade Games (Android Closed Testing)

- **QUADCOPTER 3D: Neon Tunnel** — 1.6 MB zero-dependency offline neon tunnel arcade (Capacitor 6 + HTML5 Canvas) → **[Join Google Group](https://groups.google.com/g/voltcut-test)** · **[Closed Testing (Play)](https://play.google.com/apps/testing/com.berkehan.quadtunnel3d)**
- **VOLT-CUT: Neon Area Slicer** — Offline neon territory-slicing arcade → **[Closed Testing (Play)](https://play.google.com/apps/testing/com.berkehan.voltcut)**

---

## Archival Research & Field Tools

- **[Ottoman & Turkish State Archives Atelier v2](https://github.com/deswear/devlet-arsivleri-soykutugu)** — 1:1 primary-source genealogy methodology (1500–1928), Python CLI, and offline strict-CSP browser atelier featuring a `<canvas>` paleography/watermark magnifier, Hijri/Rumi calendar converter, live SVG family tree, and printable booklet → **[Open Atelier](https://deswear.github.io/devlet-arsivleri-soykutugu/?lang=en)**
- **[Taxi Dispatch & PTT Radio Simulator](https://github.com/deswear/taksi-telsiz)** — Zero-dependency smart taxi dispatch & PTT radio with FIFO stand queue, 10-second auto-handover, Turkish address parser, Silent SOS, and serverless browser simulator *(EN/TR)* → **[Live Simulator](https://deswear.github.io/taksi-telsiz/?lang=en)**

---

## Engineering Standards

- **Zero-Dependency & Offline-First:** Core tools and games run directly in the browser or standard runtime with no rotting dependency trees and zero silent network egress.
- **Hardened by Default:** Strict `SHA-256` Content Security Policy (CSP), Subresource Integrity (SRI), constant-time checks, and local-only data processing for sensitive compliance/archival workflows.
- **Deterministic Verification:** Claims, PRs, compliance rules, and archival lineages are verified against reproducible rules and primary sources.

---

## Tech Stack

<p>
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="HTML5 Canvas" src="https://img.shields.io/badge/HTML5%20Canvas-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="Godot 4.3" src="https://img.shields.io/badge/Godot%204.3-478CBF?style=flat-square&logo=godotengine&logoColor=white">
  <img alt="WebAssembly" src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white">
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white">
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>
