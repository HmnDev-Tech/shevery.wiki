# FAQ & troubleshooting

## Install / start
**"App not installed / conflicts with Shizuku"?**
Uninstall the official Shizuku Manager — the app IDs differ (`com.hamondev.shevery`), they can't coexist.

**Wireless debugging won't pair?**
Use the in-app pairing tutorial; double-check the port *and* the pairing code are both entered (they are different numbers). Some OEM skins kill the connection — keep the phone awake during pairing.

**Server stops after a while?**
Enable **Error Protect (Watchdog)** in Settings (on by default) and check battery-optimization exemptions for Shevery. For wireless ADB, turn on **Wi-Fi ADB reassert**.

**Do I need root?**
No. Root is one start method; ADB (USB/OTG/wireless) or Dhizuku work without it.

## Safety
**Is Shevery free?**
Yes, completely. Anyone selling it or gating downloads behind paid file managers is scamming you.

**"Shizako+" and similar renames?**
Not affiliated — renamed copies of old Shevery builds. Don't install them.

**Are my AI keys / GitHub token safe?**
AI keys are AES/GCM-encrypted in the Keystore; the catalog PAT is in encrypted prefs and only ever sent to `api.github.com`.

## Modules
**Module install fails?**
Common causes: `module.prop` not at ZIP root, bad `id` format, ZIP over limits (2048 entries / 200 MB / 256 KB per script), or path traversal entries. The installer reports which check failed.

**service.sh doesn't run?**
Background actions are policy-gated — allow them for the module (see [[Module policy|Module-policy]]).

## Developers
**Which permissions does ADB actually have?**
Limited, version-dependent — see [AOSP Shell manifest](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/packages/Shell/AndroidManifest.xml) and probe at runtime (`getUid`/`checkPermission`).

**Hidden APIs blocked on Android 9+?**
Expected for normal apps — use a bypass library (e.g. AndroidHiddenApiBypass).

**Binder not delivered on Android 8 + ADB?**
Start a transparent activity once to trigger delivery.

## Still stuck?
- Turn on **verbose logging** (Settings → Extras), reproduce, attach logs.
- Open an issue with device model, Android version, start method and logs. The [[README-Copilot workflow|https://github.com/HmnDev-Tech/shevery/blob/dev/.github/workflows/copilot-auto.yml]] assigns Copilot to triage it.
- Telegram: https://t.me/hmndevtech
