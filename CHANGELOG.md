# Changelog

All notable changes to Larpcord are documented here. Release notes are also attached to each
GitHub release.

## Unreleased

- Animated Status now cycles your real Discord custom status through frames every few seconds, with
  rate-limit backoff and original-status restore, instead of only animating locally.
- Added Phoenix Mode, an optional performance profile that removes transitions, backdrop blur,
  animated decorations, promo surfaces, and autoplaying media to reduce frame drops.
- Settings trimmed to Home, Plugins, Theme, Keybinds, Notifications, and Diagnostics by removing
  duplicate tabs.

## 0.1.0

First public release.

- One-click Windows installer: detects Discord stable, PTB, and Canary, writes a byte-exact backup,
  patches the entry point, and installs the Larpcord runtime.
- Repair and uninstall restore Discord cleanly.
- Live CSS theme editor with instant apply, theme links, and a bundled theme folder.
- Plugin manager with manifest validation, dependency/conflict checks, and per-plugin settings.
- Keybind manager with conflict detection.
- Notification and sound center: keyword/server rules, quiet hours, and a local activity feed.
- Voice visualizer with speaking indicators and profile pictures.
- Diagnostics tab: build info, plugin runtime health, captured renderer errors, and a local-only
  support bundle.
- Backup and restore of plugins, themes, and global settings as a single JSON file.
- Command palette and quick actions.
- No telemetry, no remote code, no account required.
