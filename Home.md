# GithubStarsManager Wiki

Local plugin docs for the Electron desktop app. Plugins are installed from a directory, disabled until you grant their declared permissions, and never receive GitHub tokens, AI keys, or Electron APIs.

插件系统仅在 Electron 桌面端可用。从本地目录安装，默认禁用，启用前必须确认 Manifest 权限。宿主不会把 GitHub Token、AI Key 或 Electron API 交给插件。

## English

- [Plugin usage](Plugin-Usage-EN) — install, enable, permissions, where plugin actions appear, community registry readout
- [Plugin development](Plugin-Development-EN) — Manifest, Worker API, page bridge, modal actions, limits, examples

Shipped with [PR #357](https://github.com/AmintaCCCP/GithubStarsManager/pull/357) (V1–V1.3), [PR #420](https://github.com/AmintaCCCP/GithubStarsManager/pull/420) (V1.4: modal actions `opensPage` with repository context, page clipboard/download output), and [PR #433](https://github.com/AmintaCCCP/GithubStarsManager/pull/433) (V1.5: page network capability `network.request` under `network:<host>` permissions, plus the Repo Insights example plugin). The [community plugin registry](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/registry) ([#389](https://github.com/AmintaCCCP/GithubStarsManager/pull/389) / [#394](https://github.com/AmintaCCCP/GithubStarsManager/pull/394)) is informational only — Settings compares installed plugins against it and flags updates, permission changes, and revoked or blocked versions; nothing is downloaded or disabled automatically. Official examples live in [`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins).

## 中文

- [插件使用](Plugin-Usage) — 安装、启用、权限、入口位置、社区注册表展示
- [插件开发](Plugin-Development) — Manifest、Worker API、页面 Bridge、弹窗动作、限额、示例

随 [PR #357](https://github.com/AmintaCCCP/GithubStarsManager/pull/357)（V1–V1.3）、[PR #420](https://github.com/AmintaCCCP/GithubStarsManager/pull/420)（V1.4：弹窗动作 `opensPage` 与仓库上下文、页面剪贴板 / 下载输出）与 [PR #433](https://github.com/AmintaCCCP/GithubStarsManager/pull/433)（V1.5：页面网络能力 `network.request` 与 `network:<host>` 权限、仓库洞察示例插件）合入。[社区插件注册表](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/registry)（[#389](https://github.com/AmintaCCCP/GithubStarsManager/pull/389) / [#394](https://github.com/AmintaCCCP/GithubStarsManager/pull/394)）只是信息展示：设置页会把已安装插件与注册表比对，提示更新、权限变化和撤销 / 拉黑状态，不会自动下载或停用任何插件。官方示例见 [`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins)。

## Trust model / 信任模型

| Kind / 类型 | Runtime / 运行时 | Trust / 信任级别 |
|---|---|---|
| Worker plugin (`main`) | Isolated `worker_threads.Worker` | Trusted local Node.js. Lifecycle, crash, and timeout isolation only — **not a security sandbox**. |
| Page plugin (`contributes.pages`) | Sandboxed iframe (`sandbox="allow-scripts allow-same-origin"`, origin `plugin-page://<id>`) + `plugin-page:` protocol | Untrusted page content. No Node, no Electron, no tokens. Data goes through a validated Host bridge. |

A plugin may ship both. The page isolation does not reduce Worker privileges.

带 `main` 的 Worker 插件是受信任的本地 Node.js 代码：Worker 只隔离生命周期、崩溃和超时，**不是安全沙箱**。页面插件在受限 iframe 中运行。两者可以同时存在；页面隔离不会降低 Worker 权限。
