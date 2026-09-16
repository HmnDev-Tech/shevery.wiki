# Updates

## Module updates
Checked per [[Module catalog|Module-catalog]] settings (PAT, Daily / Weekly / Manual). Resolution order per module:
1. `updateJson` from `module.prop`,
2. catalog metadata,
3. GitHub latest release.

`versionCode` comparison wins; semantic-version compare is the fallback. Results land in the Modules tab with one-tap update.

## Shevery self-update
The in-app updater polls `api.github.com/repos/HmnDev-Tech/shevery/releases` and picks the newest by `published_at` (draft-safe):
- **Stable** channel: finished releases only; **Beta**: pre-releases included.
- A release counts as newer via `rNN` tag parsing against `VERSION_NAME`/`VERSION_CODE` first, semver second.
- Prefers a `*.apk` asset, otherwise opens the release page.

Scheduling: a `WorkManager` job (1/7 days, requires connectivity) plus a boot hook; frequencies Daily (≈20 h + 10 min) / Weekly / Manual. `Manual`/off cancels the job. Check attempts are capped (3) and the pending update (version, URL, timestamp) is stored for the dialog.

Installing: the APK streams to disk with progress, then goes through a `PackageInstaller` session (up to 5 min) — Android still shows the system confirm dialog (no silent install), with a browser-fallback. The temp APK is deleted afterwards.
