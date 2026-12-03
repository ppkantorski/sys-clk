# ☆ sys-clk Overlay

[![platform](https://img.shields.io/badge/platform-Switch-898c8c?logo=C++.svg)](https://gbatemp.net/forums/nintendo-switch.283/?prefix_id=44)
[![language](https://img.shields.io/badge/language-C++-ba1632?logo=C++.svg)](https://github.com/topics/cpp)
[![GPLv2 License](https://img.shields.io/badge/license-GPLv2-189c11.svg)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)
[![Latest Version](https://img.shields.io/github/v/release/ppkantorski/sys-clk?label=latest&color=blue)](https://github.com/ppkantorski/sys-clk/releases/latest)
[![GitHub Downloads](https://img.shields.io/github/downloads/ppkantorski/sys-clk/total?color=6f42c1)](https://github.com/ppkantorski/sys-clk/releases)
[![GitHub issues](https://img.shields.io/github/issues/ppkantorski/sys-clk?color=222222)](https://github.com/ppkantorski/sys-clk/issues)
[![GitHub stars](https://img.shields.io/github/stars/ppkantorski/sys-clk)](https://github.com/ppkantorski/sys-clk/stargazers)

**sys-clk Overlay** is the overlay for the [sys-clk](https://github.com/retronx-team/sys-clk) sysmodule on the Nintendo Switch, built on [libultrahand](https://github.com/ppkantorski/libultrahand). Open it from any game with [Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay) to set CPU, GPU and RAM clocks per game and per power state, live.

It works with [official sys-clk](https://github.com/retronx-team/sys-clk), and unlocks extra features with **[sys-clk-hoc](https://github.com/ppkantorski/Horizon-OC/releases/latest)**, the sys-clk build for [Horizon OC](https://github.com/Horizon-OC/Horizon-OC).

<p align="center">
  <a href="https://github.com/ppkantorski/Horizon-OC/releases/latest/download/sys-clk-hoc.zip"><img alt="Download sys-clk-hoc" src="https://img.shields.io/badge/Download-sys--clk--hoc-2ea44f?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="https://github.com/ppkantorski/Horizon-OC/releases/latest"><img alt="sys-clk-hoc latest version" src="https://img.shields.io/github/v/release/ppkantorski/Horizon-OC?style=for-the-badge&label=latest&color=blue"></a>
</p>


---

## Features

### For Users
- Per-game clock profiles for CPU, GPU and RAM, for each power state (docked, handheld, charging, USB charger, official charger)
- A global profile for every game, and a temporary override for the current session
- Live status table: app ID, profile, target and real clocks, SOC / PCB / skin temperatures, and power draw (now and average)
- Press `PLUS` (or tap the table) to switch the CPU / GPU / RAM row between target clocks and component temperatures
- Turn sys-clk on and off from the overlay
- Translations from `/config/sys-clk/lang/`
- Its own theme and wallpaper (still `.rgba` or animated `.uaw`), separate from Ultrahand's
- Safe saving: `config.ini` is written to a temporary file and swapped in, so sys-clk never reads a half-written file
- Reconnects on its own when opened while sys-clk is still starting

### With sys-clk-hoc (HOC mode)
- CPU and GPU governors: per game, globally or as a temporary override
- CPU and GPU governor minimum frequencies
- GPU Vmin offset (`-100` to `+20 mV`)
- Settings for uncapped clocks, the boost GPU override, ReverseNX sync and GPU DVFS

HOC mode turns on by itself when sys-clk-hoc is running.

---

## Installation

### Quick Install (Recommended)

1. Install [Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay/releases/latest) by extracting its `sdout.zip` to the root of your SD card.
2. Extract the latest [`sys-clk-hoc.zip`](https://github.com/ppkantorski/Horizon-OC/releases/latest/download/sys-clk-hoc.zip) to the root of your SD card.
3. Download `sys-clk-overlay.ovl` from the [latest release](https://github.com/ppkantorski/sys-clk/releases/latest) and put it in `/switch/.overlays/`.
4. Reboot, then open sys-clk from Ultrahand.

**Side-note:** sys-clk-hoc runs on its own. Pair it with `hoc.kip` from [Horizon OC](https://github.com/Horizon-OC/Horizon-OC/releases/latest) for RAM overclocking, undervolting and the voltage features.

### Stock sys-clk

The overlay also works with the original [sys-clk](https://github.com/retronx-team/sys-clk/releases/latest) `2.0.1` or later. Install that sysmodule instead of sys-clk-hoc in step 2. The HOC features stay hidden.

> **Note:** The `sysmodule/` and `manager/` folders in this repository are the original sys-clk sources, kept for reference. They are not rebuilt or released here. For the sysmodule, use sys-clk-hoc or the original sys-clk.

---

## Navigation

| Input | Action |
|---|---|
| `A` | Open the selected item, or pick a clock |
| `B` | Go back |
| `PLUS` | Switch the CPU / GPU / RAM row between target clocks and component temperatures |
| Tap the status table | Same as `PLUS` |

---

## Menu Overview

- **Enable:** turns sys-clk on or off
- **Edit Profile**
  - **Active App:** clocks (and governors, in HOC mode) for the running game, per power state
  - **Global:** clocks for every game without its own profile
  - **Temporary:** an override for the current session
- **Settings:** sys-clk options, plus the governor, GPU Vmin offset and HOC options in HOC mode

Clocks are picked from the list sys-clk reports, so overclocked steps show up when the sysmodule and KIP allow them. "Do not override" leaves that clock to the system.

---

## Config

Everything is stored in `/config/sys-clk/config.ini`. The overlay writes it for you, but it can also be edited by hand.

### Game profiles

```ini
[Application Title ID]
docked_cpu=
docked_gpu=
docked_mem=
handheld_charging_cpu=
handheld_charging_gpu=
handheld_charging_mem=
handheld_charging_usb_cpu=
handheld_charging_usb_gpu=
handheld_charging_usb_mem=
handheld_charging_official_cpu=
handheld_charging_official_gpu=
handheld_charging_official_mem=
handheld_cpu=
handheld_gpu=
handheld_mem=
```

- Replace `Application Title ID` with the game's title ID (see the [Switchbrew wiki](https://switchbrew.org/wiki/Title_list/Games)).
- Clocks are in MHz and are rounded to the nearest clock the sysmodule supports.
- A missing, empty or `0` key means "Do not override", so stock clocks apply.

For example, to overclock the CPU in Zelda BOTW when docked or charging, and run the RAM at docked speed in handheld:

```ini
[01007EF00011E000]
docked_cpu=1224
handheld_charging_cpu=1224
handheld_mem=1600
```

### `[values]`

| Key | Description | Default |
|:---:|---|:---:|
| **poll_interval_ms** | How often sys-clk checks and applies profiles, in milliseconds | 300 ms |
| **temp_log_interval_ms** | How often temperatures are logged (`0` to disable) | 0 ms |
| **freq_log_interval_ms** | How often real clocks are logged (`0` to disable) | 0 ms |
| **power_log_interval_ms** | How often power draw is logged (`0` to disable) | 0 ms |
| **csv_write_interval_ms** | How often `context.csv` is written (`0` to disable) | 0 ms |

In HOC mode the overlay also writes `allow_governing`, `cpu_gov_min_freq`, `gpu_gov_min_freq` and `dvfs_offset` here. See the [Horizon OC](https://github.com/Horizon-OC/Horizon-OC) docs for the other HOC keys.

### `[overlay]`

| Key | Description | Default |
|:---:|---|:---:|
| **show_component_temps** | Show component temperatures instead of target clocks in the status table (the `PLUS` toggle) | true |

---

## File Layout

```
sdmc:/
├── atmosphere/
│   └── contents/
│       └── 00FF0000636C6BFF/           ← sys-clk / sys-clk-hoc sysmodule
│           ├── exefs.nsp
│           ├── toolbox.json
│           └── flags/
│               └── boot2.flag          ← starts it at boot
├── switch/
│   └── .overlays/
│       └── sys-clk-overlay.ovl         ← sys-clk Overlay
└── config/
    └── sys-clk/
        ├── config.ini                  ← profiles and settings
        ├── log.flag                    ← turns logging on
        ├── log.txt                     ← log output
        ├── context.csv                 ← clocks and temperatures, if enabled
        ├── lang/
        │   └── *.json                  ← translations
        ├── theme.ini                   ← optional: the overlay's own theme
        ├── wallpaper.rgba              ← optional: the overlay's own still wallpaper
        └── wallpaper.uaw               ← optional: the overlay's own animated wallpaper
```

---

## Building from Source

### Prerequisites

- [devkitPro](https://devkitpro.org) with `devkitA64` and `libnx`
- `switch-curl`, `switch-zlib`, `switch-mbedtls`

### 1. Clone

`libultrahand` is a submodule, so clone with `--recurse-submodules`:

```sh
git clone --recurse-submodules https://github.com/ppkantorski/sys-clk
cd sys-clk/overlay
```

### 2. Build

```sh
export DEVKITPRO=/opt/devkitpro
make
```

The output is `out/sys-clk-overlay.ovl`.

---

## Contributing

Contributions are welcome. Open an [issue](https://github.com/ppkantorski/sys-clk/issues/new) or send a [pull request](https://github.com/ppkantorski/sys-clk/compare).

---

## Credits

- **[retronx-team](https://github.com/retronx-team)** ([p-sam](https://github.com/p-sam), [natinusala](https://github.com/natinusala), [m4xw](https://github.com/m4xw)): [sys-clk](https://github.com/retronx-team/sys-clk)
- **[Horizon OC](https://github.com/Horizon-OC/Horizon-OC)** team: hoc-clk and `hoc.kip`
- **[ppkantorski](https://github.com/ppkantorski)**: sys-clk Overlay on libultrahand, sys-clk-hoc

---

## License

sys-clk Overlay is licensed under the [GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).

The original sys-clk sources in `sysmodule/`, `manager/` and `common/` keep their [BEER-WARE License](LICENSE) (Revision 42).
