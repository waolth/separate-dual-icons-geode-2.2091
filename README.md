# Separate Dual Icons (Geode v6.1.0 Fork)

> **Unofficial fork** updated for **Geode v6.1.0** and **Geometry Dash 2.2091** by **[waolth](https://github.com/waolth)**.
>
> All credit for the original mod goes to **Weebify** ([Weebifying/separate-dual-icons-geode](https://github.com/Weebifying/separate-dual-icons-geode)).

Lets you independently customize your 2nd player icons, colors, and glow in dual mode.

## What's Changed in This Fork

- Updated for **Geometry Dash 2.2091** and **Geode v6.1.0**.
- Removed deprecated `ProfilePage::toggleShip` hook (removed in GD 2.2091) and added jetpack/null-safety updates.
- Built as a single multi-platform `.geode` package.

## Compatibility

- **Geometry Dash**: `2.2091`
- **Geode**: `v6.1.0`
- **Supported Platforms**: Windows, macOS (Apple Silicon & Intel), Android (32-bit & 64-bit), iOS

## Dependencies

Make sure these mods are installed from the Geode Index:
- `geode.node-ids` (`>=1.25.1` on the Geode Index)

## Installation (All Platforms)

The single `waolth.separate_dual_icons.geode` file in [Releases](https://github.com/waolth/separate-dual-icons-geode-2.2091/releases/latest) contains binaries for all supported platforms.

Before installing on any platform:
1. Make sure you have **Geometry Dash 2.2091** and **Geode v6.1.0+** installed.
2. Download `waolth.separate_dual_icons.geode` from the [Releases](https://github.com/waolth/separate-dual-icons-geode-2.2091/releases/latest) page.
3. Remove any older `weebify.separate_dual_icons.geode` from your Geode `mods` folder to avoid duplicate hooks or conflicts.

### Windows
1. Copy `waolth.separate_dual_icons.geode` into your Geode mods folder:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\geode\mods\
   ```
2. Launch (or restart) Geometry Dash.

### macOS (Apple Silicon & Intel)
1. Open Geode in-game and click **Open Mods Folder** (or open `~/Library/Application Support/Steam/steamapps/common/Geometry Dash/Geometry Dash.app/Contents/geode/mods/`).
2. Drop `waolth.separate_dual_icons.geode` into that folder and restart Geometry Dash.

### Android (32-bit & 64-bit)
1. Open the Geode Launcher, go to **Installed -> Install from File**, and select `waolth.separate_dual_icons.geode` (or copy it into `Android/media/com.geode.launcher/game/geode/mods/`).
2. Restart Geometry Dash.
### iOS
1. Open the Geode iOS launcher and tap **Installed -> Install from File** (or copy `waolth.separate_dual_icons.geode` into Geode's `mods` folder using the Files app).
2. Restart Geometry Dash.

## Building from Source

Make sure you have the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli/) and **Geode SDK v6.1.0** installed, then run:

```bash
geode build
```

## Issues

For bugs related to this fork, please open an issue on [waolth/separate-dual-icons-geode-2.2091/issues](https://github.com/waolth/separate-dual-icons-geode-2.2091/issues).

## Credits

- **Original Author**: **Weebify** - [Weebifying/separate-dual-icons-geode](https://github.com/Weebifying/separate-dual-icons-geode)
- **Geode v6.1.0 / GD 2.2091 Fork Maintainer**: **[waolth](https://github.com/waolth)**
- Built with the [Geode SDK](https://geode-sdk.org/)
