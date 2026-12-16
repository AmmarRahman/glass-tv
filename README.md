# Glass TV

Inspired by the idea of a simpler, all-in-one package based on tvOS, **Glass TV** is a Liquid Glass custom launcher built for [Glasshouse](https://github.com/rorygallagher2024/glasshouse) on rooted LG webOS TVs.

Built for Chromium 38+ compatibility, it is designed to support virtually all webOS versions (webOS 3.x and up).

![Glass TV Home Screen](preview.jpg)

## What's Inside

- **Liquid Glass & Tile Styles**: Switch between Glass Styles (`Liquid Glass`, `Crystal Clear`, `OLED Dark`, and more) and Tile Types (`Curated`, `Clear Glass`, `Theme Tint`, `Native`), with optional chromatic glass refraction on the dock.
- **App Groups**: Group similar apps together into one Home slot if you use several similar clients (e.g. Moonfin, Jellyfin, and Litefin) and switch between them with a hold.
- **Flexible Hiding**: Remove tiles from just the Home page or from the entire launcher — the same per-surface hiding works for Home Assistant entities too.
- **Scenic Mode**: Automatically lowers the dock, turns dock icons monochrome, and fades the UI into the wallpaper when idle.
- **Control Center & Live Metrics**: Quick access to appearance, 11 bundled 1080p/4K wallpapers, nightly OLED options, Recents, and an optional live CPU/RAM/Temp/Network widget.
- **Home Assistant Lights**: Control lights and scenes from a top drawer, an under-dock bar, or Home tiles, including brightness and color pickers.
- **Search & Customization**: Liquid Glass on-screen keyboard, relevance-ranked search across apps/inputs/channels, free tile reordering, and custom input/channel colors.

## Performance & Lower-End TVs

- Built to run across virtually all webOS versions (3.x and up, Chromium 38+ compatible).
- Despite all the animations, it runs at a steady **50–60 FPS** using around **200 MB of RAM** on an **LG 55NANO816QA** (**webOS 7.6.0**, **1.2 GB RAM / 900 MB swap**).
- Animations are adjustable (`Normal` / `Fast` / `Instant`), and heavier effects like **Dock Chromatic Glass** or **4K wallpapers** (switchable to **1080p**) can be toggled off for lower-end TVs.

## Screenshots

### Tile Styles

| Curated (Home) | Clear Glass |
| --- | --- |
| ![Curated Home](docs/images/home.jpg) | ![Clear Glass Tiles](docs/images/tile-clear.jpg) |

| Native Icons | Theme Tint & Under-Dock Lights |
| --- | --- |
| ![Native Tile Style](docs/images/tile-native.jpg) | ![Under-Dock Lights](docs/images/ha-subdock.jpg) |

### Control Center & Search

| Control Center | Search & Glass Keyboard |
| --- | --- |
| ![Control Center](docs/images/control-center.jpg) | ![Search Keyboard](docs/images/search.jpg) |

### Smart Home & Customization

| Home Assistant Color Picker | App Groups & Client Switcher |
| --- | --- |
| ![Home Assistant Color Picker](docs/images/ha-color-picker.jpg) | ![App Groups Switcher](docs/images/app-groups.jpg) |

| Rearranging Tiles | Input & Channel Options |
| --- | --- |
| ![Rearranging Tiles](docs/images/arrange-apps.jpg) | ![Channel Color & Favorites](docs/images/channel-options.jpg) |

### Scenic Mode & Inputs

| Scenic Mode | Inputs & Live TV |
| --- | --- |
| ![Scenic Mode](docs/images/scenic-mode.jpg) | ![Inputs & Live TV](docs/images/inputs.jpg) |

## Install

1. Open your TV's Glasshouse dashboard at `http://<TV_IP>:8080`.
2. Go to **Home → Custom launcher**.
3. Drag and drop `glass-tv-launcher.zip` (48 files, ~40.5 MB, pure HTML/ES5 JS/CSS), or install from a GitHub link / `.zip` URL under **Community launchers**.

## Remote Controls

| Action | Button |
| --- | --- |
| Navigate | **D-Pad** or **Magic Remote Wheel** |
| Open | **OK** |
| Move / Options | **Hold OK** |
| Recents / Close | **Back (↵)** |
| Control Center | **Blue** |
| Home / Search / Inputs | **Red** / **Green** / **Yellow** |
| LG Home | **Hold Home** |

## Notes & Credits

- **Tested environment**: Only tested on my own TV (**LG 55NANO816QA**, **webOS 7.6.0**). Behavior may vary on other TV models or webOS versions.
- **Development**: AI agents were used during the development of this project.
- **Credits**: Built for [Glasshouse](https://github.com/rorygallagher2024/glasshouse). Bundled wallpapers and third-party app logos/trademarks belong to their respective owners.
- **License**: [MIT License](LICENSE)
