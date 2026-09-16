# Security policy

Every module runs under an access policy you control per module. Defaults are restrictive; loosening is explicit.

## Modes
| Mode | Meaning |
|---|---|
| **SAFE** (default) | Actions run, background services and WebUI shell bridge are blocked unless the module is trusted |
| **CUSTOM** | Granular toggles: action / service / Web bridge / Web network / Web download |
| **FULL** | Everything allowed except Web network (see below) |

## Trusted modules
Marking a module **trusted** bypasses most gates for it. Trust is per module id and stored locally — review what a module does (its `.sh` files are plain text) before trusting.

## Hard rules
- **Web network is never allowed in FULL** — only CUSTOM + trusted.
- **Background actions** (`service.sh`, auto-run) need the explicit background toggle.
- **WebUI shell commands** always pass the recommand review dialog on first use.
- The catalog PAT you enter is kept in encrypted prefs and is sent **only** to `api.github.com`.

## Practical advice
- Prefer SAFE; go CUSTOM when a module legitimately needs its service.
- Untrusted modules from unknown authors: inspect `action.sh`/`service.sh` before the first run (Shevery keeps last-run logs so you can audit what happened).
