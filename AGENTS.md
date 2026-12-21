# Shopping App

HarmonyOS smart watch shopping UI with local demo data: home page with categories and offers, product list, cart with quantity badge, department menu, and a two-step sign-in. There is no backend, payment or saved state; many buttons only show a toast. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `routeMap` builder (no route map file) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); `modelVersion` 6.0.1 |
| Kits | ArkUI (`promptAction`, `ArcScrollBar`), Ability Kit, Basic Services Kit |
| Permissions | `ohos.permission.INTERNET` (declared; the code makes no network request) |
| Bundle | `com.hmosdemos.wearable.shopping_app` |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Root: `Navigation`, `routeMap`, and the shared state `cartProductList`, `cartQuantityAmount`, `userName` with `@Provide` |
| `entry/src/main/ets/pages/home/HomeScreen.ets` | Start screen |
| `entry/src/main/ets/pages/productlist/ProductListPage.ets` | Product list with filters and categories |
| `entry/src/main/ets/pages/cart/` | Cart; `afterSignin/` or `withoutSignin/` is chosen by `userName` |
| `entry/src/main/ets/pages/signin/` | Email step and password step |
| `entry/src/main/ets/pages/menu/MenuScreen.ets` | Department menu |
| `entry/src/main/ets/pages/profil/` | Profile screens; no route leads to them |
| `entry/src/main/ets/components/` | UI parts grouped by screen |
| `entry/src/main/ets/common/Constants.ets` | All demo data. The bag and other category images are base64 strings, so some lines are very long: search with a line limit |
| `entry/src/main/ets/common/RouterUtils.ets`, `service/NavigationService.ets` | Navigation helpers around one shared `NavPathStack` |
| `entry/src/main/ets/viewmodel/` | Data init functions; cart add, remove and total in `CartViewModel.ets` |

## Before it runs

- Demo sign-in: any valid email plus the value of `PASSWORD` in `pages/signin/SignInPasswordScreen.ets`. This is a local check, not real authentication.

## State and navigation

- Navigate only with `RouterUtils`; a new page needs an `if` branch in `Index.routeMap`.
- Cart functions return a list; assign a new array (`[...insertItemToCart(...)]`) to `cartProductList` to refresh the UI. The badge uses `totalQuantity(cartProductList)`.
- Products are matched by `id`. `PRODUCT_DATA` and `PRODUCT_LIST_DATA` both start at 1, so different products can be merged in the cart; give new items unique IDs.
- `userName` is set only in `Index.onPageShow` from the `Index` route parameter, while the password step pushes `Index` and clears the stack at once. Check this path first when the signed-in screens do not appear.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Folder names `profil` and `withoutSignin` are part of the import paths; keep the spelling.
- `entry/src/test/`, `entry/src/ohosTest/` hold only the DevEco template tests. They import `@ohos/hypium`, which no `oh-package.json5` declares: add it to `devDependencies` before running tests.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
