# Installation & startup

## Before installing

> [!IMPORTANT]
> Uninstall any older official Shizuku Manager first. Shevery uses a different app ID (`com.hamondev.shevery` instead of `moe.shizuku.privileged.api`), so the two apps conflict on one device.

Get the APK only from [GitHub Releases](https://github.com/HmnDev-Tech/shevery/releases). Shevery is free — never pay for it.

## Start methods

The Home tab shows the server status and offers every start path. Shevery remembers the last launch mode and can re-apply it on boot (see below).

### Rooted devices
1. Open Shevery → **Start via root**.
2. Grant root when your superuser app asks.
3. Internally the manager runs its bundled starter (`libshizuku.so`) through a root shell and waits up to ~30 s for the server binder.

### ADB via PC / OTG
Classic Shizuku path, unchanged:
1. Enable USB debugging in Developer options.
2. Connect to a PC (or another phone via OTG) and run `adb shell sh /sdcard/Android/data/com.hamondev.shevery/start.sh`-style command shown on screen — Shevery displays the exact command for your device.
3. Approve the ADB key prompt on the phone.

### Wireless debugging (no PC)
1. Enable **Wireless debugging** in Developer options.
2. In Shevery enter the port (and the pairing code on first pair).
3. Built-in pairing tutorial screens walk you through it (`AdbPairingTutorialActivity`).
4. Optional **TCP-5555 mode**: switches the daemon to port 5555 for tools that expect classic ADB-over-network.

### Start via Dhizuku (experimental)
For devices where Dhizuku holds Device Owner. Enable it under **Settings → Application → Dhizuku Mode** first (details: [[Dhizuku]]), then start Shevery normally — Dhizuku keeps ADB alive for it.

> Do not start Shevery *through* Dhizuku first: start Shevery via PC/OTG or wireless debugging, then start Dhizuku.

### Autostart on boot
- **Root autostart**: if the last launch mode was root and *Start on boot* is on, a boot receiver re-runs the starter silently.
- **Wireless-debugging autostart** (Android 11+): on boot Shevery can re-enable wireless ADB and reconnect by itself (based on the Shizuku-Keeper approach). Requirements checked automatically: `WRITE_SECURE_SETTINGS`, and on Android 13+ `NEARBY_WIFI_DEVICES`, on Android 17+ `ACCESS_LOCAL_NETWORK`.
- Startup progress is shown as a notification (`StartupNotificationManager`); on TVs and TCP mode the start is immediate, otherwise it waits for the first unlock (up to 120 s).

## After the server runs
- Authorize apps that request access (see [[App authorization|App-authorization]]).
- Open [[Comput]] for a shell, or install [[ADB modules|ADB-Modules]].
- If the server dies, the **Error Protect (Watchdog)** foreground service can restart it automatically (toggle in Settings, on by default).
