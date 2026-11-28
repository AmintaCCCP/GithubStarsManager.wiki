# 插件开发

**简体中文** | [English](Plugin-Development-EN) · [Wiki 首页](Home) · [插件使用](Plugin-Usage)

面向本地插件作者。当前 API 为 `apiVersion: "1"`（V1.0 / V1.1 / V1.2 / V1.3 / V1.4 / V1.5 / V1.6 同属这一 major）。

对照实现：[PR #357](https://github.com/AmintaCCCP/GithubStarsManager/pull/357)（V1–V1.3）、[PR #420](https://github.com/AmintaCCCP/GithubStarsManager/pull/420)（V1.4 弹窗动作与页面输出）、[PR #433](https://github.com/AmintaCCCP/GithubStarsManager/pull/433)（V1.5 页面网络能力与仓库洞察）、[PR #575](https://github.com/AmintaCCCP/GithubStarsManager/pull/575)（V1.6 紧凑弹窗 `display: "popup"` 与外链 `shell.openExternal`）、[PR #577](https://github.com/AmintaCCCP/GithubStarsManager/pull/577)（自定义图标与卡片快捷操作）、[`docs/plugins/v1-development.md`](https://github.com/AmintaCCCP/GithubStarsManager/blob/main/docs/plugins/v1-development.md)、[`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins)。

## 核心原则

> Plugins should request capabilities, not inherit Electron privileges.

- 插件申请宿主定义并严格校验的能力，不继承 Electron 或 Node 权限。
- 宿主**绝不**把 GitHub Token、AI Key、WebDAV 密码、Electron API、原始 IPC 或 Zustand Store 交给插件。
- **Worker 运行受信任本地 Node.js**：`worker_threads.Worker` 仅隔离生命周期、崩溃和超时，**不是安全沙箱**。
- **页面内容视为不可信**：沙箱 iframe + 自定义 `plugin-page:` 协议 + 严格 CSP + 校验过的 `postMessage` 桥。
- **用户主导的插件市场**：用户可自行添加 GitHub 仓库目录作为插件源进行一键安装/更新，主进程叠加校验官方 `removed-plugins.json` 撤销/拉黑记录；依然**没有静默启用与自动更新**，所有安装与权限授权均由用户主动触发。

## 最小目录与分发结构

Worker 插件：

```text
my-plugin/
├─ manifest.json
└─ worker.js
```

纯页面插件（或仅含 `opensPage` 弹窗动作的插件）可省略 `main`：

```text
my-plugin/
├─ manifest.json
└─ ui/
   ├─ index.html
   ├─ index.js
   └─ style.css
```

- **本地安装**：**设置 → 连接与诊断 → 插件管理 → 安装本地插件**，选择插件目录。
- **作为 GitHub 插件源分发**：把多个插件目录并列放在公开 GitHub 仓库的同一目录（例如 `https://github.com/owner/repo/tree/main/plugins`），每个子目录包含独立的 `manifest.json` 即可被插件市场自动发现。注意不要在插件目录中包含 git submodule、符号链接、或 Windows 保留文件名（`CON`、`NUL` 等）。
- **包体限额**：最多 2000 个文件、合计 50 MiB、禁止符号链接；入口路径必须位于插件目录内，绝对路径、`..` 穿越与符号链接逃逸会被拒绝。

## Manifest 规范

未知顶层字段、未知贡献字段一律拒绝。`manifestVersion` 必须为 `1`，`apiVersion` 必须为 `"1"`。

```json
{
  "manifestVersion": 1,
  "id": "com.example.markdown-exporter",
  "name": "Markdown Exporter",
  "version": "0.1.0",
  "description": "Export selected repositories as Markdown",
  "author": "Example",
  "apiVersion": "1",
  "main": "worker.js",
  "permissions": ["repositories:read", "storage", "clipboard:write"],
  "contributes": {
    "repositoryActions": [
      {
        "id": "copy-repository",
        "title": "Copy repository",
        "icon": "file-text",
        "placement": "repository-card"
      }
    ],
    "repositoryProcessors": [
      { "id": "health", "title": "Repository health" }
    ],
    "releaseProcessors": [
      { "id": "recommend-asset", "title": "Recommend asset" }
    ],
    "exporters": [
      {
        "id": "markdown",
        "title": "Markdown",
        "fileExtension": ".md",
        "mimeType": "text/markdown"
      }
    ],
    "pages": [
      { "id": "dashboard", "title": "Repository Health", "entry": "ui/index.html" }
    ]
  }
}
```

### 顶层字段

| 字段 | 必填 | 规则 |
|---|---|---|
| `manifestVersion` | 是 | 数字 `1` |
| `id` | 是 | `/^[a-z0-9]+(?:[.-][a-z0-9]+)+$/`（如 `com.example.foo`），安装后不可改 |
| `name` | 是 | 非空字符串 |
| `version` | 是 | SemVer（如 `0.1.0`） |
| `apiVersion` | 是 | 字符串 `"1"` |
| `description` | 否 | 非空字符串 |
| `author` | 否 | 非空字符串 |
| `main` | 条件 | 插件目录内 Worker 入口相对路径。声明普通 `repositoryActions`（无 `opensPage`）、`repositoryProcessors`、`releaseProcessors` 或 `exporters` 时必填；纯页面插件与仅含 `opensPage` 动作的插件可省略 |
| `permissions` | 是 | 无重复的字符串数组 |
| `contributes` | 是 | 贡献点对象；必须至少具备 `main` 或至少一个 `pages` 项 |

### 贡献点（`contributes`）

贡献点 `id` 须满足 `/^[a-z0-9]+(?:[._-][a-z0-9]+)*$/` 且在同一数组内唯一：

| 贡献 | 字段 | 说明 |
|---|---|---|
| `repositoryActions` | `id`, `title`, `placement`，可选 `icon`、`opensPage`、`display` | `placement` 为 `repository-card` 或 `bulk-toolbar`。`icon` 可选宿主内置 59 个图标 key 之一（见下）；`opensPage` 指向本插件页面 id（仅限 `repository-card`，见 V1.4）；`display` 为 `fullscreen`（默认）或 `popup`（仅限搭配 `opensPage`，见 V1.6） |
| `repositoryProcessors` | `id`, `title` | Host API 已实现，**当前无独立 UI** |
| `releaseProcessors` | `id`, `title` | 出现在 Release「插件资产推荐」 |
| `exporters` | `id`, `title`, `fileExtension`, `mimeType` | `fileExtension` 如 `.md`（1–10 位字母数字）；`mimeType` 如 `text/markdown` |
| `pages` | `id`, `title`, `entry` | `entry` 必须是 `.html` 文件 |

仓库类贡献（actions / processors / exporters）需要 `repositories:read` 或 `privateRepositories:read`；Release 处理器需要 `releases:read`。

### 动作图标与快捷操作（`icon`）

- `repositoryActions[].icon` 支持宿主内置的 **59 个 Lucide 图标 key**（如 `plug`、`bot`、`brain-circuit`、`sparkles`、`wand`、`zap`、`rocket`、`code`、`terminal`、`wrench`、`database`、`globe`、`file-text`、`chart`、`activity`、`tag`、`bookmark`、`external-link`、`download` 等，完整清单见 [`src/plugins/pluginIcons.ts`](https://github.com/AmintaCCCP/GithubStarsManager/blob/main/src/plugins/pluginIcons.ts)）。
- 宿主会自动规范化该字段（去空白、小写、移除可选 `lucide:` 前缀）；未知 key 回退为默认 `plug`。
- 用户可在插件管理页自定义插件图标，渲染优先级：**用户自定义图标 > Manifest `action.icon` > 默认 `plug`**。
- 启用后的 `repository-card` 动作会自动出现在 **外观设置 → 仓库卡片快捷操作**，允许用户勾选固定到卡片上并拖拽调整顺序。

## 权限清单

未实现的预留权限可写入 Manifest，但不会解锁 Host API。启用时须一次性确认全部权限；若更新后权限集合变化，插件会停用并要求重新确认。

| 权限 | 适用范围 | 行为 |
|---|---|---|
| `repositories:read` | Worker + 页面 | 读取宿主已加载的仓库快照，**包含已收藏的私有仓库元数据**；启用时单独提示 |
| `privateRepositories:read` | Worker + 页面 | 预留独立过滤；当前与 `repositories:read` 同样覆盖私有仓库，也可单独通过仓库贡献权限校验 |
| `releases:read` | Worker + 页面 | 读取宿主已加载的 Release / Asset 快照（不含下载 URL） |
| `storage` | Worker + 页面 | 按插件隔离的 JSON 存储 |
| `clipboard:write` | Worker + 页面 | Worker Action 的 `copy` 建议；页面 Bridge 的 `clipboard.write` / `clipboard.writeImage`（V1.4） |
| `external:open` | Worker + 页面 | Worker Action 的 `open-external`（无凭据 HTTPS）；页面 Bridge 的 `shell.openExternal`（V1.6，公网 http/https 白名单） |
| `downloads:create` | Worker + 页面 | Release 推荐显示「宿主下载」；页面 Bridge 的 `downloads.saveFile`（V1.4）。始终由用户在原生对话框确认保存位置，插件拿不到 URL 与本地路径 |
| `ai:invoke` | **仅页面 Bridge** | 逐次确认后调用当前激活 AI Provider。Worker `context` 无此方法 |
| `web:search` | **仅页面 Bridge** | 逐次确认后查询用户配置的 SearXNG 实例。Worker `context` 无此方法 |
| `network:<domain>` | **仅页面 Bridge**（V1.5） | 按主机授权的只读 GET 代理（宿主附用户 GitHub Token）；当前仅支持 `api.github.com` 且端点受白名单限制，域名须为公网主机名且禁止 `localhost`。Worker 无此方法 |
| `repositories:write` | 预留 | V1 不提供写入仓库的 Host API |
| `gists:read` | 预留 | V1 不提供 Gist 查询 |

## Worker API

入口使用 CommonJS 导出：

```js
module.exports = {
  async activate(context) {},
  async deactivate() {},
  async runAction({ actionId, repositories }) {},
  async runProcessor({ processorId, repositories }) {},
  async runReleaseProcessor({ processorId, repository, release, hostEnvironment }) {},
  async runExporter({ exporterId, repositories }) {},
};
```

生命周期方法可省略；声明了贡献却缺少对应导出函数会报错（如 `PLUGIN_ACTION_HANDLER_MISSING`）。单次调用默认 **5 秒**超时，超时或协议错误会终止该插件运行时并将状态置为错误。

### `activate(context)`

`context` 经 `Object.freeze` 冻结，只包含：

```js
{
  pluginId: 'com.example.foo',
  permissions: Object.freeze([...]),
  log: { debug, info, warning, error },
  storage?,   // 仅获批 storage 时提供
  github?,    // 仅获批 repositories:read / privateRepositories:read / releases:read 时提供
}
```

- **日志**：`await context.log.info('Activated', { enabled: true })`。常见 Token、`Authorization` Header 及匹配 `authorization|api-key|token|secret|password|credential` 的字段会被脱敏；单条最长 4000 字符、日志文件上限 1 MiB，并在桌面端 **诊断日志 → 插件** 可见。AI 请求正文不会写入调试日志。
- **存储（需 `storage`）**：`storage.set(key, value)` / `storage.get(key)`（不存在返回 `null`，返回深拷贝）/ `storage.delete(key)`。key 长度 1–128 字符，禁止 `__proto__` / `prototype` / `constructor`；单值上限 64 KiB、单插件合计 1 MiB；值必须 JSON 可序列化。
- **内存快照查询**：`github.searchRepositories(query, { limit })`（`query` 1–200 字符、`limit` 1–100 默认 20，匹配 `full_name` / `description` / `topics`）、`github.getRepository(repositoryId)`、`github.getRelease(releaseId)`（未找到返回 `null`）。只查内存脱敏快照，不发实时请求。

Worker **不提供** `ai.generate`、`web.search`、`network.request`、`clipboard.*`、`downloads.*`、`shell.openExternal` 或任意 `fetch` / 文件系统封装。

## 传入的数据结构

宿主会裁剪字段。仓库摘要（不含 README、本地备注、AI 对话、访问历史或凭据）：

```js
{
  id, name, full_name, description, html_url,
  stargazers_count, forks_count, language,
  created_at, updated_at, pushed_at,
  owner: { login },
  topics,          // 最多 100 个字符串
  license
}
```

Release 摘要：

```js
{
  id, tag_name, name, body,   // body 最多 256 KiB
  published_at, html_url, prerelease,
  repository: { id, full_name, name },
  assets: [{
    id, name, size, download_count, content_type, created_at, updated_at
  }]                          // 最多 500 个；不含 browser_download_url
}
```

`runReleaseProcessor` 额外收到 `hostEnvironment: { os: process.platform, arch: process.arch }`（如 `{ os: 'darwin', arch: 'arm64' }`）。单次 Action / Processor / Exporter 最多接收 **1000** 个仓库。

## 返回结构

未知字段一律拒绝，结果须 JSON 可序列化：

- **`runAction`**（上限 1 MiB，禁止 HTML 或宿主命令）：
  ```js
  return { type: 'text', content: '...', suggestedAction: 'copy' }; // 或 'save'
  return { type: 'notice', level: 'info', message: 'Done' };        // info | warning | error
  return { type: 'open-external', url: 'https://example.com' };     // 仅无凭据 HTTPS
  ```
- **`runProcessor`**（上限 1 MiB，仅引用输入仓库 ID，当前无独立 UI）：
  ```js
  return { repositories: [{ id: 1, summary: 'Active', tags: ['healthy'], category: 'tools' }] };
  ```
- **`runExporter`**（`content` 纯文本上限 5 MiB；扩展名与 MIME 以 Manifest 为准，`fileName` 禁止路径分隔符）：
  ```js
  return { content: '# Repositories', fileName: 'stars.md' };
  ```
- **`runReleaseProcessor`**（`recommendedAssetId` 须属于当前 Release、`confidence` 在 `[0, 1]`、`reason` ≤ 2000 字符；宿主下载上限 8 GiB）：
  ```js
  return { recommendedAssetId: 123, confidence: 0.92, reason: 'Windows x64 installer' };
  ```

## 页面贡献（V1.2）

纯页面插件可省略 `main`，启用后在 **设置 → 连接与诊断 → 插件管理** 点「打开页面：…」。

- **协议与资源**：宿主通过 `plugin-page:` 协议服务页面目录内的静态文件，拒绝路径穿越、符号链接逃逸及访问 `manifest.json` / `main`。单资源上限 20 MiB；允许扩展名：`.html` `.js` `.mjs` `.css` `.json` `.svg` `.png` `.jpg` `.jpeg` `.webp` `.gif` `.ico` `.woff` `.woff2`。
- **沙箱与 CSP**：iframe 配置 `sandbox="allow-scripts allow-same-origin"` 与 `referrerPolicy="no-referrer"`，来源为 `plugin-page://<插件 id>`。CSP 为 `default-src 'none'`：script / style 仅限本插件 origin（无 `'unsafe-inline'`，动态样式请用外链 CSS 或 Constructable Stylesheet；Shadow DOM 中 `:root` 不可用），图片/字体额外允许 `data:`；`connect-src 'none'`、嵌套框架、Worker、表单一律禁止。前端框架须预构建为本地静态资源，禁止引入 CDN。

### `postMessage` 协议

宿主加载 iframe 后发送：

```js
{ type: 'plugin-page:init', pluginId, pageId, token, context? }
```

页面请求与宿主响应：

```js
window.parent.postMessage({
  type: 'plugin-page:request',
  pluginId: 'com.example.repo-insights',
  pageId: 'insights',
  requestId: 'request_1',          // /^[a-zA-Z0-9_-]{1,64}$/
  token,
  origin: 'plugin-page://com.example.repo-insights',
  method: 'repositories.search',
  args: { query: 'react', limit: 20 },
}, '*');

// 宿主定向发往 plugin-page://<插件 id>：
// { type: 'plugin-page:response', pluginId, pageId, requestId, token, success: true, value }
// { type: 'plugin-page:response', pluginId, pageId, requestId, token, success: false, error: { code, message } }
```

由于宿主窗口在开发期是 `localhost`、打包后是 `file://`，页面发往宿主须使用 `'*'` 并显式附带 `origin` 字段。宿主校验 `event.source`、`event.origin`、消息内 `origin`、一次性 `token` 与字段白名单。iframe 重新加载会签发新 `token`；页面关闭、插件停用或卸载会立即中止所有进行中的请求并令权限失效。

限流：最多 **8** 个并发在途请求、每分钟最多 **120** 次；`args` JSON 上限 **1 MiB**（`clipboard.writeImage` 与 `downloads.saveFile` 为 **10 MiB**）。

### 页面 Bridge 方法汇总

| method | 权限 | args | 返回 / 行为 |
|---|---|---|---|
| `repositories.search` | `repositories:read` / `privateRepositories:read` | `{ query, limit? }`（query ≤ 200，limit 1–100） | 仓库快照数组 |
| `repositories.get` | 同上 | `{ repositoryId }` 正整数 | 仓库快照或失败 |
| `releases.get` | `releases:read` | `{ releaseId }` 正整数 | Release 快照（无下载 URL） |
| `storage.get` / `set` / `delete` | `storage` | `{ key, value? }` | 与 Worker storage 一致 |
| `ai.generate` | `ai:invoke` | `{ system, user, maxTokens? }` | V1.3：逐次确认，返回生成文本 |
| `web.search` | `web:search` | `{ query, limit? }` | V1.3：逐次确认，返回搜索结果数组 |
| `clipboard.write` | `clipboard:write` | `{ text }`（≤ 200,000 字符） | V1.4：写入系统剪贴板 |
| `clipboard.writeImage` | `clipboard:write` | `{ dataBase64 }`（PNG，≤ 10 MiB） | V1.4：写入剪贴板图像 |
| `downloads.saveFile` | `downloads:create` | `{ fileName, dataBase64 }`（≤ 10 MiB） | V1.4：原生保存对话框确认后写入 |
| `network.request` | `network:<host>` | `{ host, path, query? }` | V1.5：白名单只读 GET 代理 |
| `shell.openExternal` | `external:open` | `{ url }`（公网 http/https，≤ 2048） | V1.6：经宿主用系统浏览器打开外链 |

## 页面高级能力（V1.3）

### `ai.generate`

```js
method: 'ai.generate',
args: {
  system: 'Summarize this repository',  // ≤ 2000 字符
  user: 'Public repository details',    // 非空，≤ 160000 字符（支持携带完整 README）
  maxTokens: 500                        // 可选，1–4000
}
// 成功：value 为生成文本（≤ 65536 字符）
```

宿主校验权限后弹窗展示完整 system/user 文本、当前 Provider、模型及目标地址（提示可能经后端代理转发）。用户拒绝则不发送；未配置 Provider 直接失败不回退；关闭页面自动中止请求。

### `web.search`

```js
method: 'web.search',
args: { query: 'open source alternatives', limit: 5 } // query ≤ 200；limit 1–10，默认 5
// 成功：value: [{ title, url, snippet }]
```

需用户在插件管理页配置启用 JSON 输出的公网 HTTPS SearXNG 实例。每次搜索确认完整查询词与实例地址；宿主拒绝非 HTTPS、带凭据、localhost/内网/IP，不跟随重定向，超时 8 秒，响应上限 256 KiB，仅返回无凭据 HTTPS 结果链接。

## 弹窗动作与页面输出（V1.4）

在 `repositoryActions` 中配置 `opensPage` 后，点击仓库卡片动作会在弹窗中打开指定页面而不启动 Worker：

```json
{
  "contributes": {
    "repositoryActions": [
      {
        "id": "generate-info-card",
        "title": "生成仓库信息卡",
        "placement": "repository-card",
        "opensPage": "info-card"
      }
    ],
    "pages": [
      { "id": "info-card", "title": "Repository Info Card", "entry": "ui/index.html" }
    ]
  }
}
```

- `opensPage` 仅允许 `placement: "repository-card"` 且须指向本插件声明的页面 id；仅含弹窗动作的插件无需 `main`，仍需 `repositories:read` 或 `privateRepositories:read`。
- **仓库上下文**：宿主随 `plugin-page:init` 下发 `context: { repository, readme, language, theme, accountTag }`（`popup` 形态跳过 `readme`）。`repository` 为宿主白名单投影（含基础字段以及 `custom_description`、`ai_summary`）。全屏弹窗异步拉取 `readme`（失败为 `null`），到位后用同一 `token` 重发 `init`，页面应仅更新数据而不覆盖用户已看到的状态提示。从设置页打开的入口没有 `context`，页面需自行兜底。
- **页面输出方法**：`clipboard.write`、`clipboard.writeImage`、`downloads.saveFile` 由宿主主进程 `hostOperations` 执行，仅页面路由可用。两个二进制方法载荷预算为 **10 MiB**；`downloads.saveFile` 会清理文件名（去路径分隔符与控制字符、无扩展名补 `.png`），经原生保存对话框确认后写入并返回最终文件名，插件拿不到完整路径。

## 页面网络能力（V1.5）

声明 `network:api.github.com` 的页面插件可通过 `network.request` 代理只读 GET 请求；权限在启用时一次性确认，不逐次弹窗。

```js
method: 'network.request',
args: {
  host: 'api.github.com',
  path: '/repos/facebook/react/stats/commit_activity',
  query: { per_page: 12 } // 可选：仅允许 per_page / page（1–100）与 pulls 的 state（open|closed|all）
}
// 成功：value: { status, body, acct }
// 202 / 204 时 body 为 null；非 2xx 归一为 success: false（code: 'PLUGIN_NETWORK_HTTP_ERROR'）
```

主进程与渲染端双侧同闸门校验：

- **主机与路径白名单**：当前仅 `api.github.com`；纯路径（禁止查询串、片段、凭据、空白、空段、`.` / `..`）须匹配 `/repos/{owner}/{repo}`、`/stats/commit_activity`、`/stats/participation`、`/stats/code_frequency`、`/contributors`、`/languages`、`/releases`、`/pulls`、`/tags`、`/stargazers`、`/stargazers/history`、`/community/profile`、`/security-advisories` 或 `/users/{login}`。
- **安全与限额**：仅 GET，固定请求头（有 Token 时附 `Authorization: Bearer`，Token 不进 IPC 且页面不可见；匿名限额 60 次/小时）；拒绝重定向（`redirect: 'error'`）；超时 15 秒、正文上限 4 MiB；结果回传前二次复核插件仍处于启用状态。
- **`202` 与 `acct`**：`stats/*` 首次返回 `202`（`body: null`）代表统计生成中，应引导重试；`acct` 为当前 Token 的 SHA-256 前 16 位十六进制（匿名时为 `'anon'`），用于按账号隔离本地缓存。

## 弹窗形态与外链（V1.6）

`repositoryActions` 新增可选 `display` 字段声明弹窗形态：

```json
{
  "contributes": {
    "repositoryActions": [
      {
        "id": "custom-fields",
        "title": "仓库自定义信息",
        "placement": "repository-card",
        "opensPage": "fields",
        "display": "popup"
      }
    ]
  }
}
```

- `display` 仅支持 `"fullscreen"`（缺省）或 `"popup"`（非全屏小弹窗：固定宽度 `max-w-2xl`、高度 `min(72vh, 640px)`，由页面自身滚动）。
- `display` 只能用于含 `opensPage` 的动作；普通 Worker 动作带该字段会被拒绝安装。
- `popup` 面向轻量交互，**不抓取也不下发 `readme`**（`context` 为 `{ repository, language, theme, accountTag }`），省去额外 GitHub 请求与二次 `init`；其余能力桥与权限校验与全屏弹窗完全一致。

**外链能力 `shell.openExternal`**（需 `external:open` 权限）：

- 沙箱 iframe 拦截所有普通 `<a>` 导航与弹窗，`shell.openExternal` 是页面在系统浏览器打开外链的唯一通道。
- 页面桥、能力路由与宿主操作三处执行同一 URL 白名单：仅 `http:` / `https:`、必须含主机名、长度 ≤ 2048，拒绝 `javascript:` / `file:` / `data:` 与字面回环/链路本地/唯一本地目标（`localhost`、`*.localhost`、`127.0.0.0/8`、`0.0.0.0`、`169.254.0.0/16`、`::1`、`::`、`fe80::/10`、`fc00::/7` 及其 IPv4 映射形式）。该校验**不解析 DNS**（因为外链交由系统浏览器打开、宿主不代为请求）。
- Worker 动作的 `open-external` 仍沿用既有契约（仅无凭据 HTTPS），Worker 侧不注入 `shell.openExternal`。

## 多账号环境下的存储隔离

桌面端多账号切换按 Profile 隔离前端偏好（含 `pluginCustomIcons` 和 `repositoryCardActions`），但 `plugins/`、`plugin-data/` 与 `plugin-logs/` 位于应用级 `userData` 下跨账号共享。

> [!IMPORTANT]
> 凡在 `storage` 中缓存仓库指标、AI 分析或任何与当前 GitHub 身份相关数据的页面插件，务必以 `context.accountTag`（或 `network.request` 返回的 `acct`）作为键前缀或外层命名空间，并在收到新的 `plugin-page:init` 且 `accountTag` 变化时重新加载或清空视图状态（参考 `examples/plugins/repo-insights`）。

## 限额汇总

| 项目 | 上限 |
|---|---|
| Manifest / 安装包 | 256 KiB / 2000 文件 / 50 MiB（无符号链接） |
| 单次仓库列表 / 快照 | 1000 / 10000 仓库 & 20000 Release（64 MiB） |
| Action / Processor / Exporter 输出 | 1 MiB / 1 MiB / 5 MiB |
| Storage key / 单值 / 插件总配额 | 128 字符 / 64 KiB / 1 MiB |
| 日志单条 / 文件 | 4000 字符 / 1 MiB（轮转 `.log.1`） |
| Worker 调用超时 | 5 秒 |
| Release assets / body | 500 个 / 256 KiB |
| 页面并发 / 速率 / 单资源 | 8 并发 / 120 次每分钟 / 20 MiB（白名单 MIME） |
| 页面请求载荷 | 1 MiB（`clipboard.writeImage` / `downloads.saveFile` 为 10 MiB） |
| 页面网络响应 | 超时 15 秒 / 正文 4 MiB |
| 宿主下载资源 / 剪贴板文本 | 8 GiB / 200,000 字符 |
| AI system / user / 输出 | 2000 / 160000 / 65536 字符 |
| 搜索词 / 条数 / 超时 / 响应 | 200 字符 / 1–10 / 8 秒 / 256 KiB |
| 市场源数量 / 单源目录探测 | 50 个源 / 200 个子目录 |

## 官方示例

| 目录 | 覆盖能力 |
|---|---|
| [`markdown-exporter`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/markdown-exporter) | Action（卡片 + 批量）、Processor、Exporter、`storage`、`clipboard:write` |
| [`smart-release-recommender`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/smart-release-recommender) | Release processor、`hostEnvironment`、`downloads:create` |
| [`repo-info-card`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-info-card) | V1.4 弹窗动作 `opensPage`、仓库与 README 上下文、`ai.generate` 长正文、`clipboard.writeImage` / `downloads.saveFile` |
| [`repo-insights`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-insights) | V1.5 `network.request` 实时只读指标、`ai:invoke` 动态分析、`accountTag` 隔离缓存、弹窗动作 `opensPage` |
| [`repo-custom-fields`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-custom-fields) | V1.6 `display: "popup"` 紧凑弹窗、`shell.openExternal` 外链、`storage` 按仓库存字段、预览 ⇄ 编辑与拖拽排序 |

## 明确不提供

- 任意 Node / Electron / 原始 IPC 暴露
- GitHub Token、AI Key、Cookie、认证 Header
- 任意文件系统、进程、Shell 封装
- 任意网络访问（`network:<domain>` 仅限页面 Bridge 的白名单只读 GET，Worker 无任何网络 API）
- 直接读写 Zustand Store 或向主 Renderer 注入第三方 React 组件
- 静默启用、后台自动更新、自动运行安装包
- 对恶意本地 Worker 代码的安全沙箱承诺
