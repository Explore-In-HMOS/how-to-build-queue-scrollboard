# How to Build Queue Scrollboard on HarmonyOS

HarmonyOS smart watch codelab for a queue display built on lazily loaded scrolling containers. After a Lottie splash screen, a "Queue Center" menu offers three boards over the same queue of tickets (`A-000`, `A-001`, ...): a vertical `List` that advances the current ticket every 5 s, opens a "Your turn" dialog and lets you swipe to delete, an auto-scrolling horizontal `List`, and a three-column `Grid`. Items load in pages of 50 through an `IDataSourcePrefetching` data source with `BasicPrefetcher`, and processed, current and waiting tickets get different colors and subtitles. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` in both modules |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack` |
| SDK | Target HarmonyOS 6.1.0(23), compatible 6.0.2(22) (`build-profile.json5`) |
| Kits | ArkUI (`LazyForEach`, `IDataSourcePrefetching`, `BasicPrefetcher` from `@ohos.arkui.Prefetcher`, `CustomDialogController`), Crypto Architecture Kit (`cryptoFramework.createRandom` for random dialog durations) |
| Permissions | None |
| Modules | `entry` (HAP), `feature_splash` (HAR with `routerMap`, local dependency `file:../feature_splash`) |
| OHPM packages | `@ohos/lottie-turbo` ^1.0.2 (splash animation); dev: `@ohos/hypium`, `@ohos/hamock` |
| Bundle | `com.hmosdemos.wearable.how_to_build_queue_scrollboard` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` root, `PageMap` builder (splash, home, three boards), shared dialog controller |
| `entry/src/main/ets/service/QueueService.ets` | Singleton `@Observed` state: data source, scrollers, current ticket, 5 s advance interval, horizontal auto-scroll, paging breakpoint, colors and subtitles |
| `entry/src/main/ets/model/QueueDataSource.ets` | Lazy data source with simulated 500 ms `prefetch`/`cancel` and `getHttpData` paging (generated tickets, no network) |
| `entry/src/main/ets/service/QueuePrefetcher.ets` | Custom `IPrefetcher` (not used; `QueueService` uses `BasicPrefetcher`) |
| `entry/src/main/ets/components/VerticalListComponent.ets` | Vertical board with `LoadingProgress` on the current ticket and swipe-to-delete |
| `entry/src/main/ets/components/HorizontalInfiniteComponent.ets` | Horizontal auto-scrolling list |
| `entry/src/main/ets/components/GridComponent.ets` | Three-column grid with custom scroll bar math |
| `entry/src/main/ets/components/SimpleDialog.ets` | Custom dialog with a Close button |
| `entry/src/main/ets/lib/utils.ets` | `secureRandomNumber`, `getRandomSeconds` (1 to 5 s) |
| `feature_splash/src/main/ets/SplashPage.ets` | Splash `NavDestination`, pushes `HomePage` after 2 s |
| `feature_splash/src/main/resources/rawfile/loading.json` | Lottie animation |
| `entry/src/test/`, `entry/src/ohosTest/`, `feature_splash/src/...` | Template tests only |

## How the queue works

- All three boards share one `QueueService` instance and one data source; each board starts its timers in `aboutToAppear` and calls `destroy()` in `aboutToDisappear`.
- Paging: when an item at or past `breakpoint` appears, the next 50 tickets are appended and the breakpoint moves to `total - 25`.
- `PageMap` in `Index.ets` checks `else if (name)` before the board names, so every route other than `SplashPage` currently renders the home page; the three board routes are unreachable until that order is fixed.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (SDK 6.1.0(23)); the first sync runs `ohpm install` and fetches `@ohos/lottie-turbo`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Clear intervals and timeouts when a board leaves the screen; `QueueService` keeps running otherwise.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
