# Plugin Usage

[简体中文](Plugin-Usage) | **English** · [Wiki Home](Home) · [Plugin Development](Plugin-Development-EN)

> [!NOTE]
> The plugin system is available **only in the Electron desktop app**. Pure browser mode and the Docker frontend image do not include the plugin manager.

## Safety First

- **Worker plugins are not a sandbox**: Local plugins with `worker.js` / `main` run with full Node.js access. `worker_threads.Worker` isolates crashes and timeouts only — it **cannot prevent malicious code from reading local files, environment variables, or opening its own network connections**. Install and enable only code you have reviewed and trust.
- **Page plugins run in a restricted iframe**: Page-only plugins (no `main`) cannot access the Host DOM, GitHub tokens, AI keys, or Electron APIs. Every Host interaction goes through a permission-checked capability bridge.
- **Explicit permission review**: Enabling lists every permission declared in the Manifest. `repositories:read` / `privateRepositories:read` warn that access includes metadata of **private starred repositories**; `network:` permissions display a dedicated notice explaining that the page reaches allowlisted read-only endpoints through the Host proxy using your GitHub token.
- **No credential leakage**: The Host never passes your GitHub token, AI keys, or WebDAV passwords to any plugin.

## Open Plugin Management

1. Launch the Electron desktop app.
2. Go to **Settings → Connection & diagnostics → Plugin Management**.
3. If you see “The plugin system is currently available only in the Electron desktop app”, you are running in a web browser instead of the desktop client.

Plugin files live under the app's user-data directory:

| OS | Plugin Directory |
|---|---|
| macOS | `~/Library/Application Support/GitHub Stars Manager/plugins/` |
| Windows | `%APPDATA%\GitHub Stars Manager\plugins\` |
| Linux | `~/.config/GitHub Stars Manager/plugins/` |

Sibling paths include `plugin-data/` (isolated plugin storage), `plugin-logs/` (sanitized logs — also viewable under **Settings → Connection & diagnostics → Diagnostic Logs** with the **Plugins** filter), `plugins-marketplace.json` (configured plugin sources), and `plugin-staging/` (temporary download staging). Avoid editing these files manually unless debugging.

## Install & Update via Plugin Marketplace (Recommended)

In **Settings → Connection & diagnostics → Plugin Management**, the **Community plugin registry** card summarizes your configured sources, discovered plugins, and available updates. Click **Browse plugins** to open the fullscreen Plugin Marketplace dialog.

### Browse & Search

- **Default seed source**: On first run, the app pre-configures the official examples directory (`examples/plugins` in this repo) so you can browse and install all 5 official examples immediately. If you manually remove all sources, the default source is not re-added.
- **Grouped by source & searchable**: Plugins are grouped per source (deduplicated across sources by plugin ID, keeping the first occurrence) and filterable by name, ID, or description. Each row shows the version, summary, and declared permission badges.
- **On-demand refresh**: Pending sources are fetched on first open; cached sources display immediately to conserve GitHub's anonymous API quota. Use **Refresh** (globally or per source) to pull the latest directory listing.

### One-Click Install, Update & Lifecycle Controls

- **One-click Install**: Clicking **Install** resolves the source branch to an immutable 40-character commit SHA, verifies package identity and limits, and installs the plugin in **Disabled** state. Flip the switch and review permissions to enable it.
- **One-click Update**: Installed plugins with a newer version display an **Update available** badge and an **Update** button. Updates perform an atomic directory swap (with automatic rollback on failure) while keeping plugin data:
  - If the plugin was enabled and its **permissions did not change**, it stays enabled automatically;
  - If **permissions changed**, it is disabled so you can review and re-confirm before enabling.
- **Inline controls**: Toggle enable/disable or uninstall installed plugins directly from the Marketplace dialog.

### Manage Custom External GitHub Sources

Click **Manage sources** in the Marketplace header to add, edit, or remove custom GitHub sources (up to **50** sources):

- Accepts public GitHub repository directory HTTPS URLs, e.g. `https://github.com/owner/repo/tree/main/plugins` (or a repository root / omitted ref for the default branch).
- On save, the client scans subdirectories (up to 200 per source) and lists every subdirectory containing a valid `manifest.json`.
- Removing a source does not affect plugins already installed locally.

> [!WARNING]
> **Trust notice**: Adding a third-party GitHub source does not imply an official security audit. Marketplace installs go through the exact same Manifest validation and explicit permission-confirmation flow as local directory installs.

### Official Revocation & Block Enforcement

Both the Marketplace UI and the main process check the official [`registry/removed-plugins.json`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/registry) feed:

- **Install / update blocked**: Versions marked **Revoked** or **Blocked** cannot be installed or updated.
- **Installed revocation alerts**: If an installed version is `revoke`d, it displays a red **Revoked** badge, the reason, and a **Disable now** button. Even if the plugin was removed from its source or the source was deleted, a dedicated **Revoked installed plugins** section at the bottom of the dialog still alerts you to disable it.

## Install from a Local Directory

Ideal for local development or offline plugin packages:

1. In **Settings → Connection & diagnostics → Plugin Management**, click **Install local plugin** under **Local plugins**.
2. Choose the directory containing `manifest.json`.
3. The plugin appears in the list as **Disabled**.

The Host copies the directory and rejects: symbolic links, more than 2,000 files or 50 MiB total, invalid or oversized `manifest.json` (> 256 KiB), entry paths escaping the plugin directory, or duplicate plugin IDs.

## Enable & Confirm Permissions

1. Toggle the switch on the plugin card.
2. Review the safety notice and every requested permission (including private repository metadata and network proxy notices where applicable).
3. Click **Confirm and enable**. Status changes to **Active**.

If a plugin's Manifest permissions change relative to your last grant, it will not run until you confirm the updated set. Disabling stops the Worker and closes any open plugin page.

## Custom Icons & Draggable Card Quick Actions

### Customize Plugin Icons

Click **Customize icon** on any installed plugin in **Plugin Management** to search and pick from **59 built-in icons** (localized across all 10 UI languages), or click **Restore default icon** to revert. Resolution precedence is: **User custom icon > Manifest `action.icon` > Default Plug icon**.

### Pin & Reorder Plugin Actions on Repository Cards

1. Go to **Settings → Application → Appearance → Repository card quick actions**.
2. Enabled `repository-card` plugin actions appear alongside built-in card actions (Analyze, Ask, Subscribe, Edit, Releases, DeepWiki, GitHub).
3. Toggle an action on to pin it directly onto every repository card (hidden actions remain available under the card's `…` More actions menu).
4. Hold the **drag handle** to drag and reorder actions freely (or use the Up/Down buttons and Reset button). Custom slot positions for disabled plugins are preserved until re-enabled.

## Where Plugins Appear

Only contributions from plugins that are **enabled and Active** appear in the UI:

| Contribution | Where it appears | Behavior |
|---|---|---|
| `repository-card` actions | Repository card quick action bar (when pinned) or the card's `…` → **Plugin actions** menu | Runs on the current repository. Actions with `opensPage` open a fullscreen or compact popup modal (V1.6 `display: "popup"`) with repository context and no Worker |
| `bulk-toolbar` actions | Bulk toolbar plugin menu after multi-select | Runs on the selected repositories |
| `exporters` | Bulk toolbar plugin menu | Generates a plain-text file and triggers a download |
| Release processors | “Plugin asset recommendations” on a Release | Click **Analyze** for a recommendation; **Host download** appears when `downloads:create` is granted |
| `pages` | **Open page: …** button on the plugin card in **Plugin Management** | Opens in a sandboxed iframe inside Settings; modal actions open the same pages with repository context |

> `repositoryProcessors` are implemented in the Host API, with no dedicated UI trigger yet.

### Action Results & Host Downloads

- **Worker repository actions**: Plugins cannot mutate Host UI directly; they return an intent executed by the Host — copy to clipboard (`clipboard:write`), save as text file, open a credential-free HTTPS URL (`external:open`), or show a notice.
- **Release recommendations & Host download**: Open a Release → click **Analyze** under “Plugin asset recommendations” → review file name, reason, and confidence → click **Host download** and confirm source, file name, and path in the native save dialog. The plugin never sees the download URL or local path and cannot auto-install files.

## Plugin Web Search (SearXNG)

Page plugins declaring `web:search` can request web searches. This feature is **off by default** with no bundled public instance:

1. At the top of **Settings → Connection & diagnostics → Plugin Management**, enter a trusted public **HTTPS** SearXNG instance URL with JSON output enabled (e.g. `https://search.example.com`).
2. Click **Save search service** (save an empty value to disable).
3. Every query displays a confirmation dialog showing the instance URL and full query string. Declining sends nothing. Never include private repo details, notes, or secrets in queries.

## Plugin Page Network Access (`network:` Permissions)

Page plugins declaring `network:api.github.com` can issue **read-only GET** requests through the Host proxy to allowlisted GitHub endpoints (repository metadata, commit/participation/code-frequency stats, contributors, languages, releases, PRs, tags, stargazers, community profile, security advisories, and user profiles):

- Authenticated using your GitHub Token (anonymous fallback is capped by GitHub at 60 calls/hour). The Token never reaches the plugin page — only the response and an anonymized account tag do.
- Granted once at enable time (with a dedicated confirmation notice) rather than per request.
- Redirects are rejected; responses time out at 15 seconds and cap at 4 MiB. First-time `stats/*` calls may return `202` while GitHub computes statistics — retry shortly.

## Multi-Account Notes

When using multi-account switching on desktop:

- **Isolated per account profile**: Starred repositories, AI configs, and frontend preferences — including **custom plugin icons** and **repository card quick action order** — are isolated per profile. Account-aware page plugins (such as `repo-insights`) also namespace local caches by the Host-provided account tag and refresh on account switch.
- **Shared at the app level**: Installed plugin code (`plugins/`), Marketplace source lists (`plugins-marketplace.json`), and underlying `plugin-data/` directories live under app `userData`, so you do not need to reinstall plugins per account.

## Uninstall

Click the delete icon on the plugin card (or in the Marketplace) and choose:

| Option | Effect |
|---|---|
| **Uninstall, keep data** | Deletes the plugin install directory; keeps `plugin-data/` storage and logs |
| **Uninstall and delete data** | Deletes the install directory along with that plugin's isolated storage and logs |

## Official Examples

All 5 official examples live in [`examples/plugins/`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/examples/plugins) and are pre-loaded in the default Plugin Marketplace source:

| Plugin | Kind | Purpose | Where it appears |
|---|---|---|---|
| `markdown-exporter` | Worker | Copy / batch export stars as Markdown | Repository card actions & bulk toolbar |
| `smart-release-recommender` | Worker | Recommend a Release asset for your OS/CPU architecture with Host download | “Plugin asset recommendations” on a Release |
| `repo-info-card` | Page (V1.4 fullscreen modal) | Use your configured AI to generate a shareable HTML/PNG info card from metadata & README | Repository card “Generate repository info card” / Plugin Management |
| `repo-insights` | Page (V1.5 fullscreen modal) | Live GitHub metrics dashboard: health score, commit activity, code churn, contributors, languages, release cadence, community health, security advisories, star trends & optional AI recency analysis | Repository card “Repo insights” / Plugin Management |
| `repo-custom-fields` | Page (V1.6 compact popup) | Attach per-repo single-line text, Markdown/code notes & clickable links with preview ⇄ edit views and drag reordering | Repository card “Repository custom fields” (popup) / Plugin Management |

## Troubleshooting

| Symptom | What to do |
|---|---|
| Settings says desktop-only | Use the Electron desktop client from [Releases](https://github.com/AmintaCCCP/GithubStarsManager/releases) |
| Marketplace refresh fails (rate limit / timeout) | Anonymous GitHub API requests are rate-limited; retry later or check network/proxy settings |
| Marketplace blocks install / update as Revoked or Blocked | That version is listed in official [`removed-plugins.json`](https://github.com/AmintaCCCP/GithubStarsManager/tree/main/registry); click **Disable now** if an installed version is revoked |
| Local install fails | Verify valid `manifest.json`, no symlinks, package ≤ 2,000 files / 50 MiB, and plugin ID not already installed |
| “Invalid plugins” section at the bottom | Manifest or entry validation failed; the row shows the error code and reason |
| Status shows **Error** | Check `lastError` on the card (or **Diagnostic Logs → Plugins**). Common causes: Worker crash, 5s call timeout, or changed permissions |
| Page search returns nothing | Sync stars first; `repositories.search` queries the in-memory sanitized snapshot, not live GitHub |
| AI or web search fails | Configure and activate an AI provider in Settings (every call requires confirmation); for SearXNG, verify public HTTPS + JSON output |
| Plugin network request fails | Configure a GitHub Token to avoid the 60/hr anonymous limit; retry `202` stats responses; redirects and > 4 MiB responses are rejected |
| Unexpected local behavior after enabling a Worker plugin | Disable and uninstall immediately — Workers are not a security sandbox |
