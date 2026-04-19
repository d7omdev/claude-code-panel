# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] — 2026-04-19

### Added
- **Noctalia context injection.** New `injectNoctaliaContext` setting (default `true`)
  prepends a baseline system prompt to every turn telling Claude where it is running and
  listing the full `qs ipc call` surface (bar, settings, notifications, brightness,
  wallpaper, media, powerProfile, etc.). Claude can now drive the shell directly.
- Start-watchdog: if the CLI process fails to spawn within 1.5s the UI surfaces a toast +
  error instead of spinning indefinitely.

### Fixed
- **Tilde in `workingDir` / `additionalDirs` broke the CLI launch.** Qt's
  `QProcess.workingDirectory` does not perform shell-level tilde expansion, so
  `chdir("~/Temp")` failed and QProcess misreported it as *"binary could not be found"*.
  Leading `~/` is now expanded to `$HOME/` before reaching `QProcess`.
- Removed the `/bin/sh -c 'exec "$@"' --` wrapper that was introduced to work around an
  older Quickshell exec quirk — it caused `FailedToStart` on `noctalia-qs`. The CLI is now
  exec'd directly.
- `Settings.qml` no longer competes with the plugin host for width/height bindings; falls
  back to implicit dimensions so the panel renders inside any host container.
- Dropped an invalid `ScrollBar.horizontal.policy` attached-property assignment that
  silently errored on some Qt Quick Controls styles and blanked the Settings view.
- Dialog `implicitWidth` binding loop in the bypass-confirmation dialog.

### Changed
- `Settings.appendSystemPrompt` is now labelled *"Append system prompt (your own
  additions)"* to clarify it augments, not replaces, the Noctalia baseline.

## [0.1.0] — initial release

- Per-turn `claude -p --output-format stream-json` invocation.
- Session resume via `--resume <sessionId>`.
- Permission modes (`default` / `acceptEdits` / `plan` / `bypassPermissions`).
- Per-tool allow/deny, multi-directory access, MCP servers, model pinning + fallback.
- Coloured permission banner, bypass-confirmation dialog.
- Bar widget + `plugin:claude-code-panel` IPC handlers.
