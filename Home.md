# Shevery Wiki

Welcome to the detailed documentation of **Shevery** — a fork of [Shizuku](https://github.com/RikkaApps/Shizuku) with a Jetpack Compose manager UI (Material 3 Expressive), the Comput terminal with AI, an ADB modules system, and experimental Dhizuku support.

> [!IMPORTANT]
> **Migration:** because the app ID changed (`moe.shizuku.privileged.api` → `com.hamondev.shevery`), **uninstall** the old official Shizuku Manager before installing Shevery. Otherwise they conflict.

> [!CAUTION]
> **Shevery is a completely free app.** Do not pay third-party file managers or cloud services to download it. Get it only from GitHub.

## Sections

### Getting started
- [[Installation & startup|Installation]] — root, ADB/OTG, wireless debugging, autostart, Dhizuku
- [[How it works|How-it-works]] — binder, IPC and Shevery's role as a middleman
- [[Build from source|Build-from-source]] — cloning, Gradle tasks, server debugging

### Features
- [[Comput terminal|Comput]] — shell/ADB console, history, presets, macros, Gemini explanations
- [[Commandium AI|Commandium]] — AI command generation, providers, models
- [[Dhizuku|Dhizuku]] — starting via Device Owner
- [[Shizuku Connectors|Connectors]] — starting the server from third-party activators, gates every automation action
- [[Settings]] — hub sections: startup, Security, Device Owner, Modules, Updates, Automation, backups
- [[Tasker & MacroDroid Automation|Tasker-Plugin]] — Locale plugin, direct broadcast intents, auth token
- [[Intents|Intents]] — control broadcasts, permission/binder actions, shortcuts
- [[App authorization|App-authorization]] — permissions for third-party apps

### ADB modules
- [[ADB modules|ADB-Modules]] — ZIP layout, `module.prop`, `action.sh`, `service.sh`, WebUI
- [[Security policy|Module-policy]] — SAFE / CUSTOM / FULL modes, trusted modules
- [[Module catalog|Module-catalog]] — GitHub search, install from sources and releases
- [[Publishing your module|Publishing-a-module]] — repository, topic, release, `updateJson`
- [[Updates|Updates]] — module updates and app self-update

### Other
- [[FAQ & troubleshooting|FAQ]] — frequent questions and diagnostics

## Links

- Repository: https://github.com/HmnDev-Tech/shevery
- Releases: https://github.com/HmnDev-Tech/shevery/releases
- Upstream Shizuku: https://github.com/RikkaApps/Shizuku
- Shizuku API: https://github.com/RikkaApps/Shizuku-API
- Telegram: https://t.me/hmndevtech
