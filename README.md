# ICO Vita

<img src="shot1.png"></img><br>

Port of ICO for PSVita based off the [decompilation](https://github.com/nathanialf/ico) of the PS2 build of the game.

## Features

- 960x544 internal resolution.
- 30 FPS even with PAL versions that usually run at 25 FPS.
- Support for MSAA (up to 4x, defaults to Off).
- True widescreen option (Defaults to On).

## Special Controls

- Additional options menu accessible by touching the top-left portion of the screen.

## How to Install

- Install `libshacccg.suprx`, if you don't have it already, by following [this guide](https://samilops2.gitbook.io/vita-troubleshooting-guide/shader-compiler/extract-libshacccg.suprx).
- Install [CapUnlocker](https://github.com/GrapheneCt/CapUnlocker/tree/master).
- Install the vpk from the Release tab.
- Download `setup.zip` from the Release tab and extract it somewhere in your PC.
- If you don't have it already, install [Python 3.10 or higher](https://www.python.org/downloads/windows/).
- Drag your `ICO Europe (PAL), SCES-50760` iso file onto `setup.cmd`.
- Copy the content of `ico-data/contents` in `ux0:data/ico/` so that you have:
```text
ux0:data/ico/ICO.iso
ux0:data/ico/movies/pal_advertise.mp4
ux0:data/ico/movies/pal_advertise576.mp4
ux0:data/ico/movies/advertise.mp4
ux0:data/ico/setup-manifest.json
```

## Changelog

### v.1.1

- Further optimized resources loading: this should reduce the micro framedrops that happened when new resources were getting loaded.
- Fixed a memleak causing potential crashes for very long game sessions.
- Added support for languages different than English. System language is used by default and can be forced to a specific language in the Options (touchscreen) menu.
- Added proper Dualshock support for PSTV users.

### v.1.0.1

- Made left analog mapping more lenient, now running in diagonal movements should be easier.
- Fixed a bug causing a crash when accessing the Config buttons options.

### v.1.0

- Initial release.

## Credits

- nathanialf for the decompilation of the game.
- BatteMan for testing the game and for the Livearea assets.
