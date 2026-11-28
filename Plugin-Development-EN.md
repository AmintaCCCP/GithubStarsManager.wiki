# Plugin Development

[简体中文](Plugin-Development) | **English** · [Wiki Home](Home) · [Plugin Usage](Plugin-Usage-EN)

For authors of local plugins. The current API is `apiVersion: "1"` (V1.0 / V1.1 / V1.2 / V1.3 / V1.4 / V1.5 / V1.6 share this major).

Implementation references: [PR #357](https://github.com/AmintaCCCP/GithubStarsManager/pull/357) (V1–V1.3), [PR #420](https://github.com/AmintaCCCP/GithubStarsManager/pull/420) (V1.4 modal actions & page output), [PR #433](https://github.com/AmintaCCCP/GithubStarsManager/pull/433) (V1.5 page network capability & Repo Insights), [PR #575](https://github.com/AmintaCCCP/GithubStarsManager/pull/575) (V1.6 compact `popup` modal & `shell.openExternal`), [PR #577](https://github.com/AmintaCCCP/GithubStarsManager/pull/577) (custom plugin icons & card quick actions), [`docs/plugins/v1-development.md`](https://github.com/AmintaCCCP/GithubStarsManager/blob/main/docs/plugins/v1-development.md), [`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins).

## Principles

> Plugins should request capabilities, not inherit Electron privileges.

- Plugins ask for Host-defined, Host-checked capabilities rather than inheriting Electron or Node privileges.
- The Host **never** passes GitHub tokens, AI keys, WebDAV passwords, Electron APIs, raw IPC, or the Zustand store to any plugin.
- **Worker code is trusted local Node.js**: `worker_threads.Worker` isolates lifecycle, crashes, and timeouts only — it is **not a security sandbox**.
- **Page content is untrusted**: sandboxed iframe, custom `plugin-page:` protocol, strict CSP, and a validated `postMessage` bridge.
- **User-controlled Plugin Marketplace**: Users can add public GitHub repository directories as plugin sources for one-click install/update, with main-process enforcement of official `removed-plugins.json` revocations/blocks. There is still **no silent enable and no auto-update** — every install, update, and permission grant is user-initiated.

## Minimal Layout & Distribution

Worker plugin:

```text
my-plugin/
├─ manifest.json
└─ worker.js
```

A page-only plugin (or one with only `opensPage` modal actions) may omit `main`:

```text
my-plugin/
├─ manifest.json
└─ ui/
   ├─ index.html
   ├─ index.js
   └─ style.css
```

- **Local install**: **Settings → Connection & diagnostics → Plugin Management → Install local plugin**, then select the plugin directory.
- **Distributing via a GitHub plugin source**: Host one or more plugin subdirectories inside a public GitHub repository directory (e.g. `https://github.com/owner/repo/tree/main/plugins`), each containing its own `manifest.json`. Avoid git submodules, symbolic links, and Windows-reserved filenames (`CON`, `NUL`, etc.).
- **Package limits**: at most 2,000 files, 50 MiB total, no symbolic links. Entry paths must resolve inside the plugin directory; absolute paths, `..` traversal, and symlink escapes are rejected.

## Manifest

Unknown top-level fields and unknown contribution fields are rejected. `manifestVersion` must be `1` and `apiVersion` must be `"1"`.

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

### Top-Level Fields

| Field | Required | Rules |
|---|---|---|
| `manifestVersion` | yes | number `1` |
| `id` | yes | `/^[a-z0-9]+(?:[.-][a-z0-9]+)+$/` (e.g. `com.example.foo`). Immutable after install |
| `name` | yes | non-empty string |
| `version` | yes | SemVer (e.g. `0.1.0`) |
| `apiVersion` | yes | string `"1"` |
| `description` | no | non-empty string |
| `author` | no | non-empty string |
| `main` | conditional | relative path to the Worker entry inside the plugin directory. Required for plain `repositoryActions` (without `opensPage`), `repositoryProcessors`, `releaseProcessors`, or `exporters`. Page-only and `opensPage`-only plugins may omit it |
| `permissions` | yes | array of unique strings |
| `contributes` | yes | object. Must have either `main` or at least one `pages` entry |

### Contributions (`contributes`)

Contribution `id` must match `/^[a-z0-9]+(?:[._-][a-z0-9]+)*$/` and be unique within its array:

| Contribution | Fields | Notes |
|---|---|---|
| `repositoryActions` | `id`, `title`, `placement`, optional `icon`, `opensPage`, `display` | `placement` is `repository-card` or `bulk-toolbar`. `icon` picks one of 59 built-in icon keys (see below). `opensPage` names a page declared by this plugin (`repository-card` only, see V1.4). `display` selects `fullscreen` (default) or `popup` (`opensPage` only, see V1.6) |
| `repositoryProcessors` | `id`, `title` | Host API exists; **no dedicated UI yet** |
| `releaseProcessors` | `id`, `title` | Shown under “Plugin asset recommendations” |
| `exporters` | `id`, `title`, `fileExtension`, `mimeType` | `fileExtension` like `.md` (1–10 alphanumeric); `mimeType` like `text/markdown` |
| `pages` | `id`, `title`, `entry` | `entry` must be an `.html` file |

Repository contributions (actions / processors / exporters) require `repositories:read` or `privateRepositories:read`. Release processors require `releases:read`.

### Action Icons & Quick Action Pinning (`icon`)

- `repositoryActions[].icon` accepts any of the Host's **59 built-in Lucide icon keys** (e.g. `plug`, `bot`, `brain-circuit`, `sparkles`, `wand`, `zap`, `rocket`, `code`, `terminal`, `wrench`, `database`, `globe`, `file-text`, `chart`, `activity`, `tag`, `bookmark`, `external-link`, `download` — full list in [`src/plugins/pluginIcons.ts`](https://github.com/AmintaCCCP/GithubStarsManager/blob/main/src/plugins/pluginIcons.ts)).
- The Host normalizes the key (trim, lowercase, strips optional `lucide:` prefix); unknown keys fall back to `plug`.
- Users can override a plugin's icon in **Plugin Management**; precedence is **User custom icon > Manifest `action.icon` > Default `plug`**.
- Enabled `repository-card` actions automatically appear under **Settings → Application → Appearance → Repository card quick actions**, where users can pin them directly to cards and reorder them via drag-and-drop.

## Permissions

Reserved permissions may appear in the Manifest without unlocking a Host API. Users confirm the entire permission set on enable; if an update changes the permission set, the plugin is disabled until re-confirmed.

| Permission | Scope | Behavior |
|---|---|---|
| `repositories:read` | Worker + Page | Read the Host's loaded repository snapshot, **including private starred metadata**. Shows an extra notice on enable |
| `privateRepositories:read` | Worker + Page | Reserved separate filter; today covers the same private metadata as `repositories:read` and satisfies repository-contribution checks on its own |
| `releases:read` | Worker + Page | Read the Host's loaded Release / asset snapshot (download URLs omitted) |
| `storage` | Worker + Page | Isolated JSON storage per plugin |
| `clipboard:write` | Worker + Page | Lets a Worker action suggest copying text; required by page bridge `clipboard.write` / `clipboard.writeImage` (V1.4) |
| `external:open` | Worker + Page | Lets a Worker action open a credential-free HTTPS URL; required by page bridge `shell.openExternal` (V1.6, public http/https allowlist) |
| `downloads:create` | Worker + Page | Shows **Host download** on release recommendations; required by page bridge `downloads.saveFile` (V1.4). The user always confirms save location in a native dialog; plugins never see the URL or local path |
| `ai:invoke` | **Page bridge only** | Per-request confirmed call to the active AI provider. Not on Worker `context` |
| `web:search` | **Page bridge only** | Per-request confirmed query against the user's SearXNG instance. Not on Worker `context` |
| `network:<domain>` | **Page bridge only** (V1.5) | Per-host read-only GET proxy issued by the Host with the user's GitHub token; currently `api.github.com` only with an endpoint allowlist. Public hostnames only (no `localhost`). Not on Worker `context` |
| `repositories:write` | Reserved | No write API in V1 |
| `gists:read` | Reserved | No Gist query in V1 |

## Worker API

The entry uses CommonJS:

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

Lifecycle hooks may be omitted. Declaring a contribution without its matching handler fails (e.g. `PLUGIN_ACTION_HANDLER_MISSING`). Each call times out after **5 seconds** by default; a timeout or protocol error terminates the runtime and marks the plugin in error.

### `activate(context)`

`context` is frozen and contains only:

```js
{
  pluginId: 'com.example.foo',
  permissions: Object.freeze([...]),
  log: { debug, info, warning, error },
  storage?,   // only when storage is granted
  github?,    // only when repositories:read / privateRepositories:read / releases:read is granted
}
```

- **Logging**: `await context.log.info('Activated', { enabled: true })`. Common tokens, `Authorization` headers, and keys matching `authorization|api-key|token|secret|password|credential` are redacted; messages cap at 4,000 chars and log files at 1 MiB (viewable in **Diagnostic Logs → Plugins**). AI request bodies are never written to debug logs.
- **Storage (`storage` required)**: `storage.set(key, value)`, `storage.get(key)` (`null` if missing; returns deep clone), `storage.delete(key)`. Keys are 1–128 chars (no `__proto__` / `prototype` / `constructor`); 64 KiB per value, 1 MiB total per plugin; values must be JSON-serializable.
- **In-memory snapshot queries**: `github.searchRepositories(query, { limit })` (`query` 1–200 chars, `limit` 1–100 default 20; matches `full_name`, `description`, `topics`), `github.getRepository(repositoryId)`, `github.getRelease(releaseId)` (`null` if missing). Queries hit the in-memory sanitized snapshot only — no live GitHub API calls.

Workers have **no** `ai.generate`, `web.search`, `network.request`, `clipboard.*`, `downloads.*`, `shell.openExternal`, generic `fetch`, or filesystem wrapper.

## Input Shapes

The Host strips internal fields. Repository summary (no README, local notes, AI chats, visit history, or credentials):

```js
{
  id, name, full_name, description, html_url,
  stargazers_count, forks_count, language,
  created_at, updated_at, pushed_at,
  owner: { login },
  topics,          // up to 100 strings
  license
}
```

Release summary:

```js
{
  id, tag_name, name, body,   // body capped at 256 KiB
  published_at, html_url, prerelease,
  repository: { id, full_name, name },
  assets: [{
    id, name, size, download_count, content_type, created_at, updated_at
  }]                          // up to 500; no browser_download_url
}
```

`runReleaseProcessor` also receives `hostEnvironment: { os: process.platform, arch: process.arch }` (e.g. `{ os: 'darwin', arch: 'arm64' }`). A single action / processor / exporter call receives at most **1,000** repositories.

## Return Shapes

Unknown fields are rejected and results must be JSON-serializable:

- **`runAction`** (1 MiB max; no HTML or arbitrary Host commands):
  ```js
  return { type: 'text', content: '...', suggestedAction: 'copy' }; // or 'save'
  return { type: 'notice', level: 'info', message: 'Done' };        // info | warning | error
  return { type: 'open-external', url: 'https://example.com' };     // credential-free HTTPS only
  ```
- **`runProcessor`** (1 MiB max; input repo IDs only; no UI consumer yet):
  ```js
  return { repositories: [{ id: 1, summary: 'Active', tags: ['healthy'], category: 'tools' }] };
  ```
- **`runExporter`** (`content` plain text, 5 MiB max; Manifest `fileExtension` and `mimeType` win; `fileName` cannot contain path separators):
  ```js
  return { content: '# Repositories', fileName: 'stars.md' };
  ```
- **`runReleaseProcessor`** (`recommendedAssetId` must belong to the current Release, `confidence` in `[0, 1]`, `reason` ≤ 2,000 chars; Host download caps at 8 GiB):
  ```js
  return { recommendedAssetId: 123, confidence: 0.92, reason: 'Windows x64 installer' };
  ```

## Pages (V1.2)

Page-only manifests may omit `main`. After enabling, open the page from **Settings → Connection & diagnostics → Plugin Management**.

- **Protocol & assets**: Served from the page directory over `plugin-page:`. Path traversal, symlink escapes, and reading `manifest.json` or `main` are rejected. 20 MiB per resource. Allowed extensions: `.html` `.js` `.mjs` `.css` `.json` `.svg` `.png` `.jpg` `.jpeg` `.webp` `.gif` `.ico` `.woff` `.woff2`.
- **Sandbox & CSP**: iframe uses `sandbox="allow-scripts allow-same-origin"` and `referrerPolicy="no-referrer"` at origin `plugin-page://<plugin id>`. CSP is `default-src 'none'`: scripts and styles load only from that plugin origin (no `'unsafe-inline'` — use external stylesheets or Constructable Stylesheets for runtime styles; `:root` does not match inside Shadow DOM), images/fonts may also use `data:`; `connect-src 'none'`, nested frames, workers, and forms are blocked. Pre-build frameworks into local static files with relative URLs (no CDN scripts).

### `postMessage` Protocol

On load the Host sends:

```js
{ type: 'plugin-page:init', pluginId, pageId, token, context? }
```

Page request and Host response:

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

// Host responds to exact origin plugin-page://<plugin id>:
// { type: 'plugin-page:response', pluginId, pageId, requestId, token, success: true, value }
// { type: 'plugin-page:response', pluginId, pageId, requestId, token, success: false, error: { code, message } }
```

Because the Host window's origin varies (`localhost` in dev, `file://` when packaged), the page posts to `'*'` and includes `origin` in the payload. The Host validates `event.source`, `event.origin`, payload `origin`, the one-shot `token`, and an argument allowlist. Reloading the iframe rotates the token; closing the page, disabling, or uninstalling immediately aborts in-flight calls and revokes access.

Limits: **8** in-flight requests, **120** requests/minute, and **1 MiB** `args` JSON (**10 MiB** for `clipboard.writeImage` and `downloads.saveFile`).

### Page Bridge Methods

| method | Permission | args | Returns / Behavior |
|---|---|---|---|
| `repositories.search` | `repositories:read` / `privateRepositories:read` | `{ query, limit? }` (query ≤ 200, limit 1–100) | repository snapshot array |
| `repositories.get` | same | `{ repositoryId }` positive integer | repository snapshot or failure |
| `releases.get` | `releases:read` | `{ releaseId }` positive integer | release snapshot (no download URL) |
| `storage.get` / `set` / `delete` | `storage` | `{ key, value? }` | same as Worker storage |
| `ai.generate` | `ai:invoke` | `{ system, user, maxTokens? }` | V1.3: per-request confirmed AI text |
| `web.search` | `web:search` | `{ query, limit? }` | V1.3: per-request confirmed search results |
| `clipboard.write` | `clipboard:write` | `{ text }` (≤ 200,000 chars) | V1.4: writes text to system clipboard |
| `clipboard.writeImage` | `clipboard:write` | `{ dataBase64 }` (PNG, ≤ 10 MiB) | V1.4: writes image to clipboard |
| `downloads.saveFile` | `downloads:create` | `{ fileName, dataBase64 }` (≤ 10 MiB) | V1.4: native save dialog confirmation |
| `network.request` | `network:<host>` | `{ host, path, query? }` | V1.5: allowlisted read-only GET proxy |
| `shell.openExternal` | `external:open` | `{ url }` (public http/https, ≤ 2048) | V1.6: opens URL in system browser |

## Advanced Page Capabilities (V1.3)

### `ai.generate`

```js
method: 'ai.generate',
args: {
  system: 'Summarize this repository',  // ≤ 2,000 chars
  user: 'Public repository details',    // non-empty, ≤ 160,000 chars (fits full README)
  maxTokens: 500                        // optional, 1–4,000
}
// success: value is generated text (≤ 65,536 chars)
```

After checking permissions, the Host prompts with the full system/user prompt, active provider, model, and destination origin (noting any configured backend relay). Declining sends nothing; missing provider fails without fallback; closing the page aborts in-flight calls.

### `web.search`

```js
method: 'web.search',
args: { query: 'open source alternatives', limit: 5 } // query ≤ 200; limit 1–10, default 5
// success: value: [{ title, url, snippet }]
```

Requires a user-configured public HTTPS SearXNG instance with JSON output enabled. Every search confirms the query and instance URL. Rejects non-HTTPS, credentials, localhost/private networks/IPs, and redirects; 8-second timeout; 256 KiB cap; returns credential-free HTTPS URLs only.

## Modal Actions & Page Output (V1.4)

Declare `opensPage` on a `repositoryActions` entry to open a plugin page in a modal without starting a Worker:

```json
{
  "contributes": {
    "repositoryActions": [
      {
        "id": "generate-info-card",
        "title": "Generate repository info card",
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

- `opensPage` requires `placement: "repository-card"` and must match a declared page ID. Plugins with only `opensPage` actions need no `main`, and still require `repositories:read` or `privateRepositories:read`.
- **Repository context**: The Host attaches `context: { repository, readme, language, theme, accountTag }` to `plugin-page:init` (`popup` mode omits `readme`). `repository` is an allowlisted projection (base metadata plus `custom_description` and `ai_summary`). In fullscreen modals, `readme` is fetched asynchronously (`null` on failure) and re-sent with the same `token` when ready — update data without clobbering user notices. Pages opened from Settings receive no `context` and should fall back gracefully (e.g. `repositories.search`).
- **Page output methods**: `clipboard.write`, `clipboard.writeImage`, and `downloads.saveFile` are executed by main-process `hostOperations` on the page route only. The two binary methods allow **10 MiB** payloads; `downloads.saveFile` sanitizes `fileName` (strips path separators/control chars, appends `.png` if missing extension), prompts via a native save dialog, and returns only the final filename.

## Page Network Capability (V1.5)

Page plugins declaring `network:api.github.com` can proxy read-only GET requests via `network.request`. Authorization occurs once at enable time (with a dedicated confirmation notice) — no per-request prompts.

```js
method: 'network.request',
args: {
  host: 'api.github.com',
  path: '/repos/facebook/react/stats/commit_activity',
  query: { per_page: 12 } // optional: per_page / page (1–100) and state (open|closed|all)
}
// success: value: { status, body, acct }
// 202 / 204 return body: null; non-2xx normalizes to success: false (code: 'PLUGIN_NETWORK_HTTP_ERROR')
```

Enforced identically in both main process and renderer:

- **Host & path allowlist**: Currently `api.github.com` only. Bare path (no query string, fragment, credentials, whitespace, empty segments, `.` or `..`) must match `/repos/{owner}/{repo}`, `/stats/commit_activity`, `/stats/participation`, `/stats/code_frequency`, `/contributors`, `/languages`, `/releases`, `/pulls`, `/tags`, `/stargazers`, `/stargazers/history`, `/community/profile`, `/security-advisories`, or `/users/{login}`.
- **Security & limits**: GET only; Host sets fixed headers (`Authorization: Bearer` added in renderer when a Token is configured; Token never enters IPC or reaches the page; anonymous fallback is 60 calls/hour). Redirects are rejected (`redirect: 'error'`); 15s timeout; 4 MiB body cap. Plugin active state is re-checked before delivering results.
- **`202` & `acct`**: `stats/*` endpoints return `202` (`body: null`) while GitHub computes caches — prompt the user to retry. `acct` is the first 16 hex chars of SHA-256(token) (or `'anon'`), allowing safe per-account cache namespacing.

## Modal Shape & External Links (V1.6)

`repositoryActions` supports an optional `display` field for lightweight forms:

```json
{
  "contributes": {
    "repositoryActions": [
      {
        "id": "custom-fields",
        "title": "Repository custom fields",
        "placement": "repository-card",
        "opensPage": "fields",
        "display": "popup"
      }
    ]
  }
}
```

- `display` accepts `"fullscreen"` (default) or `"popup"` (compact non-fullscreen dialog: `max-w-2xl` width, `min(72vh, 640px)` height, internally scrolled by the page).
- Legal only on actions declaring `opensPage`; plain Worker actions carrying `display` are rejected at install.
- `popup` mode skips README fetching (`context` is `{ repository, language, theme, accountTag }`) to avoid extra GitHub calls and a second `init`; the capability bridge and permission checks are otherwise identical.

**External links (`shell.openExternal`, requires `external:open`)**:

- Sandboxed iframes block normal `<a>` navigation and popups, making `shell.openExternal` the only way for a page to open external URLs in the system browser.
- Validated identically in the page bridge, capability router, and host operation: `http:` / `https:` only, hostname required, length ≤ 2,048, rejecting `javascript:` / `file:` / `data:` and literal loopback/link-local/ULA hosts (`localhost`, `*.localhost`, `127.0.0.0/8`, `0.0.0.0`, `169.254.0.0/16`, `::1`, `::`, `fe80::/10`, `fc00::/7`, and their IPv4-mapped IPv6 forms). Checks the literal hostname only and **does not resolve DNS** (the system browser opens the link, not the Host).
- Worker `open-external` action results keep their existing contract (credential-free HTTPS only); `shell.openExternal` is never injected into Workers.

## Multi-Account Storage Notes

Desktop multi-account switching isolates frontend preferences per profile (including `pluginCustomIcons` and `repositoryCardActions`), while `plugins/`, `plugin-data/`, and `plugin-logs/` remain shared under app `userData`.

> [!IMPORTANT]
> Any page plugin storing per-account or private-repository data in `storage` should namespace its keys by `context.accountTag` (or `acct` from `network.request`) and re-validate or reload its view whenever a new `plugin-page:init` delivers a changed `accountTag` (see `examples/plugins/repo-insights`).

## Limits Summary

| Item | Limit |
|---|---|
| Manifest / Package | 256 KiB / 2,000 files / 50 MiB (no symlinks) |
| Repositories per call / Snapshot | 1,000 / 10,000 repos & 20,000 releases (64 MiB) |
| Action / Processor / Exporter output | 1 MiB / 1 MiB / 5 MiB |
| Storage key / Value / Per-plugin total | 128 chars / 64 KiB / 1 MiB |
| Log message / File | 4,000 chars / 1 MiB (rotates to `.log.1`) |
| Worker call timeout | 5 seconds |
| Release assets / body | 500 / 256 KiB |
| Page concurrency / Rate / Asset | 8 in flight / 120 per minute / 20 MiB (allowlisted MIME) |
| Page request payload | 1 MiB (`clipboard.writeImage` / `downloads.saveFile`: 10 MiB) |
| Page network response | 15s timeout / 4 MiB body |
| Host-download asset / Clipboard text | 8 GiB / 200,000 chars |
| AI system / user / output | 2,000 / 160,000 / 65,536 chars |
| Search query / Count / Timeout / Body | 200 chars / 1–10 / 8s / 256 KiB |
| Marketplace sources / Probed subdirs | 50 sources / 200 subdirs per source |

## Official Examples

| Directory | Covers |
|---|---|
| [`markdown-exporter`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/markdown-exporter) | Actions (card + bulk), processor, exporter, `storage`, `clipboard:write` |
| [`smart-release-recommender`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/smart-release-recommender) | Release processor, `hostEnvironment`, `downloads:create` |
| [`repo-info-card`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-info-card) | V1.4 `opensPage` modal, repository & README context, long-form `ai.generate`, `clipboard.writeImage` / `downloads.saveFile` |
| [`repo-insights`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-insights) | V1.5 `network.request` live metrics, `ai:invoke` recency analysis, `accountTag`-namespaced cache, `opensPage` modal |
| [`repo-custom-fields`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins/repo-custom-fields) | V1.6 `display: "popup"` compact modal, `shell.openExternal` external links, per-repo `storage`, preview ⇄ edit & drag reordering |

## Explicitly Not Provided

- Arbitrary Node / Electron / raw IPC exposure
- GitHub tokens, AI keys, cookies, or auth headers
- Arbitrary filesystem, process, or shell wrappers
- Arbitrary network access (`network:<domain>` is limited to allowlisted read-only GET on the page bridge; Workers have no network API)
- Direct Zustand store access or importing third-party React components into the main renderer
- Silent enabling, background auto-update, or auto-running installers
- A full security sandbox promise for malicious local Worker code
