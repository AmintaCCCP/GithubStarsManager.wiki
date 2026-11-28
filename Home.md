# GitHub Stars Manager Wiki

> **English** · **中文** — Official Plugin Platform Documentation (`apiVersion: "1"`, V1.0–V1.6)

The local plugin platform is available in the **Electron desktop app** under **Settings → Connection & diagnostics → Plugin Management** (**设置 → 连接与诊断 → 插件管理**). Plugins can be installed from a local directory or browsed and installed via self-managed GitHub plugin sources in the Plugin Marketplace. Every newly installed plugin starts **Disabled** until you review and confirm its declared permissions, and the Host never hands GitHub tokens, AI keys, WebDAV passwords, or Electron APIs to plugins.

插件系统仅在 **Electron 桌面端** 可用，入口位于 **设置 → 连接与诊断 → 插件管理**。支持从本地目录安装，或通过插件市场（社区插件注册表）添加受信任的 GitHub 仓库目录源浏览并一键安装/更新。所有新装插件默认**已禁用**，必须经用户逐项确认 Manifest 权限后才可启用；宿主绝不会把 GitHub Token、AI Key、WebDAV 密码或 Electron API 交给插件。

---

## Documentation / 文档导航

| Topic / 主题 | English | 中文 |
|---|---|---|
| **User Guide / 使用指南** | [Plugin Usage](Plugin-Usage-EN) — Marketplace, custom sources, permissions, custom icons, draggable card quick actions, SearXNG, troubleshooting | [插件使用](Plugin-Usage) — 插件市场、自定义源、权限确认、自定义图标、卡片快捷操作排序、SearXNG、排错 |
| **Developer Guide / 开发指南** | [Plugin Development](Plugin-Development-EN) — Manifest, Worker API, sandboxed pages, V1.4–V1.6 bridge (`opensPage`, `network.request`, `display: "popup"`, `shell.openExternal`), multi-account storage notes | [插件开发](Plugin-Development) — Manifest、Worker API、沙箱页面、V1.4–V1.6 能力桥（`opensPage`、`network.request`、`display: "popup"`、`shell.openExternal`）、多账号存储隔离说明 |
| **In-Repo Reference / 仓库技术文档** | — | [`docs/plugins/v1-development.md`](https://github.com/AmintaCCCP/GithubStarsManager/blob/main/docs/plugins/v1-development.md) |

---

## Platform Milestones / 能力演进

| Version / 版本 | Key Capabilities / 核心能力 | Reference / 参考 |
|---|---|---|
| **V1.0–V1.3** | Worker runtime (`worker_threads.Worker`), Release processors & Host download, sandboxed pages (`plugin-page:` + CSP + `postMessage` bridge), per-request confirmed `ai.generate` & SearXNG `web.search` | [PR #357](https://github.com/AmintaCCCP/GithubStarsManager/pull/357) |
| **V1.4** | Modal actions (`opensPage`) with repository metadata & README context, page clipboard (`clipboard.write` / `clipboard.writeImage`) and native file save (`downloads.saveFile`) | [PR #420](https://github.com/AmintaCCCP/GithubStarsManager/pull/420) |
| **V1.5** | Page read-only network proxy (`network.request` under `network:api.github.com`), anonymized `accountTag` / `acct`, and the Repo Insights dashboard example | [PR #433](https://github.com/AmintaCCCP/GithubStarsManager/pull/433) |
| **V1.6** | Compact non-fullscreen modal (`display: "popup"`), external links (`shell.openExternal`), Repo Custom Fields example | [PR #575](https://github.com/AmintaCCCP/GithubStarsManager/pull/575) |
| **UX & Marketplace** | Self-managed GitHub Plugin Marketplace with one-click install/update & official revocation/block enforcement ([`registry/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/registry)), 59 custom plugin icons, and draggable repository card quick actions | [PR #577](https://github.com/AmintaCCCP/GithubStarsManager/pull/577) · [PR #629](https://github.com/AmintaCCCP/GithubStarsManager/pull/629) · [PR #630](https://github.com/AmintaCCCP/GithubStarsManager/pull/630) |

---

## Official Examples / 官方示例

All 5 official example plugins live in [`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins) and are pre-configured as the default seed source in the Plugin Marketplace:

- **`markdown-exporter`** — Copy / export starred repositories as Markdown (Worker actions, processor, exporter)
- **`smart-release-recommender`** — Recommend OS/architecture-matched Release assets with Host download (Worker release processor)
- **`repo-info-card`** — Generate shareable HTML/PNG repository info cards with your configured AI (V1.4 fullscreen modal page)
- **`repo-insights`** — Live GitHub metrics dashboard with health score, Chart.js visualizations & optional AI recency analysis (V1.5 `network.request` page)
- **`repo-custom-fields`** — Attach per-repository custom text, Markdown/code notes & clickable links in a compact popup (V1.6 `display: "popup"` + `shell.openExternal`)

---

## Trust Model / 信任模型

| Kind / 类型 | Runtime / 运行时 | Trust Level / 信任级别 |
|---|---|---|
| **Worker plugin** (`main`) | Isolated `worker_threads.Worker` | Trusted local Node.js. Lifecycle, crash, and timeout isolation only — **not a security sandbox**. |
| **Page plugin** (`contributes.pages`) | Sandboxed iframe (`sandbox="allow-scripts allow-same-origin"`, origin `plugin-page://<id>`) + `plugin-page:` protocol | Untrusted page content. No Node, no Electron, no tokens. All Host access goes through a validated capability bridge. |

A plugin may ship both; page isolation never reduces Worker privileges. The Plugin Marketplace lets you add GitHub sources you trust, while the main process enforces official revocations and blocks from [`registry/removed-plugins.json`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/registry) and still requires explicit user confirmation before enabling any plugin.

带 `main` 的 Worker 插件属于受信任的本地 Node.js 代码：Worker 仅隔离生命周期、崩溃与超时，**不是安全沙箱**。页面插件运行在受限 iframe 中。两者可共存，但页面隔离不会降低 Worker 权限。插件市场允许添加你信任的 GitHub 源，主进程会同步核对官方 [`registry/removed-plugins.json`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/registry) 中的撤销与拉黑记录，且启用前始终需要用户明确确认权限。
