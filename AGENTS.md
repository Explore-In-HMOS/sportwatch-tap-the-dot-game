# Tap The Dot Game

SportWatch reaction game on one Canvas page: tap the red dot five times as fast as possible. After each hit the dot moves to a random place; the game over screen shows the final score and a restart button. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5`) |
| System modules | None; Canvas 2D context only |
| Permissions | None |
| Supported devices | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Drawing, hit test, scoring, restart |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | The `canvas` element with the click handler |

## Before it runs

- Known issue (in the README): the UI is drawn with the Canvas component. It runs as expected on the SportWatch emulator, but Canvas rendering does not work reliably on physical SportWatch devices. Test on the emulator.
- The canvas and all coordinates are fixed to a 454 x 454 screen.

## How the game works

- There is no game loop: `draw()` runs in `onShow`, after each hit and on restart.
- Hit test: a click within 25 px of the dot center (`globalX`, `globalY`); the dot is drawn as a 32 px stroke on a 16 px radius arc.
- Score per hit: `max(100, 5000 - reaction time in ms)`. The clock starts at the first click, so a first click that hits gets about 5,000 points.
- The RESTART button is drawn on the canvas at x 127 to 327, y 270 to 320; `handleClick` repeats these numbers.
- `moveDot()` picks x in 50 to 404 and y in 100 to 404, a square range that includes points outside the round screen.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing locally in DevEco Studio before installing on a device.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a SportWatch emulator: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator). For a physical device, see [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch) and the Canvas limitation above.

There are no automated tests in this repo.

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components. Prefer `@system.*` modules.
- When you move a drawn button, change its hit area in `handleClick` too.
- New pages must be added to `module.js[0].pages` in `config.json`; the first entry is the start page.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and in this exact casing.
- The first line of `README.md` is the catalog index note; keep it first. The "Known issue" note stays right below it.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
