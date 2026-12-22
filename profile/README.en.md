<div align="center">

<img src="https://raw.githubusercontent.com/RushHush/.github/main/profile/assets/logo.png" width="96" height="96" alt="RushHush Logo" />

# RushHush

**Lightweight, low-latency, self-hosted dual-transport voice chat powered by embedded Pion WebRTC SFU & EasyTier user-space P2P.**

[![Website](https://img.shields.io/badge/Website-rushhush.github.io-4a9fd8?style=flat-square)](https://rushhush.github.io/rushhush-website/)
[![Docs](https://img.shields.io/badge/Docs-SSOT_Specs-22c55e?style=flat-square)](https://github.com/RushHush/rushhush-docs)
[![Go](https://img.shields.io/badge/Server-Go_1.25_%2B_Pion-00ADD8?style=flat-square)](https://github.com/RushHush/rushhush-server)
[![Rust](https://img.shields.io/badge/Desktop-Rust_%2B_iced_0.14-DEA584?style=flat-square)](https://github.com/RushHush/rushhush-desktop)
[![React](https://img.shields.io/badge/Web-React_19_%2B_Vite-61DAFB?style=flat-square)](https://github.com/RushHush/rushhush-web)
[![Flutter](https://img.shields.io/badge/Mobile-Flutter-02569B?style=flat-square)](https://github.com/RushHush/rushhush-mobile)

[简体中文](https://github.com/RushHush) · **English**

</div>

---

## About RushHush

**RushHush** delivers a fully self-hosted voice chat and channel collaboration experience with zero third-party cloud lock-in. Its transport layer combines **server-relayed audio (embedded Pion WebRTC SFU)** and **user-space direct P2P (Opus-over-EasyTier)**, delivering ultra-low-latency peer-to-peer calls while seamlessly handling large rooms, browser clients, challenging NATs, and privacy-preserving relay fallback.

> **Why "RushHush"?** — *Rush for latency, Hush for noise & privacy.*
> - **Rush**: Millisecond-grade low-latency voice communication and gaming sessions powered by EasyTier user-space P2P and on-demand TUN virtual LAN.
> - **Hush**: Zero-cloud self-hosted privacy (`privacyRelayOnly` IP masking and per-room isolation) paired with on-device AI noise suppression (DeepFilterNet3 / RNNoise) that silences background noise for crystal-clear speech.

### Key Capabilities

- **Dual-Transport Engine (`auto` / `server` / `p2p`)**
  - Small native-client rooms automatically establish **Opus-over-EasyTier** user-space P2P connections; when Web clients join, room size exceeds thresholds, or privacy mode is enabled, sessions switch seamlessly to the embedded **Pion WebRTC SFU** via **Make-Before-Break**.
- **Privacy Isolation & Privilege-Free Operation**
  - Supports channel-level transport policies and per-user `privacyRelayOnly` (forces SFU or private relay to hide public IP addresses).
  - In voice mode, EasyTier runs with `--no-tun` and `--private-mode true` by default—no elevated privileges or virtual network adapters required. Desktop and mobile clients also support on-demand Game LAN (TUN) mode.
- **Docker-Free, Extract-and-Run Self-Hosting**
  - `rushhush-server` ships as a single Go process embedding the REST API, WSS signaling, Pion WebRTC audio SFU, SQLite (WAL), `certmagic` automatic HTTPS, multi-backend blob storage (with direct upload presigning), and the Web frontend, supervising only one `easytier-core` child process.
- **Native Audio Pipeline & Multi-Tier AI Noise Suppression**
  - Supports 48 kHz Opus with per-sender bitrate coexistence in the same channel (`low` 32 kbps / `voice` 64 kbps / `high` 96 kbps / `music` 128 kbps).
  - Web client uses WebRTC NS and on-demand RNNoise WASM; Desktop client captures native audio via `cpal` and runs pure-Rust **RNNoise** (`nnnoiseless`) and **DeepFilterNet3** (`deep-filter-rt`), an 80 Hz high-pass filter, and a VAD noise gate.
- **Clear Open-Source License Boundaries**
  - LGPL-3.0 components (`easytier-core` / `libeasytier_ffi`) are isolated as a sidecar process on Server and Desktop and dynamically linked (`.so` / `.framework`) on Mobile, allowing users to swap in compatible builds independently.

---

## Organization Repositories

| Repository | Tech Stack | Role |
| :--- | :--- | :--- |
| [**rushhush-docs**](https://github.com/RushHush/rushhush-docs) | Markdown / OpenAPI 3.1 / YAML | **Single Source of Truth (SSOT)**: architecture, REST / WS / MeshTicket / storage & attachment specs, UI designs (33 artboards), and deployment guides |
| [**rushhush-server**](https://github.com/RushHush/rushhush-server) | Go 1.25 / Pion WebRTC v4 / SQLite / `certmagic` | Self-hosted control plane, audio SFU, MeshTicket issuer, multi-backend blobstore, embedded Web assets, and `easytier-core` supervisor |
| [**rushhush-web**](https://github.com/RushHush/rushhush-web) | React 19 / TypeScript / Vite / Zustand | Web / PWA client and admin console with zero third-party RTC SDKs, RNNoise WASM, and direct upload UX |
| [**rushhush-desktop**](https://github.com/RushHush/rushhush-desktop) | Rust / `iced` 0.14 / `cpal` / `mousiki` | Native GPU-rendered desktop client with DeepFilterNet3 / RNNoise, Opus-over-EasyTier P2P, `easytier-core` sidecar, and Game LAN support |
| [**rushhush-mobile**](https://github.com/RushHush/rushhush-mobile) | Flutter (Dart + FFI) | Cross-platform iOS / Android client with WebRTC SFU, EasyTier dynamic-library P2P, and background / CallKit support |
| [**rushhush-website**](https://github.com/RushHush/rushhush-website) | Vue 3 / TypeScript / Vite | Official RushHush portal and documentation site (deployed on GitHub Pages) |

---

## Architecture at a Glance

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        DESK["rushhush-desktop (Rust / iced)\nBundled easytier-core Sidecar\nServer SFU + Native Opus P2P"]
        MOB["rushhush-mobile (Flutter)\nBundled libeasytier_ffi / EasyTier.framework\nServer SFU + Native Opus P2P"]
        WEB["rushhush-web (Web / PWA)\nNative WebRTC to Server SFU"]
    end

    subgraph Host["Self-Hosted Server (Docker-Free Release)"]
        SUP["rushhush-server (Go Main Process)\nREST API / WSS Signaling / MeshTicket\nEmbedded Pion WebRTC SFU + certmagic + Embedded Web UI"]
        ET["easytier-core (Child Process)\nNo-TUN / Private Bootstrap & Relay Fallback"]
        DATA["data/ Local Storage\nSQLite (WAL) / Attachments / TLS Certs"]
    end

    Clients -->|"HTTPS / WSS"| SUP
    SUP -->|"Local RPC / Supervision"| ET
    SUP --> DATA

    DESK <-->|"EasyTier Direct P2P (User-Space Encrypted Opus)"| MOB
    DESK -.->|"Private Relay on NAT Traversal Fallback"| ET
    MOB -.->|"Private Relay on NAT Traversal Fallback"| ET

    WEB <-->|"WebRTC DTLS-SRTP"| SUP
    DESK <-->|"SFU / Large Rooms / Privacy Fallback"| SUP
    MOB <-->|"SFU / Large Rooms / Privacy Fallback"| SUP
```

---

## Roadmap

- **Phase 0 (Completed)**: Architecture & cross-platform protocol specifications finalized; multi-repo scaffolding initialized.
- **Phase 1 (Completed)**: End-to-end Docker-free dual-process voice loop on `rushhush-server` and `rushhush-web` (embedded Pion SFU + `easytier-core` + `certmagic` + SQLite + multi-backend blobstore).
- **Phase 2 (Core Completed)**: Native Rust (`iced` 0.14) `rushhush-desktop` client, EasyTier sidecar, Opus P2P, `cpal` native audio, and RNNoise / DeepFilterNet3 noise suppression.
- **Phase 3 (In Progress)**: `rushhush-mobile` native WebRTC, dynamic-library FFI P2P, Android foreground service keep-alive, and iOS CallKit / Bluetooth routing.
- **Phase 4 (Planned)**: Screen sharing, optional embedded `pion/turn` relay, in-game overlay, E2EE (SFrame), and Bot API.

---

## Third-Party Notices & Compliance

For full license notices and component replacement instructions for third-party open-source dependencies—including **EasyTier** (`LGPL-3.0`), **Pion WebRTC** (`MIT`), **CertMagic** (`Apache-2.0`), **DeepFilterNet3 (`deep-filter-rt`)** (`MIT OR Apache-2.0`), **nnnoiseless** (`BSD-3-Clause`), and **cpal** (`Apache-2.0`)—see [`THIRD_PARTY_NOTICES.md`](https://github.com/RushHush/rushhush-docs/blob/main/THIRD_PARTY_NOTICES.md).

<div align="center">

**[Official Website](https://rushhush.github.io/rushhush-website/)** · **[Architecture & Specs](https://github.com/RushHush/rushhush-docs)** · **[Report an Issue](https://github.com/RushHush/rushhush-docs/issues)**

</div>
