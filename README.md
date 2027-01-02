# Seat and Mirror Adjustment

![Seat and Mirror Adjustment](images/banner.png)

**Discord: [Skoinks's Tech Emporium](https://discord.gg/5sax6hjRY)**

Move the driver's seat and turn the mirrors in SnowRunner, for each truck. Your game files are not changed.

![The mirrors turn with the arrows on the panel](images/mirror.gif)

- **Seat:** forward and back, up and down, in steps of 2 cm. It stops at the roof, the dash and the seat's back.
- **Field of view:** 50 to 130 degrees, for the view from the cab.
- **Mirrors:** each one turns by itself, 12 degrees to each side, up and down.
- Each type of truck keeps its own seat and mirrors.

## How to use it

1. In the cab, hold **V** and choose **Seat and mirrors**. You can also set a key for it in MODS: Adjust seat and mirrors.
2. Use the arrows on the panel to move the seat. The minus and plus change the field of view.
3. The small arrows at the top go to the next mirror and back to the seat.
4. Reset puts back what the panel shows: the seat, or that mirror.

![The panel with the seat](images/seat_panel.jpg)

| What | Mouse and keyboard | Controller |
|---|---|---|
| Move the seat or turn the mirror | The arrows on the panel | D-pad |
| Field of view | Minus and plus on the panel | LB and RB |
| Next mirror or seat | The small arrows at the top | Y |
| Reset | Reset on the panel | X |
| Close | Esc | B |

## Settings

| Setting | Default | What it does |
|---|---|---|
| Seat and mirrors in the V menu | On | Off: only the key opens the panel |

## Requirements

- SnowRunner on PC, Steam or Epic, the current version. With another version the mod stays off and says so. The Microsoft Store version (Xbox app, Game Pass) is not supported.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game. The mod is in **MODS** in the main menu.

It also installs through Spotter Launcher: add [Sideloader](https://github.com/skoinks/sideloader) there too. The `.modinfo.json` and `.banner.png` files in the zip are for it.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

To update, copy the new `scripts` folder over the old one.

`srloader.asi` is the same file in all my mods, so replace the one you have. The newest version is always on the
[Sideloader page](https://github.com/skoinks/sideloader/releases/latest).

To uninstall, delete `scripts\srmods\seat_position.srmod` and `scripts\sr_seat.asi`. If you have no other Sideloader mods, delete `scripts\srloader.asi` too.

## Known limits

- The mirrors need Mirrors on in the game's graphics settings.
- What you see in the mirror turns. The mirror's housing doesn't move.
- A small round glass turns together with the big one it belongs to.
- The Aramatsu Forester has no mirrors.
- Mods that change the cab camera are not tested together.

## Languages

The mod follows the game's language: English, Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, French, German, Italian, Japanese, Korean, Polish and Spanish.

The translations are made by AI, and corrections are welcome. The texts are in [translations](translations): open an issue here or leave a
comment on mod.io with the better wording.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.
- **The mod is in MODS but does nothing:** check that `sr_seat.asi` is in `Sources\Bin\scripts` too. If it is, `sr_seat.log` says what went wrong.

Report problems in Issues and attach `srloader.log` and `sr_seat.log` from `Documents\My Games\SnowRunner`.

## My other mods

- [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul): real gear shifters
- [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance): QoL and bugfix pack for SnowRunner
- [Gauges Overhaul](https://github.com/skoinks/exterior-gauges): the truck's own dials in the outside view
- [Weather and Effects Overhaul](https://github.com/skoinks/weather-effects-overhaul): weather, wipers, smoke, mud and headlights
- [Immersive Minimap and GPS](https://github.com/skoinks/immersive-minimap-and-gps): a minimap in the corner and a GPS on the dash
- [Paint Shop Overhaul](https://github.com/skoinks/paint-shop-overhaul): paint for addons, rims and trailers
- [Tank Tracks](https://github.com/skoinks/tank-tracks): tracked vehicles
- [Sideloader](https://github.com/skoinks/sideloader): the mod loader, included in the zip

## Terms

Free to use. Please don't reupload or modify it. The source code is not included.

Not affiliated with Saber Interactive or Focus Entertainment.
