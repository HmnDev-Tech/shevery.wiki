# Tasker & MacroDroid Automation

Shevery can be controlled by **Tasker**, **MacroDroid**, **Automate** and plain **ADB / Termux** shell scripts. Three methods are available; all of them end up in the same `PluginReceiver`.

> [!IMPORTANT]
> Everything below requires **Shevery Connectors** to be enabled in **Settings → Automation** (*Allow plugins to activate Shevery*). While connectors are off, plugin actions **and** direct broadcasts are rejected. Direct broadcasts additionally need the secret **auth token**.

## Method 1: built-in Locale / Tasker plugin (recommended for Tasker)

Shevery ships a standard Tasker / Locale plugin (`:tasker` module) with 4 actions and 1 state condition. No root needed inside Tasker — the plugin forwards the command to Shevery, which starts/stops the server itself.

### Task actions (Task → Plugin → Shevery Tasker)

| Command | What it does |
|---|---|
| **Start server** | Clears the user-stop flag, enqueues `AdbStartWorker` for ADB mode, watchdog restarts the server |
| **Stop server** | Stops the server and marks the stop as user-initiated, so the watchdog stays off |
| **Restart server** | Stops the server, waits for binder death (max 10 s), then starts it. If the server is already down, just starts it |
| **Toggle server** | `Shizuku.pingBinder()` — stop if running, start if not |

Configuration UI is `EditActivity`: a radio list for actions plus a single fixed row for the condition. The choice is stored as JSON in the Locale bundle extra.

### State condition (Profiles → + → State → Plugin → Shevery Tasker)

Single condition: **Server is running**. Returns `RESULT_CONDITION_SATISFIED` (16) when `Shizuku.pingBinder()` is true, `RESULT_CONDITION_UNSATISFIED` (17) otherwise.

### Locale bundle format

Actions used: `com.twofortyfouram.locale.intent.action.EDIT_SETTING`, `EDIT_CONDITION`, `FIRE_SETTING`, `QUERY_CONDITION`.

Extras:

- `com.twofortyfouram.locale.intent.extra.BLURB` — display string (`Shevery: start/stop/restart/toggle server`, `Shevery: server is running`)
- `com.twofortyfouram.locale.intent.extra.BUNDLE` → Bundle with `com.twofortyfouram.locale.extra.STRING` = JSON:
  - action: `{"command":"start|stop|restart|toggle"}`
  - condition: `{"condition":"running"}`

`FIRE_SETTING` / `QUERY_CONDITION` must be **explicit** (component `com.hamondev.shevery / com.hamondev.shevery.tasker.PluginReceiver`); implicit Locale broadcasts are ignored.

## Method 2: direct broadcast intents (recommended for MacroDroid)

For MacroDroid, Automate or any tool that can send a plain broadcast — no nested JSON bundle needed.

### Intent parameters

- **Target**: Broadcast
- **Package**: `com.hamondev.shevery`
- **Class / Receiver** (optional, recommended): `com.hamondev.shevery.tasker.PluginReceiver`

### Actions

| Intent action | Effect |
|---|---|
| `com.hamondev.shevery.action.START_SERVER` | Start Shevery server |
| `com.hamondev.shevery.action.STOP_SERVER` | Stop Shevery server |
| `com.hamondev.shevery.action.RESTART_SERVER` | Gracefully restart Shevery server |
| `com.hamondev.shevery.action.TOGGLE_SERVER` | Toggle Shevery server state |

Every direct action must carry **`auth = <token>`**. With connectors on but a missing/wrong token the receiver answers `RESULT_CANCELED` and nothing happens.

### MacroDroid setup

1. Add action **Connectivity → Send Intent** (or search "Send Intent").
2. **Action**: `com.hamondev.shevery.action.START_SERVER` (or `STOP_SERVER`, `RESTART_SERVER`, `TOGGLE_SERVER`).
3. **Package**: `com.hamondev.shevery`.
4. **Target**: `Broadcast`.
5. **Extra 1**: Parameter `auth`, Value = your secret token (Home → **View intents** sheet, or **Settings → Automation → Extras (Auth Token)**).
6. Save and test the macro.

## Method 3: shell / ADB / Termux

```bash
# Start server
am broadcast -a com.hamondev.shevery.action.START_SERVER -p com.hamondev.shevery -e auth <token>

# Stop server
am broadcast -a com.hamondev.shevery.action.STOP_SERVER -p com.hamondev.shevery -e auth <token>

# Restart server
am broadcast -a com.hamondev.shevery.action.RESTART_SERVER -p com.hamondev.shevery -e auth <token>

# Toggle server
am broadcast -a com.hamondev.shevery.action.TOGGLE_SERVER -p com.hamondev.shevery -e auth <token>
```

The ready-made command (package, action and token already filled in) is shown in **Settings → Automation → Shell / Termux command** — tap it to copy.

> On Android versions without root, `START_SERVER` needs ADB over TCP enabled first (`adb tcpip 5555` from a PC).

## In-App Automation Settings

**Settings → Automation** holds everything in one place:

- **Shevery Connectors** toggle (with a warning dialog when enabling),
- **Authentication & Security**: the auth token (tap to copy) and **Regenerate token**,
- **Tasker & MacroDroid**: the four action strings, the target package, the receiver component and the ready-made shell command — every row is tap-to-copy.

The Home screen card **Control Shevery with automation apps** opens a sheet with the same intent fields and shows whether connectors are currently active.

## Notes & limits

- Receiver: `com.hamondev.shevery.tasker.PluginReceiver` (`exported=true`, filters `FIRE_SETTING`, `QUERY_CONDITION` and the four `com.hamondev.shevery.action.*` actions).
- Connectors state and the auth token are read from Shevery's own preferences; a disabled toggle or a regenerated token immediately invalidates existing setups (regenerating the token requires updating every Tasker/MacroDroid intent).
- Internal control broadcasts (`moe.shizuku.manager.action.START_SERVER` / `STOP_SERVER` on `SheveryControlReceiver`) stay `exported=false` — third-party apps cannot use them. Full reference: [[Intents]].
- Restart relies on `Shizuku.OnBinderDeadListener` with a 10 s fallback timer.
- Strings are localized (EN, RU and the rest of the bundled locales).
