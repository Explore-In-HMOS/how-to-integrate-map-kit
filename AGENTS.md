# How to Integrate Map Kit

HarmonyOS smart watch codelab for Map Kit. A full-screen `MapComponent` opens on Beijing (39.9042, 116.4074, zoom 12) with building, compass, scale and zoom controls; a bottom bar switches Standard and Terrain map types, animates the camera back to the center, and captures the map with `MapComponentController.snapshot()` into a preview dialog. Tapping the map shows the tapped coordinates through `MapEventManager` `mapClick`. Loading and error overlays (with Retry) follow the map init callback. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; MVVM (`@Observed` view model, service, model) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `map`, `mapCommon`), Image Kit (`PixelMap` for the snapshot), Basic Services Kit (`AsyncCallback`) |
| Permissions | None declared |
| Dependencies | None (no OHPM packages) |
| Bundle name | `com.hmosdemos.wearable.how_to_integrate_map_kit` |
| Tested on | Huawei Watch (README) |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | Route page from `main_pages.json`; only hosts `MapPage` |
| `pages/MapPage.ets` | Map, top status bar, coordinate row, buttons (map type, center, snapshot), screenshot dialog, loading and error overlays |
| `viewmodel/MapViewModel.ets` | Map state (`status`, `mapType`, `selectedLocation`, `screenshot`), init callback, `captureScreenshot`, `reset` |
| `service/MapService.ets` | All Map Kit calls: default options and center, gestures, `mapClick` listener, `setMapType`, `animateCamera`, `snapshot` |
| `model/MapState.ets` | `MapStatus` enum and `SelectedLocation` |

## Before it runs

- Map Kit only draws tiles for a signed app that AppGallery Connect knows: create the app in AGC with the bundle name above, enable Map Kit, and register the signing certificate fingerprint.
- `entry/src/main/module.json5` has no `metadata` entry `client_id`; Map Kit expects the AGC client ID there. Without it the map stays blank or the init callback reports an error.
- The watch needs network access for map tiles.

## Gotchas

- `MapPage` is decorated `@Entry` but is rendered as a child of `Index`, so its `onPageShow`/`onPageHide` (which call `controller.show()`/`hide()`) do not fire; move them to `Index` if you need them.
- The snapshot dialog opens through a 500 ms `setTimeout` after `captureScreenshot()`, not after the promise resolves; its "Save" button only closes the dialog.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (SDK API 21).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use a signature whose fingerprint is registered in AGC (automatic signing with your Huawei ID works for debug).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Keep Map Kit calls in `MapService`; the view model holds state, the page only renders.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json`.
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
