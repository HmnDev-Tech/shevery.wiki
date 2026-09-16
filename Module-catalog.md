# Module catalog

The **Catalog** tab discovers modules published on GitHub and installs them in one tap — no manual ZIP downloading.

## How discovery works
1. Shevery searches GitHub for repos with the topic **`shevery-modules`** (`search?q=topic:shevery-modules`).
2. Each candidate is validated (real `module.prop`, sane structure) and cached for 6 h.
3. Results can be sorted: stars / newest / oldest / official (`HmnDev-Tech` first).

Fair-use cap: max 4 listed modules per user (except `HmnDev-Tech`).

## Install modes
- **Sources** — Shevery assembles a ZIP from the repo files (`module.prop`, `*.sh`, banners, `webui/**`) via the Contents API and installs it through the normal safe pipeline.
- **Release** — downloads the module ZIP asset from the repo's GitHub Release (matched by module id).

## GitHub token (PAT)
- Anonymous API quota is 60 req/h; a token raises it to 5000.
- Paste a classic `ghp_…` / fine-grained `github_pat_…` token in **Settings → Catalog**. It lives in encrypted prefs and is sent only to `api.github.com`.
- The catalog UI shows rate-limit state (ETag-based tracking).

## Module updates
The updater chain per module: `updateJson` → catalog data → GitHub latest release. Version comparison prefers `versionCode`, falling back to semantic version compare. See [[Updates]].
