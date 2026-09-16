# Comput terminal

**Comput** is Shevery's built-in shell console (Terminal tab). Commands run through the Shizuku server (`IShizukuService.newProcess(["sh","-c",cmd])`), so they execute with elevated (ADB/root) permissions. Output and error streams are read live; a running command can be cancelled (kill → exit code 124).

## Tabs
- **Terminal** — interactive console with live output coloring (command / error / warning lines).
- **Presets** — one-tap curated commands (`PresetCommand`: title + command + category).
- **Macros** — record a sequence of commands, save it as JSON, replay the whole chain later.
- **Commandium** — describe what you want in words, get a command (see [[Commandium]]).

## ADB mode
Toggle ADB mode to type host-style commands: leading `adb shell` / `shell` / `adb` prefixes and quotes are stripped automatically. Built-in pseudo-commands explain host-vs-device differences:
- `adb devices`, `adb install` (hint: on-device use `pm install`), file transfer guidance (`cp`/`mv` instead of push/pull).

## History & search
- Full command history with expandable view.
- In-output search (`searchQuery`) to find text in long dumps (`dumpsys`, `logcat`-style output).

## Gemini explanations
When a command fails, Comput can ask AI to explain the failure (input + output + locale are sent). Toggle: *AI explanations*. Needs an [AI provider configured](Commandium#providers).

## Recommand confirmation
With *recommand* enabled, AI-generated or risky commands show a preview dialog (command review) where you can copy or execute — the same review gate used by module WebUI actions.
