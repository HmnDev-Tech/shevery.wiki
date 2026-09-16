# Build from source

## Prerequisites
- JDK 17+, Android SDK with current build tools (the fork targets Android 16/17).
- ~8 GB free disk space.

## Steps
```bash
git clone --recurse-submodules https://github.com/HmnDev-Tech/shevery.git
cd shevery
./gradlew :manager:assembleDebug     # debug build
# or
./gradlew :manager:assembleRelease   # release build
```

Submodules are required — a plain `git clone` without `--recurse-submodules` will fail the build.

## Debugging the server
`:manager:assembleDebug` produces a debuggable `shizuku_server`. Attach a debugger to it to step through server code. In Android Studio check **Run/Debug configurations → Always install with package manager** so the on-device server matches your latest code.

## Project layout (high level)
| Directory | Contents |
|---|---|
| `manager/` | The manager app: Compose UI, Comput, modules, updater |
| `api/`, `common/` | Shared Shizuku API / common code |
| `server/` | Native/server side (`shizuku_server`, `Android17Compat`) |
| `starter/`, `stub/` | Starter binary and stubs |
| `docs/` | Authoritative module/API guides (also summarized in this wiki) |
| `screenshots/` | Store screenshots used in READMEs |

## License
All code files are Apache 2.0. Note the trademark-style limits inherited from upstream: don't reuse the launcher icons outside of Shizuku itself, and don't ship apps named `Shevery` or with the `com.hamondev.shevery` / `moe.shizuku.privileged.api` IDs.
