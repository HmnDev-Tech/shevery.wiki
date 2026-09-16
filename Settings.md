# Settings & Laboratory

## Appearance & language
Theme (including night mode), app language, Material 3 Expressive switches and rounded-icon treatment toggles.

## Startup & connectivity
- **Start on boot** (root / wireless-ADB paths, see [[Installation]]).
- **TCP-5555 mode**, **Wi-Fi ADB reassert** (re-enables `adb_wifi_enabled` if the system drops it; off by default).
- **Auto-disable USB debugging** receiver.
- TV-specific start behavior.

## Laboratory (experimental)
- **Shizuku Connectors** — see [[Connectors|Shizuku Connectors]].
- **Dhizuku mode** — see [[Dhizuku]].
- **Notify on service death**, **verbose logging** (for bug reports).

## Error Protect (Watchdog)
On by default (`shizuku_error_protect`). A foreground service polls the server every ~10 s (heartbeat `getVersion`/`getUid` every ~20 s) and auto-restarts it after a crash. Disable only if you manage the lifecycle yourself.

## App update
Channel (**Stable** = releases, **Beta** = include pre-releases), auto-check on/off, frequency (**Daily** ≈ every 20 h / **Weekly** / **Manual**), manual *Check / Download / Install*. Details: [[Updates]].

## Catalog (modules)
GitHub PAT, update-check frequency for modules, install mode (**Sources** vs **Release**). Details: [[Module catalog|Module-catalog]].

## AI provider
Manage [[Commandium]] providers, keys and models.

## Backup & restore
Exports a ZIP of preferences, app authorizations and modules; restores them on a new install. Useful when migrating devices.

## Accessibility manager
Lists system accessibility services and can enable/disable/pin them (uses `WRITE_SECURE_SETTINGS` to write `ENABLED_ACCESSIBILITY_SERVICES`).

## About
Version info, changelog shortcut and the app-update dialog entry point.
