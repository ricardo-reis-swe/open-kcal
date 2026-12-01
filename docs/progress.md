# Progress log (ROAD-03)

Single place for implementation status. Updated in the same commit as the work it describes. Accepted milestones' sections are in [progress-archive.md](progress-archive.md).

2026-10-09 release readiness: the user confirms device validation through daily app use; earlier outstanding device-check handoffs below are satisfied by that confirmation. Maestro remains deferred; no automated device-test results are claimed. CI fix (ARCH-18, ROAD-05): recipe navigation tests now inherit the shared 30 s timeout instead of overriding it with 20 s; `npm run format:check` + `npm run check` pass (104 suites / 724 tests).

2026-11-24 POST-08 weekly live provider check (moved into the MVP, user request): `.github/workflows/live-providers.yml` (Mondays 06:17 UTC + manual; a scheduled failure opens or updates one issue), `npm run test:live` (`jest.live.config.js`, `src/data/api/__live__/providers.live.ts`, real USDA/OFF clients), ARCH-14 test-only CI key. Evidence: local `npm run test:live` on `DEMO_KEY` passed 5/5; a forced failure (OFF hit minimum 100) went red with a readable message. Known gaps: secret `USDA_API_KEY` not added yet (falls back to `DEMO_KEY`, reduced set); `DEMO_KEY` is now 10/h, not PROV-02's 30/h; GitHub pauses scheduled workflows after 60 days without repo activity (re-enable from the Actions tab).

2026-11-24 spec (user-approved): SCOPE-14 export/import, DATA-02 reworded, DATA-30–32, NAV-11, ARCH-25, UX-29, POST-17; code follows.

| Milestone | Status |
|---|---|
| M0 Skeleton | done |
| M1 Data + domain | done |
| M2 Diary (read) | done |
| M3 Quick Calories | done |
| M4 Custom foods + ruler | done |
| M5 Search + Open Food Facts | done |
| M6 USDA | done |
| M7 Dashboard copy | done |
| M8 Profile | done |
| M9 Hardening | awaiting user acceptance |
| Nutrient details (user-requested) | awaiting user device check |
| Barcode scanning (user-requested) | awaiting user device check |
| My foods (user-requested) | awaiting user device check |
| Recipes (user-requested) | awaiting user device check |
| Recipe sharing & import (user-requested) | implemented; device check pending |
| Ingredient barcode scan (user-requested) | implemented; device check pending |

Spec changes: 2026-09-30 (user-requested) themes back: DS-03 light + dark, new UX-23 Theme screen (`System | Light | Dark`, default System) from a Profile `APP › Theme` row (UX-15, NAV-06), DATA-23 `theme_preference` (migration 5), the widget follows the theme too (DS-14: both versions on `System`). Needs a native rebuild (`userInterfaceStyle: automatic`); not checked on a device. 2026-09-28 DS-13 reduced to light theme · iOS + Android · one phone size · default text; the matrix moved to POST-13. ROAD-03: one-line task entries, accepted milestones archived. 2026-09-28 (user-requested, commit below "feat(diary): scrollable date strip") UX-02 date strip is a windowed horizontal scroll of day buttons that re-centers on every selection change; scrolling it never changes the day (`DiaryDateStrip.tsx`, `dateStripWindow.ts`, tests `DiaryDateStrip.test.tsx`/`dateStripWindow.test.ts`; `m2-swipe-date` PASS Android + iOS, `m2-launch-today` PASS iOS, Android fails only at `Lunch, .*` because the emulator's Lunch meal was deleted in the M8 by-hand review; strip scroll then page swipe re-centered checked by hand on Android).

2026-09-28 (user-requested): removed Diary page swiping and Meal Detail; added overview previous/next chevrons, Dashboard entry/meal `…` actions, swipe-delete entries, date-then-meal item/meal copy, USDA Search results gating until a key exists, and keyboard-hidden bottom navigation. Meal headers no longer have leading circle markers.

2026-09-29 review fixes for `d786ee8`: copy results and delete failures use the transient DS-10 toast (no persistent status above a meal); a failed swipe-delete springs the row back (Diary + Food Search); Undo keeps the entry's original timestamps (DATA-12); percentage goals derive canonical grams in the repository (DATA-09); Maestro `m2-swipe-date` → `m2-change-date` (chevrons, swipe no longer pages) and `m4-custom-food` swipe-delete without a second tap; UX-03 kept as a removed stub; ARCH-20 note + pinned `@legendapp/list`; removed unused `formatLongDate` and the stale `codex-next-prompt.md`. **Maestro flows not yet run on devices.**

2026-09-28 E2E flow fixes (ARCH-18): `m2-launch-today` independent of meal state; `m4-custom-food` no `hideKeyboard` (Serving sheet `avoidKeyboard` keeps Done above the iOS decimal pad); `m5-offline-foods` seeds its own data; `m5-offline-local-foods` uses a dev-only seed deep link (`devSeedLink.ts`, `+native-intent.tsx`) with the normal Metro, replacing `scripts/e2e-m5-offline-android.sh`; USDA key-missing no longer logged as a provider failure (PROV-12); Meals drop index clamped to the list when a drag ends over the app bar (UX-17). `npm run check` green (79 suites / 515 tests). **Not yet run on devices**: those 4 flows (Android) + `m4-custom-food` (iOS); verify in M9. Known gap: `m8-weight` native SIGSEGV on Android launch seen once, not reproduced.

2026-09-28 (user-approved, commit "feat(food-search): separate provider sections, 10 per page") UX-04/PROV-08: reverted the merged `Online` list (4a3df52) to separate `Open Food Facts` and `USDA` sections, each with its own `Show more` and inline status (OFF now also shows its busy state); remote page size 10 (cap 5 pages = 50 per section); kept `keyboardShouldPersistTaps`, the `food-search-create-custom` testID and the m4 top-action tap (`FoodSearchScreen.tsx`, `usda/client.ts`, `open-food-facts/client.ts`; tests `FoodSearchScreen.test.tsx`, client tests); live Android `egg` checked.

2026-09-28 (user-approved, commit "docs(spec): Food Search section order and visibility") SCOPE-01/UX-18/UX-04/DATA-19/ROAD-01/ROAD-02: new MVP feature for M9, reorder and show/hide the 4 Food Search sections on Food Databases (spec only; migration 2 + `schema.sql` change come with the code).

## Recipes (user-requested, 2026-10-01)

Status: **agent work done; device check and pt-PT review are the user's** · Spec: SCOPE-13, NAV-02/04/06/08, DATA-17/25/27/28, UX-04/05/15/19/26/27, POST-14/15 · In-session, no device tests, gate on `npm run check`.

### Tasks

- [x] T1 Specs: recipe = `foods.kind = 'recipe'` with stored per-serving nutrition; required servings, optional cooked g/serving, raw g/serving auto from ingredients with override; units `serving` · `g cooked` · `g raw`; ingredient edits recompute recipes; no nesting (POST-15); Food Search `Recipes` tab, `All` shows recipes only while recent; Profile › My recipes.
- [x] T2 Migration 7 + `schema.sql` (`foods.kind`, `recipes`, `recipe_ingredients`); recipe math in `domain/` (factor, unknowns, raw weight, servings rows); migration + domain tests.
- [x] T3 Repository: `createRecipe` / `updateRecipe` / `getRecipe` / `listRecipes` / `countRecipes` / `searchRecipes`; recompute on ingredient food change (DATA-26 edit, DATA-15 upsert); recipes out of `listCustom` / `searchCustom` / `findByBarcode`; recent recipes in `All` › `My foods`.
- [x] T4 Recipe editor (UX-26) + in-memory draft + routes `createRecipe` / `editRecipe`.
- [x] T5 Ingredient Search / Detail (UX-04/05 ingredient mode) in both stacks.
- [x] T6 Food Search `Recipes` tab; Food Detail recipe units.
- [x] T7 Profile › My recipes (UX-27), Profile row, delete + Undo; en + pt-PT strings.
- [x] Tests: `recipe.test.ts` (math), `recipes.test.ts` (repository), `migrations.test.ts` (v7), `recipes.nav.test.tsx` (create → ingredient → save → log; `All` only while recent; My recipes edit), `servings.test.ts` (`isMeasureLabel`).
- Notes: recipe serving units are `serving` / `g_cooked` / `oz_cooked` / `g_raw` / `oz_raw` with labels localized at save (DATA-27); the draft is an in-memory store keyed by id (`features/recipes/recipeDraft.ts`); Ingredient Search / Detail reuse `FoodSearchScreen` / `FoodDetailScreen` in ingredient mode. Under full-suite load the existing `select-mode.nav` and Add/Edit Meal delete tests hit the 5 s Jest timeout now and then (pass alone and on rerun).
- [ ] Device check: the user's (4 tabs on a 360 dp phone incl. pt-PT, recipe editor keyboard + raw weight Reset, ingredient flow in both stacks, Diary rows `350 g cooked`).

## Recipe sharing & import (user-requested, 2026-10-10)

Status: **implemented; device check pending** · Spec: SCOPE-13, NAV-02/04/06/08, DATA-29, UX-26/27/28, POST-15/16 · Device sharing between phones remains to be checked.

### Tasks

- [x] Promote POST-16 to MVP; snapshots only, no marker or name matching, linking deferred to POST-15.
- [x] Versioned text envelope with validation, size cap and preservation of unknown nutrients.
- [x] Atomic recipe import with independent kcal-only custom-food snapshots and the sender's stored meal nutrition (user decision 2026-10-10: items carry kcal only to keep the text short; macros become unknown when the imported recipe is edited).
- [x] Edit Recipe copy/share actions; My recipes import entry in empty and populated states; clipboard paste fallback + preview + confirmation.
- [x] en + pt-PT strings and specs.
- [x] Envelope and repository tests.
- [ ] Device check: copy text into a messaging app, OS share sheet, import on another device, confirm recipe/ingredient foods and the stored sender nutrition, malformed paste leaves data unchanged.
- [ ] User reviews new pt-PT strings (`recipe.share`, `recipe.copy`, `importRecipe.*`, `myRecipes.import`).

## Multi-add select mode (user-requested, 2026-10-01)

Status: **agent work done; device check is the user's** · Spec: UX-04 Select mode, DATA-16 `Add food entries (batch)`, NAV-04 · In-session, no device tests, gate on `npm run check`.

### Tasks

- [x] T1 Specs (`30a6c35`): `checkmark-done` toggle before ⚡; stored foods only (remote rows dimmed); selection across tabs; sticky `<n> selected` + `Add to <meal>`; UX-05 initial serving, no review step; Add → Diary on the target date.
- [x] T2 `diaryRepository.addFoodEntries` (one Tx, `initialServing` per food, soft-deleted skipped, rollback otherwise) + `useDiaryWrites().addFoodEntries`; `FoodResultRow` `selected`/`dimmed`; `PressableIcon` `selected`; `FoodSearchScreen` select state, bottom bar, back guard (`usePreventRemove` in the route); en + pt-PT `foodSearch.select.*`; tests `batch-add.test.ts`, `FoodSearchScreen.test.tsx`, `select-mode.nav.test.tsx`.
- [ ] Device check: the user's (toggle + ⚡ on the context line, selected tint, bottom bar above the home indicator, Android back / iOS swipe-back leave select mode).

## My foods (user-requested, 2026-10-01)

Status: **agent work done; device check and pt-PT review are the user's** · Spec: SCOPE-06, NAV-02/04/06/08, UX-04/08/15/19/25, DATA-25/26, DS-15, ARCH-05, POST-03/14 · In-session, no device tests, gate on `npm run check`.

### Tasks

- [x] T1 Specs: Food Search tabs `All · Recent · My foods`, Profile › My foods (UX-25), DATA-25 list order, DS-15 `TabStrip`, Recipes deferred as POST-14 (no placeholder tab).
- [x] T2 Data: `foodsRepository.listCustom` / `countCustom`, hooks `useCustomFoodList` / `useCustomFoodCount`; an added entry invalidates Recents + the list (`diary.queries.ts`); `matchesFoodQuery` (`domain/food/foodQuery.ts`) for the Recent tab; tests `foods-diary.test.ts`, `foodQuery.test.ts`.
- [x] T3 `TabStrip` (shared) + Food Search tabs (`FoodSearchScreen.tsx`; `FoodResultRow` extracted to `components/`); tests in `FoodSearchScreen.test.tsx`.
- [x] T4 `MyFoodsScreen.tsx`, routes `profile/my-foods/{index,[foodId]}` + `routes.myFoods/myFoodDetail`, Profile row, Food Detail `stack="profile"` not-found action; en + pt-PT strings; tests `my-foods.nav.test.tsx`, `ProfileScreen.test.tsx`.
- [x] T5 (user correction 2026-10-01) Profile › My foods opens the food's details to view/edit, not to log: `updateCustom` (DATA-26, servings merged by `(label, unit)`), `customFoodFormFromFood`, `CreateCustomFoodScreen` edit mode (`Edit food`, Save disabled until changed, confirmed `Delete food`), route `profile/my-foods/[foodId]` = edit; Meal Picker + Food Detail removed from My foods; tests `foods-diary.test.ts`, `customFood.test.ts`, `my-foods.nav.test.tsx`.
- [ ] Device check: the user's (tabs on a 360 dp phone incl. pt-PT `Os meus alimentos` wrapping, Profile › My foods → edit → save/delete).

## Android widget (user-requested, 2026-09-30)

Status: **awaiting user device check** (agent work done) · Spec: SCOPE-01, UX-22, NAV-10, DATA-22, ARCH-23, DS-14 · In-session; the T2 spike runs on the user's Zenfone (user decision 2026-09-30), otherwise gate on `npm run check`.

### Tasks

- [x] T1 Specs.
- [x] T2 Spike: `react-native-android-widget` 0.22.1 + plugin config + `index.ts` entry. Zenfone dev build 2026-09-30: the headless task (WorkManager, app process) opened SQLite while the app ran and rendered `v4 · 9 entries`; resize re-rendered. Spike handler in `src/features/widget/widgetTaskHandler.tsx`, replaced in T3.
- [x] T3 View model + task handler + i18n (en, pt-PT) + tests: `caloriesLeftViewModel.ts` (ring labels reused), `readWidgetDay.ts` (Diary `loadDay` + settings), `openWidgetDatabase()` (pragmas only, `null` unless fully migrated), `CaloriesLeftWidget.tsx` (DS-14), global library mock `androidWidgetMock.ts`; tests `caloriesLeftViewModel.test.ts`, `widgetTaskHandler.test.ts`.
- [x] T4 `refreshWidget` + global `MutationCache.onSuccess` + refresh after startup and after the dev seed + tests (`refreshWidget.test.tsx`, `query-client.test.ts`). Widget connection made read-only (ARCH-23). Zenfone 2026-09-30: widget matched the Diary (1,354 kcal left), dropped to 1,254 on a 100 kcal Quick Calories save and returned on delete.
- [x] T5 NAV-10 deep link: `shared/navigation/widgetLink.ts`, `+native-intent.tsx` (cold → `/diary`, warm → keep screen + ask the Diary root), `DiaryScreen` sets today only when focused with no overlay (`shared/components/overlayPresence.ts`, counted by `BottomSheet`/`ConfirmationDialog`, plus the date picker). Tests `widgetLink.test.ts`, `widget-today.nav.test.tsx`. Zenfone 2026-09-30: warm tap at the Diary root Tomorrow → Today; from Profile stays on Profile, Diary keeps Tomorrow. Cold tap in the **dev build** opens the Expo dev launcher (dev-client behavior); cold start in a release build is the user's device check.
- [x] T6 Widget JSX (DS-14, landed in T3) + picker preview `assets/widget-calories-left-preview.png` (Roboto, 1,731 kcal left) + en/pt-PT picker label and description (`plugins/withWidgetStrings.js`; APK resources checked with `aapt2`). Zenfone reinstall: the placed widget kept working (1,354 kcal left).
- [ ] Device check: the user's. Open: cold-start tap in a release build (the dev build opens the Expo dev launcher), the widget after local midnight (≤ 30 min, DATA-22), pt-PT picker text and widget on a pt-PT phone, the picker preview.

## Nutrient details (user-requested, 2026-09-30)

Status: **agent work done; device check and pt-PT review are the user's** · Spec: SCOPE-01/06/10, DATA-20/21 (+ DATA-04/05/06/16/17), PROV-14, UX-02/05/06/08/15/21, DS-08/09, NAV-06 · Same working rules as M9: in-session, no device tests, gate on `npm run check`.

### Tasks

- [x] T1 Specs (this commit).
- [x] T2 Catalog `src/domain/nutrition/nutrientCatalog.ts` + `dashboardNutrients.ts`; migration 4 (`004_nutrient_catalog.ts`: `food_nutrients`, `diary_entry_nutrients`, `dashboard_nutrients`, `dashboard_nutrients_open`) + `schema.sql` v4; `Nutrients.extra` / `NutrientTotals.extra` + `nutrientTotal`; foods (write/replace rows, salt↔sodium), diary (snapshot, edit scale/recompute, SQL per-meal totals, copy, undo), settings (DATA-21 get/set, open state); tests `nutrientCatalog.test.ts`, `repositories/__tests__/nutrients.test.ts`, migrations v1/v2/v3 → v4.
- [x] T3 USDA PROV-14 mapping (`usda/mapper.ts`: numbers → catalog units, IU vitamin D ÷ 40, Branded `labelNutrients` fallback, > 100 g bound), `PARSER_VERSION` 2; fixtures `synthetic-detail-catalog.json`, `synthetic-detail-branded-label.json`; captured-fixture expectations now include fibre. PROV-09 gap fixed: `refreshSavedFood` refreshes USDA as well as OFF, from Saved and Recent. Capture script keeps the PROV-14 numbers; the captured fixtures were not re-recorded (needs a USDA key).
- [x] T4 OFF PROV-14 mapping (`open-food-facts/mapper.ts`: `nutriments` keys in g → catalog units, `*_serving` fallback, > 100 g bound, `vitamin-b9` → `folates`, alcohol ignored), `PARSER_VERSION` 2; fixture `synthetic-product-catalog.json`; OFF refresh test in `food-search.queries.test.ts`.
- [x] T5 Food Detail / Edit entry Nutrition facts (UX-05/06): `components/NutritionFacts.tsx` (grouped, catalog order, scaled live, `<0.1` for tiny known amounts, spoken units), `formatNutrientAmount`; entry path scales the snapshot with `scaleNutrients`; `nutrients.*` strings en + pt-PT (28 names, 4 groups; pt-PT wording not yet reviewed by the user); tests in `FoodDetailScreen.test.tsx`, `format.test.ts`.
- [x] T6 Dashboard Nutrients (UX-21, UX-15, NAV-06): `DashboardNutrientsScreen.tsx` (`Shown` reorderable, hidden by group), route `/profile/dashboard-nutrients` + `routes.dashboardNutrients()`, Profile row `<n> shown` / `None`; shared `ReorderableSwitchRow` extracted from `SearchResultsGroup`; hooks `useDashboardNutrients` / `useSetDashboardNutrients` (+ open state for T7); tests `dashboard-nutrients.nav.test.tsx`, `ProfileScreen.test.tsx`.
- [x] T7 Diary chevron + nutrient panel (UX-02, DS-08): `components/NutrientPanel.tsx` (DATA-21 order, `nutrientTotal`, partial note in the a11y label, fade unless reduced motion), chevron in `DiaryDay` `Overview` (hidden with no visible nutrients; open state saved via `useSetDashboardNutrientsOpen`, optimistic); `PressableIcon` `expanded` state; tests in `DiaryScreen.test.tsx`.
- [x] T8 Custom food More nutrients (UX-08): collapsed disclosure in `CreateCustomFoodScreen.tsx`, grouped optional fields for 27 catalog nutrients (sodium derived from salt), per the entered serving, each bounded 0–1,000 g in its own unit (`customFoodNutrientMax`); `customFood.ts` form values `extra` + mapping; tests `customFood.test.ts`, `CreateCustomFoodScreen.test.tsx`.
- [ ] Device check: the user's (Diary chevron/panel, Dashboard nutrients drag, Food Detail list, custom food More nutrients, migration 4 on the existing phone DB).
- [ ] The user reviews the new pt-PT strings (`nutrients.*`, `dashboardNutrients.*`, `diaryNutrients.*`, `customFood.moreNutrients*`).

## Barcode scanning (user-requested, 2026-09-30)

Status: **agent work done; native rebuild + device check and pt-PT review are the user's** · Spec: SCOPE-01/10, NAV-02/03/04, DATA-17/24, PROV-15, UX-04/08/09/24, DS-09/10, ARCH-24 · Same working rules as M9: in-session, no device tests, gate on `npm run check`.

### Tasks

- [x] T1 Specs (this commit). User decisions: entry from Food Search + the `+` sheet; a custom food created from a scan keeps its barcode; lookup checks OFF and USDA, never a hidden or unavailable provider.
- [x] T2 `src/domain/food/barcode.ts` (check digit, UPC-E expansion, GTIN-14, display/USDA forms); migration 6 `006_food_barcode.ts` (column + index + OFF backfill) + `schema.sql` v6; `foodsRepository` `barcode` on read/create/upsert + `findByBarcode`; OFF/USDA mappers write `barcode` (USDA `gtinUpc`, `PARSER_VERSION` 3; captured Branded fixture gained its live `gtinUpc`). Tests `barcode.test.ts`, `migrations.test.ts`, `foods-diary.test.ts`, mapper tests.
- [x] T3 PROV-15 lookup `src/features/food-search/barcodeLookup.ts` (saved → visible + available remote providers in DATA-19 order; hidden, keyless or offline providers get no request; failures continue to the next provider); `UsdaClient.findBarcode` + `mapUsdaBarcodeSearch` (Branded search by UPC-A/GTIN-13, `gtinUpc` must match); `saveExternalCandidate` shared with Food Detail. Fixtures `captured/search-barcode-031200037206.json` (trimmed from the 2026-09-30 live check), `synthetic-search-barcode-mismatch.json`; tests `usda/__tests__/barcode.test.ts`, `barcodeLookup.test.ts`.
- [x] T4 `expo-camera` 57.0.6 + config plugin (no microphone) + iOS pt-PT `NSCameraUsageDescription` (`locales/ios/pt-PT.json`, Expo `locales`); `components/BarcodeCamera.tsx` (only expo-camera import; check digit filter, one code per scan), `screens/BarcodeScannerScreen.tsx` + route `/diary/barcode-scanner` + `routes.barcodeScanner` (UX-24 permission, unavailable, manual, looking-up, not-found, failed + Retry, hidden/offline notes, torch, haptic); Food Search scan icon + `scan` param (no autofocus); `+` sheet `Scan barcode` row (NAV-03: Food Search + scanner pushed); Create Custom Food `barcode` param + display row; `barcode.*` strings en + pt-PT; Jest `expoCameraMock.tsx`. Tests `BarcodeScannerScreen.test.tsx`, `barcode.nav.test.tsx`, `plugins/__tests__/cameraPermission.test.js`, updated UX-09 + route tests.
- [ ] The user reviews the new pt-PT strings (`barcode.*`, `addActions.scanBarcode`, `foodSearch.scanBarcode`, `customFood.barcode`).
- [ ] Device check: the user's (native rebuild needed; camera permission, scanning on both OSes, USDA 13/14-digit `gtinUpc` with a real key).

## M9 Hardening

Status: **awaiting user acceptance** (agent work done; T5 phone smoke test and the pt-PT review are the user's) · Start commit: `7a84bb7` · User instructions 2026-09-28: work in-session, no subagents, no Maestro or other device tests (gate on `npm run check`).

### Tasks

- [x] T1 Food Search section order + visibility, data and search (DATA-19, UX-18, UX-04): migration 2 `food_search_sections` + `schema.sql` v2, `src/domain/food/searchSections.ts` (Zod, default fallback, move/visibility helpers), `settingsRepository.get/setFoodSearchSections`, `useFoodSearchSections`/`useSetFoodSearchSections`; Food Search renders visible sections in the saved order, hidden remote sections send no requests, Saved dedupe only while Saved is visible, offline row above the first visible remote section; tests `searchSections.test.ts`, `migrations.test.ts`, `settings-goals.test.ts`, `seed.test.ts`, `FoodSearchScreen.test.tsx` (M9 extra).
- [x] T2 Food Databases `Search results` group (UX-18): `src/features/profile/components/SearchResultsGroup.tsx` on `FoodDatabasesScreen` — per-section switch + drag handle (UX-17 helpers) + a11y Move up/down, saves on each change, last visible switch disabled with helper; en + pt-PT; tests in `FoodDatabasesScreen.test.tsx`; test QueryClient now uses mutation `gcTime: 0` (`src/shared/testing/services.tsx`).
- [x] T3 pt-PT complete (315 keys, nothing untranslated) + user review sheet `docs/qa/M9/pt-PT-copy-review.md`; DS-11 code-level pass, no defects (contrast, scaling, labels, gesture alternatives); DS-13 device check deferred by the user. Evidence: `docs/qa/M9/a11y-and-ds13-2026-09-28.md`.
- [x] T4 ARCH-19 performance checks, code-level (no device profiling, per the user): indexes, SQL totals, debounce/cancel, paging, virtualized lists, worklet ruler, no sync SQLite all hold; 2 minor gaps logged. Evidence: `docs/qa/M9/performance-2026-09-28.md`.
- [ ] T5 Release-config builds + ROAD-04 smoke test on the user's phone: **handed to the user** (commands in the acceptance report below).
- [ ] T6 Maestro E2E suite: deferred by the user (includes the untested `7a84bb7` flow fixes).

### ROAD-02 checklist

- [x] Main specs implemented at code level: UX-18 `Search results` + DATA-19 (T1/T2), DS-11 (T3), ARCH-19 (T4); DS-13 and ARCH-18 device parts deferred by the user; ROAD-04 smoke test is the user's (T5)
- [x] `npm run check` green at the milestone boundary (80 suites / 538 tests, `9161e63`; later M9 commits are docs only)
- [x] M9 extra: hidden remote sections send no requests; sections render in the saved order (T1)
- [ ] The user reviews the pt-PT copy (sheet ready: `docs/qa/M9/pt-PT-copy-review.md`)
- [x] ARCH-19 performance checks run (code-level, T4)
- [ ] Release-config build passes the ROAD-04 smoke test
- [ ] Every ARCH-18 E2E flow green on both platforms (deferred by the user)

### Changelog (M9 finish checklist step 2)

- 0.2.0 (2026-12-01): backup export and import of the whole diary (SCOPE-14); barcode scan when creating custom foods and recipe ingredients; share and import recipes (DATA-29), with small serving multipliers kept; Open Kcal name and icon; Food Search uses a virtualized list; weight history is limited; weekly live check of the USDA and Open Food Facts APIs (POST-08).
- MVP feature-complete: Diary with a scrollable date strip and overview day chevrons, swipe-delete entries, dashboard item/meal copy, Quick Calories, custom foods + ruler, Food Search (My foods, Saved, Open Food Facts, USDA; 10 per page; section order and visibility set on Food Databases), USDA key flow, Profile (goals, meals, units, weight goal, weight history), en + pt-PT.

### Acceptance report (ROAD-03)

Built this milestone: Food Search section order + visibility (DATA-19 migration 2, UX-18 `Search results`, UX-04 wiring; hidden remote sections send no requests), pt-PT completeness + review sheet, DS-11 and ARCH-19 code-level passes. Per the user: no subagents, no device tests, no independent review round.

Left for the user:
1. Review the pt-PT copy: `docs/qa/M9/pt-PT-copy-review.md`.
2. Release-config smoke test on a phone (ROAD-04): `npx expo run:ios --configuration Release --device` or `npx expo run:android --variant release` with the phone connected. Then first launch → add Quick Calories → log an Open Food Facts food → go offline and log a saved food → relaunch and check the data persisted.
3. Maestro suite on both platforms (T6), including the untested `7a84bb7` flow fixes: deferred until the user wants it.

### Known gaps

- `m8-weight` native SIGSEGV on Android launch seen once, not reproduced.
- 2026-11-24 T9 (ARCH-19 / UX-18): Weight History reads are now paged (growing `LIMIT + 1`, 100 per page, same-day count in SQL) (this commit).
- 2026-11-24 T10 (ARCH-19 / UX-04): Food Search renders in a virtualized SectionList (sticky section labels) (this commit).

### Open questions

- None.


## Ingredient barcode scan (user-requested, 2026-10-14)

Status: **implemented; device check pending** · Spec: SCOPE-06/13, NAV-04, DATA-24, UX-04/24/26, PROV-15, POST-15 · Commit `ee34d4b`.

### Tasks

- [x] Promote the ingredient-scan part of POST-15 to MVP (SCOPE-13, UX-04 ingredient mode).
- [x] `barcodeScanner` / `createCustomFood` routes take an optional `ingredientDraftId` that retargets their outcomes to the recipe draft (NAV-04): found → Ingredient Detail; not found → Create Custom Food in ingredient mode, whose save opens Ingredient Detail.
- [x] Ingredient Search scan icon (Diary stack only); lookup unchanged (PROV-15), a custom food from a scan keeps the barcode (DATA-24).
- [x] Create Custom Food (create mode) scan icon (UX-24, SCOPE-06): found → Food Detail; not found → the form with the barcode kept.
- [x] Specs: UX-04/08/24/26, NAV-04, SCOPE-06/13, POST-15.
- [ ] Device check: scan from Ingredient Search (found and not found), scan icon in the New Food form, Back returns to Ingredient Search with the draft intact.

## App icon and display name (2026-10-14)

- Applied the approved white apple icon to the app and Android launcher assets; changed the launcher display name to Open Kcal, and removed the old product name from the widget fallback label. Package ID remains stable for updates. Obtainium continues to use the signed GitHub Release APK workflow (ROAD-06).
- 2026-11-24 T1 (SCOPE-14 / DATA-30–32 / NAV-11 / UX-29): Profile › Export & import. Export = `VACUUM INTO` a cache file + share sheet; import = pick → staged validation (9 checks, typed `reason`) → `Replace all data?` → StartupGate `replacing` swap with marker + safety copy, rollback and launch recovery. New: `src/data/db/transfer/`, `src/shared/files/fileTransfer.ts`, `src/shared/notices/appNotice.ts`, `DataTransferScreen`, `expo-sharing` / `expo-document-picker` / `expo-file-system` (pinned). Evidence: `npm run check` green, 829 tests (34 new: export, every DATA-31 reason, v1–v6 fixtures, DATA-32 rollback byte-for-byte, StartupGate replace, screen, end-to-end nav on real files). Deviation from plan D2 (now covered by DATA-32): a failed marker delete in step 7 rolls back (`importFailed`) instead of only logging (plan D2), so a later launch can't undo a completed import; safety copy and cache removal stay best-effort.
  - Known gaps: needs a native rebuild (3 new native modules, `npm run android` / `ios`); device check pending on both platforms (export → save to Files/Drive → reinstall → import; an export from an older build; cancel the share sheet and the picker; kill the app during `Importing…` → relaunch shows `importInterrupted` and the old data); `files.ts` / `fileTransfer.ts` run only on a device (Jest uses Node doubles).
