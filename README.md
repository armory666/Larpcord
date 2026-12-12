# Larpcord

**A local-only Discord client mod for Windows.** One installer, then live CSS themes, a plugin
manager, keybinds, a notification center, and diagnostics — with no telemetry, no remote code, and
no account required.

[**Download the latest release**](https://github.com/armory666/Larpcord/releases/latest)

> Larpcord is an unofficial community project and is not affiliated with Discord.

## Features

- **Live themes** — edit and toggle CSS themes instantly, with no Discord restart. Share themes as
  self-contained links.
- **Plugin manager** — browse, enable, and disable the bundled plugins, with dependency and conflict
  warnings before anything breaks.
- **Keybinds** — rebind global shortcuts in one place, with conflict detection.
- **Notification center** — local alert sounds for keywords and servers, quiet hours, and a running
  feed of incoming messages.
- **Voice visualizer** — animated speaking indicators and profile pictures in voice channels.
- **Phoenix Mode** — optional performance profile that strips transitions, backdrop blur, animated
  decorations, promo surfaces, and autoplaying media to cut frame drops.
- **Animated Status** — cycles your real Discord custom status through a list of frames every few
  seconds, with an optional shimmer and glow.
- **Diagnostics** — build info, plugin runtime health, captured renderer errors, and a local-only
  support bundle you can save or copy.
- **Backup & restore** — export plugins, themes, and settings to one JSON file and restore them on
  another machine.

Everything runs on your PC. Settings, themes, and logs stay under `%APPDATA%\Larpcord`; nothing is
uploaded.

## Install

1. Download `Larpcord-Setup-<version>.exe` from the [latest release](https://github.com/armory666/Larpcord/releases/latest).
2. Close Discord.
3. Run the installer and pick your Discord install (stable, PTB, or Canary).
4. Click **Install Larpcord**, then restart Discord.

The installer writes a backup of Discord's original entry point before patching. It installs
per-user and only requests elevation if the selected Discord lives in `Program Files`.

## Repair and uninstall

- **Repair** removes and re-applies the patch. Run it after a Discord update if Larpcord stops
  loading.
- **Uninstall** restores Discord from the backup and removes the Larpcord runtime.

## Requirements

- Windows 10 or 11 (x64)
- Discord stable, PTB, or Canary
- No Node.js, package manager, or separate runtime — the installer contains everything

## Verify the download

Each release includes `SHA256SUMS.txt`. Compare it with the installer before running:

```powershell
Get-FileHash .\Larpcord-Setup-<version>.exe -Algorithm SHA256
```

## FAQ

**Does it need Node or a separate runtime?**
No. The installer bundles the entire Larpcord runtime and injects it into Discord.

**Does it send data anywhere?**
No. There is no telemetry, no analytics, and no remote code. Diagnostics and support bundles are
generated locally and only leave your machine if you save or copy them yourself.

**Will a Discord update break it?**
Discord updates can replace the patched files. Open Larpcord and run **Repair**, then restart
Discord.

**Is this safe for my account?**
Larpcord only modifies your local Discord installation. Client mods are not supported by Discord,
so use it at your own risk.

## Support

Open an [issue](https://github.com/armory666/Larpcord/issues). Never post your Discord token,
passwords, or full log files publicly — redact anything personal first.

## Disclaimer

Larpcord is an unofficial community project, not affiliated with or endorsed by Discord Inc.
Discord's Terms of Service do not permit modified clients; by using Larpcord you accept that risk.
The software is provided "as is", without warranty of any kind.
