# GithubStarsManager Wiki

Local plugin docs for the Electron desktop app. Plugins are installed from a directory, disabled until you grant their declared permissions, and never receive GitHub tokens, AI keys, or Electron APIs.

插件系统仅在 Electron 桌面端可用。从本地目录安装，默认禁用，启用前必须确认 Manifest 权限。宿主不会把 GitHub Token、AI Key 或 Electron API 交给插件。

## English

- [Plugin usage](Plugin-Usage-EN) — install, enable, permissions, where plugin actions appear
- [Plugin development](Plugin-Development-EN) — Manifest, Worker API, page bridge, limits, examples

Shipped with [PR #357](https://github.com/AmintaCCCP/GithubStarsManager/pull/357). Official examples live in [`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins).

## 中文

- [插件使用](Plugin-Usage) — 安装、启用、权限、入口位置
- [插件开发](Plugin-Development) — Manifest、Worker API、页面 Bridge、限额、示例

随 [PR #357](https://github.com/AmintaCCCP/GithubStarsManager/pull/357) 合入。官方示例见 [`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins)。

## Trust model / 信任模型

| Kind / 类型 | Runtime / 运行时 | Trust / 信任级别 |
|---|---|---|
| Worker plugin (`main`) | Isolated `worker_threads.Worker` | Trusted local Node.js. Lifecycle, crash, and timeout isolation only — **not a security sandbox**. |
| Page plugin (`contributes.pages`) | Sandboxed iframe (`sandbox="allow-scripts"`) + `plugin-page:` protocol | Untrusted page content. No Node, no Electron, no tokens. Data goes through a validated Host bridge. |

A plugin may ship both. The page isolation does not reduce Worker privileges.

带 `main` 的 Worker 插件是受信任的本地 Node.js 代码：Worker 只隔离生命周期、崩溃和超时，**不是安全沙箱**。页面插件在受限 iframe 中运行。两者可以同时存在；页面隔离不会降低 Worker 权限。
