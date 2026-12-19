# How to Build Ability Lifecycle Context

HarmonyOS smart watch codelab ("System Inspector") for the Ability Kit application model. A Canvas state diagram (Created, Foreground, Background, Destroyed) highlights the latest `UIAbility` lifecycle callback with a pulsing glow, and an `ArcList` shows the module name from `AbilityStageContext`, `BaseContext.stageMode`, the `databaseDir` resolved in a Worker, a "Switch Area" button that toggles `context.area` between EL1 and EL2, a "Send to Worker" button that passes the context to a Worker as a `SendableContext`, and the lifecycle log. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page; custom `AbilityStage` (`srcEntry`), `EntryAbility` with `launchType: "singleton"` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Ability Kit (`UIAbility`, `AbilityStage`, `contextConstant.AreaMode`, `sendableContextManager`), ArkTS (`worker.ThreadWorker`, `@Sendable`), ArkUI (`ArcList`, `Canvas`, `keyframeAnimateTo`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Workers | `./src/main/ets/workers/ContextWorker.ets`, registered in `entry/build-profile.json5` `sourceOption.workers` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/myabilitystage/MyAbilityStage.ets` | `AbilityStage.onCreate`: writes `currentHapModuleInfo.name` to AppStorage |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Lifecycle callbacks append to the AppStorage log; `onCreate` stores `stageMode`, sets area EL2, spawns a Worker and sends the context; Worker terminated in `onDestroy` |
| `entry/src/main/ets/pages/Index.ets` | Diagram, info rows, Switch Area, Send to Worker (new Worker per tap), lifecycle log; 500 ms timer polls AppStorage |
| `entry/src/main/ets/workers/ContextWorker.ets` | `convertToContext`, reads `databaseDir`, posts `databaseDir:<path>` back |
| `entry/src/main/ets/model/SendableObject.ets` | `@Sendable` wrapper for `SendableContext` plus a tag |
| `entry/src/main/ets/constants/Constants.ets` | AppStorage keys, log domain and tag, `WORKER_ENTRY`, message prefix |

## How the state flows

- Ability and stage code write AppStorage keys (`moduleName`, `stageMode`, `workerPath`, `lifecycleLog`); the page reads `moduleName` and `stageMode` through `@StorageLink` and polls the log and worker path every 500 ms.
- Updates replace the log array instead of mutating it. The page writes array keys with `AppStorage.delete` followed by `setOrCreate` (`appStorageWrite`).
- `convertFromContext` on the main thread and `convertToContext` in the Worker must use the same context type (base `Context` here).
- `databaseDir` contains `/el1/` or `/el2/` depending on the current area, which is how the Switch Area result becomes visible.
- A Worker path must match `WORKER_ENTRY` (`entry/ets/workers/ContextWorker.ets`) and be listed in `entry/build-profile.json5`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator; leave and reopen the app to see onBackground and onForeground. Filter logs with `LifecycleContext`. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Terminate every Worker you create (after its reply, on error, and in `onDestroy`).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
