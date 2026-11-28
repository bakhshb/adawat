# Adawat: rules for developer agents

Adawat (أدوات, "tools") converts, compresses and edits files while the user drags them: a wheel of choices opens under the pointer and the user drops the file on a choice.

## Platforms and where the code lives

| Platform | Code | Tests |
| --- | --- | --- |
| Mac (Swift, SwiftPM, macOS 14+) | `Sources/Adawat`, `Resources` | `Tests/AdawatTests` |
| Windows (C# .NET 10, WPF) | `windows/src/Adawat.App`, the CLI in `windows/src/Adawat.Cli`, the installer in `windows/installer` | the shared core tests, below |
| Linux (C# .NET 10, Avalonia) | `linux/src/Adawat.Linux`, the GNOME Shell extension in `linux/gnome-extension`, packaging in `linux/packaging` | the shared core tests, below |
| Shared core of Windows and Linux | `windows/src/Adawat.Core` (every conversion and tool; `Platform/` holds what differs between Windows and Linux) | `windows/tests/Adawat.Core.Tests` |
| Android (Kotlin, Jetpack Compose) | `android/app/src/main/java`, C bridges in `android/app/src/main/cpp` | `android/app/src/test` (run on the computer, no phone) |

`Tests/wheel-choices.json` lists what each wheel offers for each kind of file, in petal order. The Mac app, the shared core and the Android app each keep their own catalog and are all tested against this one file. Adding a choice to one platform fails its test until the file and the other platforms are updated. The wheel's keys must stay in step the same way.

Arabic translations are generated: edit `scripts/arabic.py`, run `python3 scripts/arabic.py`, and commit the result in `Resources/ar.lproj` and `windows/shared`. Never edit those generated files by hand.

## Build and test commands

Taken from `.github/workflows/ci.yml`, which runs them on every pull request and on main.

| Platform | Commands | Runs on Linux |
| --- | --- | --- |
| Translation files | `python3 scripts/arabic.py && git diff --exit-code -- Resources windows/shared` | yes |
| Linux app | `dotnet build linux/src/Adawat.Linux/Adawat.Linux.csproj -c Release` | yes |
| Shared core | `dotnet test --project windows/tests/Adawat.Core.Tests -f net10.0` | yes (needs `ffmpeg` on the PATH) |
| Shared core, Arabic (Saudi Arabia) system | run right after the normal core test command: the same command with `LANG=ar_SA.UTF-8 LC_ALL=ar_SA.UTF-8` and `--no-build`. Its Hijri calendar has broken saving PDFs before | yes |
| Android | `android/tools/fetch-native.sh`, then in `android/`: `./gradlew testDebugUnitTest --console=plain` and `./gradlew assembleDebug --console=plain` | yes (needs JDK, the Android SDK with NDK and CMake, and network for Gradle dependencies) |
| Mac | `swift build`, then `swift test` (needs `ffmpeg` and `cwebp`: `brew install ffmpeg webp`) | no, needs macOS |
| Windows | `dotnet build windows/src/Adawat.App/Adawat.App.csproj -c Release`, then `dotnet test --project windows/tests/Adawat.Core.Tests -f net10.0-windows10.0.22621.0` | no, needs Windows (the app is WPF) |

Set `ADAWAT_TESTS_NEED_TOOLS=1` when running tests by hand, as CI does: a missing ffmpeg then fails instead of skipping the media tests. A change to code shared by several platforms must be checked against every platform's tests that can run on this machine, and the pull request says which could not and why.

## What must never break

- Files stay on the user's computer. There is no upload, no analytics, no account and no network feature.
- A conversion never replaces the original or another existing file. Results get a free name next to the original (or in Downloads or on the Desktop, per the setting) through `Output.unique` (Mac) and `Output.Unique` (Windows and Linux). Copy and Move use the same rule.
- The interface stays complete in Arabic (right to left) and English on every platform.
- Android releases are signed with one key, so an update installs over the previous one. Never change the signing setup or commit its properties (`adawat.storeFile`, `adawat.storePassword`, `adawat.keyAlias`, `adawat.keyPassword`).
- Bundled ffmpeg and cwebp stay GPL-compatible and listed in `THIRD-PARTY-NOTICES.md`.

## Procedure for every change

1. `git fetch origin`, then make a worktree from the latest `origin/main`: `git worktree add .claude/worktrees/<name> -b <branch> origin/main`. Never work on `main` or next to the repo.
2. Implement the change with its tests and run the commands above that can run on this machine.
3. Run `/simplify` once, then rerun the tests.
4. Open one pull request with `gh pr create`. It deletes what it makes obsolete (code, tests, docs).
5. Run `/code-review <PR number> --comment` on the pull request, so the findings are written there. Level `medium` for an ordinary change, `high` for anything that touches user files being converted, moved or deleted. The review must come from an agent that did not write the code.
6. Fix every real bug the review found, rerun the tests, push, and review again until it finds none. A finding that is the owner's decision is reported, not fixed.
7. Stop at the open pull request. Merge only when the owner says so. After the merge, remove the worktree (`git worktree remove .claude/worktrees/<name>`).

Never commit a secret, never force-push, never push to `main`. Commits and pull requests are in plain English.
