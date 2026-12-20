# Separate Dual Icons (Geode v6.1.0 Fork)

> **Unofficial fork** updated for **Geode v6.1.0** and **Geometry Dash 2.2091** by **[waolth](https://github.com/waolth)**.
>
> All credit for the original mod goes to **Weebify** ([Weebifying/separate-dual-icons-geode](https://github.com/Weebifying/separate-dual-icons-geode)).

Lets you independently customize your 2nd player icons, colors, and glow in dual mode.

## What's Changed in This Fork

- Full 2P icon, color, and glow customization in the garage and profile page.
- Removed deprecated `ProfilePage::toggleShip` hook removed in GD 2.2091 and added jetpack/null-safety updates.

## Compatibility

- **Geometry Dash**: `2.2091`
- **Geode**: `v6.1.0`
- **Prebuilt Release**: Windows (`waolth.separate_dual_icons.geode`)

## Dependencies

Make sure these mods are installed from the Geode Index:
- `geode.node-ids` (`>=1.25.1` on Geode Index)

## Installation (Windows)

1. Make sure you have **Geometry Dash 2.2091** and **Geode v6.1.0** (or newer 6.x) installed.
2. Download `waolth.separate_dual_icons.geode` from the [Releases](https://github.com/waolth/separate-dual-icons-geode-2.2091/releases/latest) page.
3. Remove any older `weebify.separate_dual_icons.geode` from your mods folder to avoid duplicate hooks or conflicts.
4. Copy `waolth.separate_dual_icons.geode` into your Geode mods folder:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\geode\mods\
   ```
5. Launch (or restart) Geometry Dash.

## Building from Source

Make sure you have the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli/) and **Geode SDK v6.1.0** installed, then run:

```bash
geode build
```

## Issues

For bugs related to this fork, please open an issue on [waolth/separate-dual-icons-geode-2.2091/issues](https://github.com/waolth/separate-dual-icons-geode-2.2091/issues).

## Credits

- **Original Author**: **Weebify** — [Weebifying/separate-dual-icons-geode](https://github.com/Weebifying/separate-dual-icons-geode)
- **Geode v6.1.0 / GD 2.2091 Fork Maintainer**: **[waolth](https://github.com/waolth)**
- Built with the [Geode SDK](https://geode-sdk.org/)
