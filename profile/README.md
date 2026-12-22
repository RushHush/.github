<div align="center">

<img src="https://raw.githubusercontent.com/RushHush/.github/main/profile/assets/logo.png" width="96" height="96" alt="RushHush Logo" />

# RushHush

**轻量化、低延迟、零云依赖、全平台一致体验的自托管双模语音聊天系统**

*Lightweight, low-latency, self-hosted dual-transport voice chat powered by embedded Pion WebRTC SFU & EasyTier user-space P2P.*

[![Website](https://img.shields.io/badge/Website-rushhush.github.io-4a9fd8?style=flat-square)](https://rushhush.github.io/rushhush-website/)
[![Docs](https://img.shields.io/badge/Docs-SSOT_Specs-22c55e?style=flat-square)](https://github.com/RushHush/rushhush-docs)
[![Go](https://img.shields.io/badge/Server-Go_1.25_%2B_Pion-00ADD8?style=flat-square)](https://github.com/RushHush/rushhush-server)
[![Rust](https://img.shields.io/badge/Desktop-Rust_%2B_iced_0.14-DEA584?style=flat-square)](https://github.com/RushHush/rushhush-desktop)
[![React](https://img.shields.io/badge/Web-React_19_%2B_Vite-61DAFB?style=flat-square)](https://github.com/RushHush/rushhush-web)
[![Flutter](https://img.shields.io/badge/Mobile-Flutter-02569B?style=flat-square)](https://github.com/RushHush/rushhush-mobile)

**简体中文** · [English](https://github.com/RushHush/.github/blob/main/profile/README.en.md)

</div>

---

## 关于 RushHush

**RushHush** 致力于提供可完全自托管、无第三方云服务绑定的语音通话与频道协作体验。系统在传输层采用 **Server 转发（内嵌 Pion WebRTC 音频 SFU）** 与 **EasyTier 用户态直连 P2P** 双模架构，在保障低延迟点对点通话的同时，兼顾大房间分发、浏览器兼容、弱网兜底与隐私中继保护。

> **为什么叫 RushHush？** — *Rush for latency, Hush for noise & privacy.*（极速低延迟，静谧护隐私）
> - **Rush（极速响应）**：代表毫秒级低延迟实时通话与游戏开黑联机体验（EasyTier 用户态 P2P 直连与按需 TUN 联机）。
> - **Hush（静谧与私密）**：代表自托管零云依赖的私密通信（`privacyRelayOnly` 隐藏公网 IP、房间级隔离），以及 DeepFilterNet3 / RNNoise AI 降噪对环境底噪的静默过滤。

### 核心特性

- **双模传输引擎（`auto` / `server` / `p2p`）**
  - 原生端小规模通话优先建立 **Opus-over-EasyTier** 用户态 P2P 直连；存在 Web 成员、大房间、弱网或隐私要求时通过 **Make-Before-Break** 无缝切换至服务端内嵌 **Pion WebRTC SFU**。
- **隐私隔离与免提权运行**
  - 支持频道级传输模式策略及用户本地 `privacyRelayOnly`（强制走 SFU / 中继隐藏公网 IP）。
  - 语音通信模式下 EasyTier 默认以 `--no-tun` + `--private-mode true` 运行，无需创建系统虚拟网卡或提权；桌面端与移动端另支持按需启用游戏局域网联机（TUN）。
- **无 Docker 解压即用部署**
  - `rushhush-server` 单一 Go 主进程内置 REST API、WSS 信令、Pion WebRTC 音频 SFU、SQLite (WAL)、`certmagic` 自动 HTTPS、多后端对象存储（支持直传预签名）与内嵌 Web 前端，仅通过 Supervisor 托管一个 `easytier-core` 子进程。
- **原生音频管线与多档 AI 降噪**
  - 全端支持 48kHz Opus 同频道多码率共存（`low` 32k / `voice` 64k / `high` 96k / `music` 128k）。
  - Web 端支持 WebRTC NS 与按需加载的 RNNoise WASM；桌面端基于 `cpal` 提供原生音频采集，内置纯 Rust **RNNoise** (`nnnoiseless`) 与 **DeepFilterNet3** (`deep-filter-rt`)、80Hz 高通滤波及 VAD 噪声门。
- **清晰的开源许可边界**
  - LGPL-3.0 组件（`easytier-core` / `libeasytier_ffi`）在服务端与桌面端以独立 Sidecar 进程隔离，在移动端以动态库形式集成，支持用户按规范自行替换兼容二进制。

---

## 组织仓库地图

| 仓库 | 技术栈 | 职责定位 |
| :--- | :--- | :--- |
| [**rushhush-docs**](https://github.com/RushHush/rushhush-docs) | Markdown / OpenAPI 3.1 / YAML | **唯一事实源（SSOT）**：总体架构、REST / WS / MeshTicket / 存储与附件规范、UI 设计稿（33 画板）及部署指南 |
| [**rushhush-server**](https://github.com/RushHush/rushhush-server) | Go 1.25 / Pion WebRTC v4 / SQLite / `certmagic` | 自托管控制面宿主、音频 SFU、MeshTicket 签发、多后端 Blobstore、内嵌 Web 静态资源与 `easytier-core` Supervisor |
| [**rushhush-web**](https://github.com/RushHush/rushhush-web) | React 19 / TypeScript / Vite / Zustand | Web / PWA 客户端与管理控制台，零第三方 RTC SDK，支持 RNNoise WASM 降噪与直传上传 |
| [**rushhush-desktop**](https://github.com/RushHush/rushhush-desktop) | Rust / `iced` 0.14 / `cpal` / `mousiki` | 原生 GPU 渲染桌面端，集成 DeepFilterNet3 / RNNoise 降噪、原生 Opus P2P、`easytier-core` Sidecar 与游戏局域网联机 |
| [**rushhush-mobile**](https://github.com/RushHush/rushhush-mobile) | Flutter (Dart + FFI) | iOS / Android 跨平台移动客户端，提供 SFU 通话、EasyTier 动态库 P2P 及后台保活 / CallKit 支持 |
| [**rushhush-website**](https://github.com/RushHush/rushhush-website) | Vue 3 / TypeScript / Vite | RushHush 官方门户与文档展示站（部署于 GitHub Pages） |

---

## 总体架构速览

```mermaid
flowchart TB
    subgraph Clients["客户端层"]
        DESK["rushhush-desktop (Rust / iced)\n内置 easytier-core Sidecar\nServer SFU + 原生 Opus P2P"]
        MOB["rushhush-mobile (Flutter)\n内置 libeasytier_ffi / EasyTier.framework\nServer SFU + 原生 Opus P2P"]
        WEB["rushhush-web (Web / PWA)\n原生 WebRTC 直连 Server SFU"]
    end

    subgraph Host["自托管服务端 (无 Docker 单发行包)"]
        SUP["rushhush-server (Go 主进程)\nREST API / WSS 信令 / MeshTicket\n内嵌 Pion WebRTC SFU + certmagic + 内嵌 Web UI"]
        ET["easytier-core (子进程)\n无 TUN / 私有引导与中继兜底"]
        DATA["data/ 本地存储\nSQLite (WAL) / 附件存储 / TLS 证书"]
    end

    Clients -->|"HTTPS / WSS"| SUP
    SUP -->|"本地 RPC / 进程托管"| ET
    SUP --> DATA

    DESK <-->|"EasyTier 直连 P2P (Opus 用户态加密)"| MOB
    DESK -.->|"打洞失败时私有中继"| ET
    MOB -.->|"打洞失败时私有中继"| ET

    WEB <-->|"WebRTC DTLS-SRTP"| SUP
    DESK <-->|"SFU / 大房间 / 隐私回退"| SUP
    MOB <-->|"SFU / 大房间 / 隐私回退"| SUP
```

---

## 发展路线图

- **Phase 0（已完成）**：架构与跨端协议契约定稿、多仓库脚手架初始化。
- **Phase 1（已完成）**：`rushhush-server` 与 `rushhush-web` 跑通无 Docker 双进程自托管闭环（内嵌 Pion SFU + `easytier-core` + `certmagic` + SQLite + 多后端对象存储）。
- **Phase 2（已完成核心能力）**：`rushhush-desktop` 原生 Rust (`iced` 0.14) 客户端、EasyTier Sidecar、Opus P2P、`cpal` 原生音频与 RNNoise / DeepFilterNet3 降噪。
- **Phase 3（进行中）**：`rushhush-mobile` 移动端原生 WebRTC、动态库 FFI P2P、Android 前台保活与 iOS CallKit / 蓝牙音频路由。
- **Phase 4（规划中）**：屏幕共享、可选内嵌 `pion/turn` 中继、游戏悬浮窗、E2EE（SFrame）与 Bot API。

---

## 开源组件与合规声明

RushHush 核心集成的第三方开源组件（包括 **EasyTier** `LGPL-3.0`、**Pion WebRTC** `MIT`、**CertMagic** `Apache-2.0`、**DeepFilterNet3 (`deep-filter-rt`)** `MIT OR Apache-2.0`、**nnnoiseless** `BSD-3-Clause`、**cpal** `Apache-2.0` 等）之完整声明与替换说明，请查阅 [`THIRD_PARTY_NOTICES.md`](https://github.com/RushHush/rushhush-docs/blob/main/THIRD_PARTY_NOTICES.md)。

<div align="center">

**[访问 RushHush 官网](https://rushhush.github.io/rushhush-website/)** · **[阅读架构文档](https://github.com/RushHush/rushhush-docs)** · **[提交 Issue 反馈](https://github.com/RushHush/rushhush-docs/issues)**

</div>
