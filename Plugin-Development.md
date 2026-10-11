# 插件开发

面向本地插件作者。当前 API 为 `apiVersion: "1"`（V1 / V1.1 / V1.2 / V1.3 / V1.4 / V1.5 同属这一 major）。用户指南见 [插件使用](Plugin-Usage)。English: [Plugin development](Plugin-Development-EN)。

对照实现：[PR #357](https://github.com/AmintaCCCP/GithubStarsManager/pull/357)（V1–V1.3）、[PR #420](https://github.com/AmintaCCCP/GithubStarsManager/pull/420)（V1.4 弹窗动作）、[PR #433](https://github.com/AmintaCCCP/GithubStarsManager/pull/433)（V1.5 页面网络能力与仓库洞察插件）、[`docs/plugins/v1-development.md`](https://github.com/AmintaCCCP/GithubStarsManager/blob/main/docs/plugins/v1-development.md)、[`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins)。

## 原则

> Plugins should request capabilities, not inherit Electron privileges.

- 插件申请宿主定义并检查过的能力，不继承 Electron / Node 权限。
- 宿主**不会**把 GitHub Token、AI Key、Electron API、原始 IPC 或 Zustand Store 传给插件。
- Worker 运行的是**受信任本地 Node.js**。`worker_threads.Worker` 只隔离生命周期、崩溃和超时，**不是安全沙箱**。插件代码仍可能直接访问本机文件、环境变量和网络。
- 页面内容视为不可信：沙箱 iframe、自定义协议、CSP、校验过的 `postMessage`。社区注册表只是信息展示，不构成商店：客户端不会自动下载、安装或停用任何插件。
- 没有插件商店、远程代码、自动更新或静默安装。

## 最小目录

Worker 插件：

```text
my-plugin/
├─ manifest.json
└─ worker.js
```

页面插件可以没有 `main`：

```text
my-plugin/
├─ manifest.json
└─ ui/
   ├─ index.html
   ├─ index.js
   └─ style.css
```

从 **设置 → 插件 → 安装本地插件** 选择该目录。安装后默认禁用，用户确认 Manifest 中列出的全部权限后才会启动。

安装包限制：最多 2000 个文件、合计 50 MiB、禁止符号链接。入口路径必须落在插件目录内；绝对路径、`..` 穿越和符号链接逃逸会被拒绝。

## Manifest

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

### 字段

| 字段 | 必填 | 规则 |
|---|---|---|
| `manifestVersion` | 是 | 数字 `1` |
| `id` | 是 | `/^[a-z0-9]+(?:[.-][a-z0-9]+)+$/`，例如 `com.example.foo`。安装后不可改 |
| `name` | 是 | 非空字符串 |
| `version` | 是 | SemVer，例如 `0.1.0` |
| `apiVersion` | 是 | 字符串 `"1"` |
| `description` | 否 | 非空字符串 |
| `author` | 否 | 非空字符串 |
| `main` | 条件 | 相对路径，指向插件目录内的 Worker 入口。有普通 `repositoryActions`（不含 `opensPage`）、`repositoryProcessors`、`releaseProcessors` 或 `exporters` 时必填。纯页面插件、以及只含 `opensPage` 弹窗动作的插件可省略 |
| `permissions` | 是 | 字符串数组，不能重复 |
| `contributes` | 是 | 对象。必须至少有 `main` 或一个 `pages` 项 |

贡献点 `id`：`/^[a-z0-9]+(?:[._-][a-z0-9]+)*$/`，同一数组内唯一。

| 贡献 | 字段 | 备注 |
|---|---|---|
| `repositoryActions` | `id`, `title`, `placement`，可选 `icon`、`opensPage` | `placement` 只能是 `repository-card` 或 `bulk-toolbar`。`opensPage` 指向本插件已声明的页面 id，点击后在弹窗中打开该页面而不启动 Worker（见 V1.4） |
| `repositoryProcessors` | `id`, `title` | Host API 已实现，**当前没有独立 UI** |
| `releaseProcessors` | `id`, `title` | 出现在 Release「插件资产推荐」 |
| `exporters` | `id`, `title`, `fileExtension`, `mimeType` | `fileExtension` 形如 `.md`（1–10 位字母数字）；`mimeType` 形如 `text/markdown` |
| `pages` | `id`, `title`, `entry` | `entry` 必须是 `.html` 文件 |

仓库类贡献（actions / processors / exporters）需要 `repositories:read` 或 `privateRepositories:read`。Release 处理器需要 `releases:read`。

## 权限

未实现的项可以写进 Manifest，但不会提供对应 Host API。启用时用户必须一次性确认 Manifest 中的全部权限；之后权限集合变化会要求重新确认。

| 权限 | 行为 |
|---|---|
| `repositories:read` | 读取宿主已加载的仓库快照，**包含私有收藏元数据**。启用时设置页会单独提示 |
| `privateRepositories:read` | 预留独立过滤。当前与 `repositories:read` 一样覆盖私有仓库，也可单独满足仓库贡献的权限校验 |
| `releases:read` | 读取宿主已加载的 Release / Asset 快照（公开字段不含下载 URL） |
| `storage` | 按插件隔离的 JSON 存储 |
| `clipboard:write` | 允许 Action 建议复制文本；页面 Bridge 的 `clipboard.write` / `clipboard.writeImage`（V1.4）也需要它 |
| `external:open` | 允许 Action 打开无凭据的 HTTPS URL |
| `downloads:create` | 推荐结果上显示「宿主下载」；页面 Bridge 的 `downloads.saveFile`（V1.4）也需要它。用户始终在原生对话框确认保存位置，插件拿不到 URL 和本地路径 |
| `ai:invoke` | **仅页面 Bridge**：逐次确认后调用当前 AI Provider。Worker `context` 没有该方法 |
| `web:search` | **仅页面 Bridge**：逐次确认后查询用户配置的 SearXNG。Worker `context` 没有该方法 |
| `repositories:write` | 预留，V1 不提供写入仓库的 Host API |
| `gists:read` | 预留，V1 不提供 Gist 查询 |
| `network:<domain>` | **仅页面 Bridge**（V1.5）：按主机授权的只读 GET 代理，宿主用用户的 GitHub Token 发起请求；当前仅支持 `api.github.com`，端点受白名单限制（见「页面网络能力（V1.5）」）。域名须为公网主机名，不能是 `localhost`。Worker `context` 没有该方法 |

## Worker API

入口使用 CommonJS：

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

缺省的生命周期方法可以省略。声明了对应贡献却没导出处理函数会失败（例如 `PLUGIN_ACTION_HANDLER_MISSING`）。

单次调用默认 **5 秒**超时；超时或协议错误会终止该插件运行时，状态变为错误。

### `activate(context)`

`context` 被冻结，只包含：

```js
{
  pluginId: 'com.example.foo',
  permissions: Object.freeze([...]),
  log: { debug, info, warning, error },
  storage?,   // 仅当获批 storage
  github?,    // 仅当获批 repositories:read / privateRepositories:read / releases:read
}
```

日志：

```js
await context.log.info('Activated', { enabled: true });
```

常见 Token、`Authorization` Header、以及 key 名匹配 `authorization|api-key|token|secret|password|credential` 的字段会被脱敏。单条消息最长 4000 字符，日志文件上限 1 MiB。不要主动记录隐私数据。插件 AI 请求正文不会写入调试日志。

存储（需 `storage`）：

```js
await context.storage.set('settings', { enabled: true });
const settings = await context.storage.get('settings'); // 没有则为 null
await context.storage.delete('settings');
```

- key：1–128 字符，不能是 `__proto__` / `prototype` / `constructor`
- 单值上限 64 KiB，每个插件合计 1 MiB
- 值必须 JSON 可序列化；`get` 返回深拷贝

GitHub 查询只打宿主内存中的脱敏快照，**不会发起实时 GitHub API**：

```js
const matches = await context.github.searchRepositories('electron', { limit: 20 });
const repository = await context.github.getRepository(repositoryId);
const release = await context.github.getRelease(releaseId);
```

- `searchRepositories(query, { limit })`：`query` 1–200 字符；`limit` 1–100，默认 20。匹配 `full_name`、`description`、`topics`
- `getRepository` / `getRelease`：找不到返回 `null`
- `repositories:read` 或 `privateRepositories:read` 才有仓库方法；`releases:read` 才有 `getRelease`

Worker **没有** `ai.generate`、`web.search`、`clipboard.*` / `downloads.*` 输出方法、任意 `fetch`、文件系统或下载 API。

## 传入的数据结构

宿主会裁剪字段。仓库摘要：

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

不含 README、本地备注、AI 对话、访问历史、用户身份或任何凭据。`repositories:read` 仍可能包含私有仓库的上述元数据。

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

`runReleaseProcessor` 额外收到：

```js
hostEnvironment: { os: process.platform, arch: process.arch }
```

例如 `{ os: 'darwin', arch: 'arm64' }` 或 `{ os: 'win32', arch: 'x64' }`。

单次 Action / Processor / Exporter 最多 **1000** 个仓库。

## 返回结构

未知字段会被拒绝。结果必须 JSON 可序列化。

### `runAction`

```js
return { type: 'text', content: '...', suggestedAction: 'copy' }; // 或 'save'
return { type: 'notice', level: 'info', message: 'Done' };        // info | warning | error
return { type: 'open-external', url: 'https://example.com' };
```

- `copy` 需要 `clipboard:write`
- `open-external` 需要 `external:open`，且只接受无凭据的 HTTPS URL
- 不能返回 HTML 或任意宿主命令
- 结果上限 1 MiB

### `runProcessor`

只能引用本次输入中已有的仓库 ID：

```js
return {
  repositories: [
    { id: 1, summary: 'Active', tags: ['healthy'], category: 'tools' }
  ]
};
```

`summary` / `tags` / `category` 均为可选。`tags` 最多 100 个字符串。结果上限 1 MiB。当前没有独立 UI 消费这些结果。

### `runExporter`

```js
return { content: '# Repositories', fileName: 'stars.md' };
```

- `content` 纯文本，上限 5 MiB
- `fileName` 可选，不能含路径分隔符。扩展名由 Manifest 的 `fileExtension` 决定；若返回名没有该后缀，宿主会补上
- MIME 类型来自 Manifest，不来自返回值

### `runReleaseProcessor`

```js
return {
  recommendedAssetId: 123,
  confidence: 0.92,
  reason: 'Windows x64 installer'
};
```

- `recommendedAssetId` 必须属于当前 Release
- `confidence` 在 `[0, 1]`
- `reason` 非空，最长 2000 字符
- 只有获批 `downloads:create` 才显示「宿主下载」。下载由宿主走 GitHub HTTPS URL，资源上限 8 GiB，插件看不到 URL

## 页面贡献（V1.2）

页面型 Manifest 可省略 `main`。启用后在 **设置 → 插件** 点「打开页面」。

宿主通过 `plugin-page:` 协议读取页面目录内的 HTML / JS / CSS / 图片。禁止路径穿越和越过页面目录的符号链接。不能读取 `manifest.json` 或 `main` 入口。单资源上限 20 MiB。允许的扩展名：`.html` `.js` `.mjs` `.css` `.json` `.svg` `.png` `.jpg` `.jpeg` `.webp` `.gif` `.ico` `.woff` `.woff2`。

iframe：`sandbox="allow-scripts allow-same-origin"`，`referrerPolicy="no-referrer"`。`allow-same-origin` 让页面保持 `plugin-page://<插件 id>` 这个精确来源，宿主据此拒绝被导航替换的文档；页面与宿主仍是不同源，读不到宿主数据。CSP 为 `default-src 'none'`：script / style 只允许该插件 origin（不含 `unsafe-inline`，动态插入的 `<style>` 元素会被静默拦截，需要运行时样式时改用外链样式表或 Constructable Stylesheet），图片 / 字体额外允许 `data:`；联网（`connect-src 'none'`）、嵌套页面、Worker、表单一律拒绝。

React / Vue 等应预构建成静态文件，使用相对路径，不要引入 CDN 运行时代码。

### `postMessage` 协议

加载时宿主发送：

```js
{ type: 'plugin-page:init', pluginId, pageId, token, context? }  // context 仅 V1.4 弹窗动作下发，见下文
```

页面请求：

```js
window.parent.postMessage({
  type: 'plugin-page:request',
  pluginId: 'com.example.repo-insights',
  pageId: 'dashboard',
  requestId: 'request_1',          // /^[a-zA-Z0-9_-]{1,64}$/
  token,
  origin: 'plugin-page://com.example.repo-insights',
  method: 'repositories.search',
  args: { query: 'react', limit: 20 },
}, '*');
```

响应：

```js
{ type: 'plugin-page:response', pluginId, pageId, requestId, token, success: true, value }
{ type: 'plugin-page:response', pluginId, pageId, requestId, token, success: false, error: { code, message } }
```

宿主窗口的来源不固定（开发时是 `localhost`，打包后是 `file://`），页面发往宿主只能用 `'*'`，因此消息里必须带上 `origin` 字段。宿主校验 `event.source`、`event.origin === 'plugin-page://<插件 id>'`、消息内 `origin` 字段一致、pluginId、pageId、一次性 token 和字段白名单；宿主发往页面的消息使用该精确来源。关闭页面、停用或卸载后，资源和能力调用立即失效。iframe 重新 load 会换新 token。

限流：同时最多 8 个未完成请求；每分钟最多 120 次；`args` JSON 上限 1 MiB（V1.4 的 `clipboard.writeImage` / `downloads.saveFile` 放宽到 10 MiB）。

### 页面方法

每次请求都在主进程重查插件状态、页面声明、参数和 Manifest 权限。返回的是脱敏内存快照，不是实时 GitHub。最后三行是 V1.4 新增的系统输出操作，由宿主主进程执行，只在页面路由可用（Worker 侧不可用）。

| method | 权限 | args | 返回 |
|---|---|---|---|
| `repositories.search` | `repositories:read` 或 `privateRepositories:read` | `{ query, limit? }` query ≤ 200，limit 1–100 | 仓库数组 |
| `repositories.get` | 同上 | `{ repositoryId }` 正整数 | 仓库或失败 |
| `releases.get` | `releases:read` | `{ releaseId }` 正整数 | Release（无下载 URL） |
| `storage.get` / `set` / `delete` | `storage` | `{ key, value? }` | 与 Worker storage 相同 |
| `ai.generate` | `ai:invoke` | `{ system, user, maxTokens? }` | 见下一节 |
| `web.search` | `web:search` | `{ query, limit? }` | 见下一节 |
| `network.request` | `network:<host>` | `{ host, path, query? }` | 见「页面网络能力（V1.5）」 |
| `clipboard.write` | `clipboard:write` | `{ text }`，≤ 200,000 字符 | 写入系统剪贴板 |
| `clipboard.writeImage` | `clipboard:write` | `{ dataBase64 }`（PNG） | 解码后写入剪贴板图像 |
| `downloads.saveFile` | `downloads:create` | `{ fileName, dataBase64 }` | 原生保存对话框确认后写入，详见 V1.4 |

完整示例：[`examples/plugins/repo-insights`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-insights)。

## 页面高级能力（V1.3）

`ai:invoke` 和 `web:search` **只**通过页面 Bridge 提供。声明这些权限不会给 Worker `context` 增加方法。

### `ai.generate`

```js
method: 'ai.generate',
args: {
  system: 'Summarize this repository',  // 字符串，≤ 2000
  user: 'Public repository details',    // 非空，≤ 160000
  maxTokens: 500                        // 可选，1–4000
}
// 成功：value 为生成文本，≤ 65536 字符
```

正文 160000 字符的预算（UTF-8 约 480 KB）用于把仓库 README 全文原样放进提示词，见 `examples/plugins/repo-info-card`。宿主先检查权限，再弹出完整 system / user 文本、当前 Provider 名称、模型和目标 origin，说明可能经已配置的后端代理转发。用户拒绝则不会外发。未配置 Provider 时失败，不会自动换服务。关闭页面会中止进行中的请求。

### `web.search`

```js
method: 'web.search',
args: { query: 'open source alternatives', limit: 5 }  // query ≤ 200；limit 1–10，默认 5
// 成功：value: [{ title, url, snippet }]
```

用户必须在设置里配置 SearXNG HTTPS 实例。每次搜索确认完整搜索词和实例地址。宿主拒绝非 HTTPS、带凭据、localhost / 内网 / IP；不跟随重定向；超时 8 秒；响应上限 256 KiB。只返回 HTTPS、无凭据的结果 URL。

## 弹窗动作与页面输出（V1.4）

`repositoryActions` 新增 `opensPage`：动作指向本插件已声明的一个页面。用户在仓库卡片 `… → 插件操作` 中点击该动作时，宿主不启动 Worker，而是把页面装进弹窗（沙箱 iframe，能力桥与 V1.2 / V1.3 完全一致）。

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

约束：

- `opensPage` 只允许 `placement: "repository-card"`，且必须指向本插件 `contributes.pages` 中已声明的页面 id，引用不存在的页面会被拒绝安装
- 只含 `opensPage` 动作的插件不需要 `main`，不会启动 Node Worker；与普通动作混用时仍必须提供 `main`
- 仓库贡献的权限要求不变：仍需 `repositories:read` 或 `privateRepositories:read`

### 弹窗仓库上下文

宿主打开弹窗时，在 `plugin-page:init` 中一次性附带 `context`：

```js
{
  type: 'plugin-page:init', pluginId, pageId, token,
  context: { repository: { /* 见下 */ }, readme: '…或 null', language: 'zh', theme: 'dark' }
}
```

`repository` 按宿主白名单投影：`id`、`name`、`full_name`、`description`、`html_url`、`stargazers_count`、`forks_count`、`language`、`created_at`、`updated_at`、`pushed_at`、`owner.login`、`topics`、`license`、`archived`、`disabled`、`fork`、`is_template`、`open_issues_count`、`default_branch`，另加卡片需要的 `custom_description` 与 `ai_summary`；不含分析错误、索引时间戳、头像地址等宿主内部字段。

`context` 由宿主主动下发，不经过能力桥、不受逐次确认约束；页面访问宿主能力仍只能走受权限约束的桥方法。README 由宿主在打开弹窗时异步抓取，失败为 `null`，插件必须能只依赖元数据工作；README 到位后宿主用同一 token 补发一次 init，页面应只更新数据、不覆盖用户已看到的状态提示。`language` 与 `theme` 跟随宿主界面（界面语言与深浅色主题），页面应据此本地化文案并切换深浅色；从设置页打开的入口没有上下文，页面需退回默认或系统偏好。`context` 还会带上 `accountTag`（当前 GitHub 身份标签，切换账号后宿主会补发 init），供页面在绘制任何本地缓存之前完成账号校验。

### 页面输出方法

`clipboard.write`、`clipboard.writeImage`、`downloads.saveFile` 由宿主注入 `hostOperations` 执行，只存在于页面路由；Worker 侧的能力路由不注入，因此 Worker 无法调用剪贴板与保存文件。

- `clipboard.write`：文本上限 200,000 字符
- `clipboard.writeImage`：base64 PNG，解码后写入系统剪贴板
- `downloads.saveFile`：建议文件名经清理（去路径分隔符与控制字符、缺扩展名补 `.png`），在原生保存对话框中由用户确认位置（开启覆盖确认）后写入；宿主把最终文件名返回给页面，不写剪贴板，插件拿不到保存路径

这两个二进制方法的 `args` 载荷预算放宽到 **10 MiB**（约 7.5 MiB 原始字节），渲染端与主进程一致，避免 @2x 截图在进 IPC 前被 1 MiB 通用上限拒绝；其余方法仍为 1 MiB。`fileName` 不允许路径分隔符或前导点。

完整可安装示例：[`examples/plugins/repo-info-card`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-info-card)——弹窗内选风格、画幅与语言，调用用户配置的 AI（逐次确认）按内置版式生成仓库信息卡 HTML，净化后渲染进 shadow DOM，支持复制单文件 HTML、复制截图、保存 PNG；从设置页打开时通过 `repositories.search` 兜底选择仓库。

## 页面网络能力（V1.5）

页面型插件可声明 `network:<domain>` 权限（如 `network:api.github.com`），通过页面 Bridge 的 `network.request` 让宿主代理只读 GET 请求。授权在启用确认时一次完成（确认框会附加说明：请求经宿主代理、使用用户的 GitHub Token，仅限白名单端点），不逐次弹窗。

```js
// 每次请求均按 V1.2 的消息格式发送，method / args 换为：
method: 'network.request',
args: {
  host: 'api.github.com',
  path: '/repos/facebook/react/stats/commit_activity',
  query: { per_page: 12 }            // 可选；仅允许 per_page / page（1–100 整数）
                                     // 与 pulls 的 state（open / closed / all）
},
// 成功：value: { status, body, acct }
// 202 / 204 时 body 为 null；HTTP 非 2xx 归一为 success:false
// （code: 'PLUGIN_NETWORK_HTTP_ERROR'）
```

约束与校验（主进程与渲染端双侧同闸门）：

- `host` 当前仅接受 `api.github.com`；`path` 必须是纯路径（无查询串、片段、凭据、空白），且匹配只读指标端点白名单：`/repos/{owner}/{repo}`、`/stats/commit_activity`、`/stats/participation`、`/stats/code_frequency`、`/contributors`、`/languages`、`/releases`、`/pulls`、`/tags`、`/stargazers`、`/stargazers/history`、`/community/profile`、`/security-advisories` 与所有者资料 `/users/{login}`
- 仅 GET；请求头由宿主固定（`Accept: application/vnd.github+json`、`X-GitHub-Api-Version`、有 Token 时附 `Authorization: Bearer`）；未配置 Token 时匿名请求（受 GitHub 60 次/小时限额约束）
- 拒绝一切重定向（`redirect: 'error'`），防止跳转绕过路径白名单；`'.'` / `'..'` 路径段与空段直接拒绝
- 响应超时 15 秒、正文上限 4 MiB；页面 Bridge 的并发与频率限制同样适用
- Token 不进 IPC 参数与日志；返回的 `acct` 是当前 GitHub 身份的稳定标签（Token 的 SHA-256 前 16 位十六进制，匿名请求为 `anon`），页面可据此给本地缓存按账号命名空间，但拿不到 Token 本身
- 回传前宿主会二次复核插件状态：插件在请求期间被停用 / 卸载时，结果不再交给页面
- Worker 侧不提供该方法（`network` 能力在 Worker 路由中只做授权检查）

`stats/*` 类端点在 GitHub 首次生成缓存时会返回 202（`body: null`），页面应按「统计生成中」处理并可稍后重试。

完整可安装示例：[`examples/plugins/repo-insights`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-insights)——仓库洞察看板：健康度评分、提交活动、代码变更、贡献者、语言、发布节奏、社区健康、安全公告、星标趋势与 AI 近期动态；图表使用随插件打包的本地 Chart.js，数据集按 TTL 缓存于插件存储。

## 限额汇总

| 项目 | 上限 |
|---|---|
| Manifest | 256 KiB |
| 安装包 | 2000 文件 / 50 MiB，无符号链接 |
| 单次仓库列表 | 1000 |
| Action / Processor 结果 | 1 MiB |
| Exporter 文本 | 5 MiB |
| Storage 单值 / 合计 | 64 KiB / 1 MiB |
| Storage key | 128 字符 |
| 日志文件 | 1 MiB（轮转到 `.log.1`） |
| Worker 调用超时 | 5 秒 |
| Release assets / body | 500 个 / 256 KiB |
| 快照仓库 / Release | 10000 / 20000，合计 64 MiB |
| 页面并发 / 速率 | 8 个进行中 / 120 次每分钟 |
| 页面资源 | 20 MiB，白名单 MIME |
| 页面请求载荷 | 1 MiB（`clipboard.writeImage` / `downloads.saveFile` 为 10 MiB） |
| 页面网络响应 | 超时 15 秒 / 正文 4 MiB |
| 宿主下载资源 | 8 GiB |
| 剪贴板文本 | 200,000 字符 |
| AI system / user / 输出 | 2000 / 160000 / 65536 字符 |
| 搜索词 / 条数 | 200 字符 / 1–10 |

## 官方示例

| 目录 | 覆盖 |
|---|---|
| [`markdown-exporter`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/markdown-exporter) | Action（卡片 + 批量）、Processor、Exporter、storage、clipboard |
| [`smart-release-recommender`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/smart-release-recommender) | Release processor、`hostEnvironment`、`downloads:create` |
| [`repo-info-card`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-info-card) | V1.4 弹窗动作 `opensPage`、init 仓库上下文与 README、`ai.generate` 长正文、`clipboard.writeImage` / `downloads.saveFile` |
| [`repo-insights`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-insights) | V1.5 `network.request` 只读指标拉取、`ai:invoke` 动态分析、storage 数据集缓存、弹窗动作 `opensPage` |

## 明确不提供

- 任意 Node / Electron / 原始 IPC
- GitHub Token、AI Key、Cookie、认证 Header
- 任意文件系统、进程、Shell
- 任意网络；`network:<domain>` 仅限页面 Bridge 的白名单只读 GET（V1.5），Worker 无任何网络 API
- 直接读写 Zustand Store
- 把第三方 React 组件 import 进主 Renderer
- 远程插件商店、自动更新、静默安装
- 自动运行安装包
- 对恶意本地 Worker 代码的完整安全沙箱承诺
