# How To Use Stack

HarmonyOS smart watch codelab for the ArkUI `Stack` container. One page layers three things: a BMI gauge image (`table.png`), five small colored dots that rotate around the gauge with different animation curves (Linear, Ease, EaseIn, EaseOut, EaseInOut), and a text block with the BMI value and a motivational line. The BMI is a fixed value (`bmiValue = 28`) mapped to a gauge angle; there is no input. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | ArkUI only; no `@kit.*` imports |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `MyCurve` list, BMI to angle mapping, `Stack` with image, rotating dots and text |
| `entry/src/main/resources/base/media/table.png` | BMI gauge background |
| `entry/src/main/resources/base/element/color.json` | `blue_color` for the BMI text |
| `screenshots/Animation1.gif` | README preview |

## How the gauge works

| BMI | `dRotate` |
|---|---|
| < 18.5 | 18 |
| < 24.9 | 54 |
| < 29.9 | 90 |
| < 39.9 | 120 |
| >= 40 | 162 |

- Each dot is a 10 x 10 `Row` inside a `Column` rotated by `dRotate - 90` with an implicit `.animation` (2 s, infinite, per-dot curve).
- `dRotate` and `bmiValue` are plain fields, not `@State`; the `setTimeout` that sets `dRotate` does not trigger a rebuild. Make them `@State` if the rotation should react.
- The `ForEach` key generator is typed `(item: string) => item` but receives `MyCurve` objects, so every key is the same string; return `item.title` instead when editing.
- `MyCurve.position` is set but never read.

## Build and run

1. Open the repository root in DevEco Studio 5.0 or later (README: 5.1.0.842).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
