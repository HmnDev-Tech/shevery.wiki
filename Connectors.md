# Shizuku Connectors

**Shizuku Connectors** (Laboratory feature) is a `content://moe.shizuku.privileged.api.connector` provider that hands out the exact server-start command to authorized activator apps (launchers, automation tools, NFC-trigger apps) — so they can boot the Shizuku server themselves.

## How an activator uses it
1. Query the provider; it returns a cursor with `command = Starter.internalCommand`.
2. Execute that command with shell privileges (root or ADB context the activator already has).
3. The server starts; Shevery picks it up via the state machine (`STARTING → RUNNING`).

## Example (Kotlin)
```kotlin
val cursor = contentResolver.query(
    Uri.parse("content://moe.shizuku.privileged.api.connector"),
    null, null, null, null
)
cursor?.use {
    if (it.moveToFirst()) {
        val command = it.getString(0)
        // run `command` in your privileged shell
    }
}
```

## Example (shell)
```sh
CMD=$(content query --uri content://moe.shizuku.privileged.api.connector --projection command | sed -n 's/.*command=//p')
sh -c "$CMD"
```

> Full spec lives in `docs/shizuku-connectors.md` in the repo.
