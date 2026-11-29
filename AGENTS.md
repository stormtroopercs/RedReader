# MaterialReader — Project Context

Upstream RedReader fork. The app is **MaterialReader** (package / applicationId
`com.stormtroopercs.materialreader`; the repo directory is still `RedReader`).

## Overview
The modernization goal — a fully Compose app: 100% Kotlin (0 Java), every screen an
in-app Navigation 3 route on `MainActivityCompose`, Hilt DI, single Gradle module, the
legacy Activity/Fragment stack deleted, no feature loss — is **done**.

Current work is the UI redesign per the design basis below (swipe feed, community pill,
feed chrome, inline comment media, collapsible threads, onboarding — shipped through
2026-09) plus feature-parity gaps (post and comment **listing pagination is not
implemented** — no after-cursor/`loadMore` in the listing ViewModels).

Work method per surface: port to Compose → re-point callers → verify
(compile/assemble/unit/connected + on-device) → delete the legacy code in the same
increment.

History and detailed state live in the local wiki (`../wiki`, outside this git tree):
`concepts/status.md` (current state), `concepts/activity-retirement-cutover.md` (legacy
retirement history), `concepts/compose-migration-plan.md` (the plan),
`concepts/deep-link-extras.md` (deep-link map). Do not re-narrate history here.

## Branch
**`main`** — the primary development branch and repository default (created 2026-08-30
at the then-tip of `dev`, which is retained). CI and the auto-release pipeline track
`main`.

## UI design basis (user-directed 2026-08-27)
The look and feel mimics a Material-3 / Material-You social-feed reference client; the
authoritative spec + dump paths are in **`../wiki/concepts/ui-design-basis.md`** — read
it before touching any UI. Keep RedReader's own theming
(`compose/theme/ComposeTheme.kt`: user accent + Light / Dark / Night-LowContrast /
UltraBlack): mimic structure, layout, and behaviour — not the reference's palette.
**Never replicate** the reference's monetization / ads / IAP / Firebase components.

Known deviation (2026-09-09): the design basis's pinned comment-navigation chip row was
replaced with a top-right overflow menu in the comment thread.

**Naming rule (user directive):** the reference app's product name never appears in this
repo's commit messages, source, or docs. Refer to the patterns by component role (the
swipe feed, the community pill, the card list, the fast scroller) and to the dump as
"the design basis". The dump lives outside the git tree and is never committed here.

## Tech Stack
Authoritative source: `gradle/libs.versions.toml`. Current (2026-11-29):

| Component | Version |
|---|---|
| Kotlin | 2.4.20 |
| AGP | 9.4.0 (never downgrade below the 9.x series) |
| Compose BOM | 2026.09.00 |
| Navigation | Navigation 3 (1.1.7) |
| compileSdk / targetSdk / minSdk | 37 / 37 / 23 |
| Hilt / Room / OkHttp | 2.60.1 / 2.8.5 / 5.5.0 |

## Architecture
Single Gradle module (`rootProject.name = MaterialReader`; no `include()` in
`settings.gradle.kts`). `core/` and `feature/` at the repo root are **untracked**
leftover scaffolding from the paused modularization attempt
(`docs/Modernization-Plan.md`) — not part of the build.

Production code is under `src/main/java/com/stormtroopercs/materialreader/`:
- `activities/` — `MainActivityCompose` (launcher, the only Activity) + `BaseActivity`
- `navigation/` — Navigation 3 setup, screen composables, ViewModels
- `compose/` — Compose components, screens, prefs, theme, net layer
- `di/`, `database/`, `repository/` — Hilt modules, Room
  (`database/MaterialReaderDatabase`; schema exported to `src/main/res/db/`), repositories
- `reddit/`, `cache/`, `http/`, `account/`, `jsonwrap/` — Reddit model + URL layer,
  HTTP cache, OAuth/accounts, JSON wrapper
- `fragments/` — the live dialog fragments shown over the Compose host (ReportDialog,
  properties dialogs, …)
- `views/`, `adapters/` — the few legacy Views still used from Compose (GIFView,
  LinkifiedTextView, video view, …)

## Navigation 3
Nav 2 (NavController/NavHost) was fully removed; everything uses `androidx.navigation3.*`.

Key files:
- `navigation/Screens.kt` — 24 `@Serializable` `NavKey` routes (Main, Settings, Explore,
  PostList, CommentList, UserProfile, Inbox, PostSubmit, SubredditSearch, Community,
  Subreddits, CommentReply, CommentEdit, PMSend, RedditTerms, Changelog, BugReport,
  WebViewRoute, HtmlView, OAuthLogin, Accounts, Album, VideoPlayer, Image); `BugReport`
  is a child of the Settings top level
- `navigation/NavigationState.kt` / `Navigator.kt` — per-top-level back stacks +
  navigate/goBack
- `navigation/AppNavigation.kt` — `AppNavGraph(navigationState)` (entryProvider + `NavDisplay`)
- `activities/MainActivityCompose.kt` — launcher; owns `NavigationState` (system back via
  `baseActivityOnBackPressed`/`baseActivityMustInterceptBack`), cold-start deep links,
  the `ACTION_SEND` share intent, and external VIEW-intent deep links
  (`handleExternalViewIntent`: `redreader://` → OAuth `completeLogin`, otherwise
  `LinkHandler.onLinkClicked` → `finish()`). Deep-link route-name + extra `const val`s
  live on its companion; the pure route→destination mapping lives in
  `navigation/DeepLinkMapping.kt` (unit-tested via `DeepLinkMappingTest`; full map in
  `../wiki/concepts/deep-link-extras.md`).

Pattern:
```kotlin
NavDisplay(
    backStack = navigationState.backStack,
    onBack = { navigator.goBack() },
    entryDecorators = listOf(
        rememberSaveableStateHolderNavEntryDecorator(),
        rememberViewModelStoreNavEntryDecorator()  // ViewModel scoping per NavEntry
    ),
    entryProvider = entryProvider {
        entry<Main> { /* ... */ }
    }
)
```

ViewModels: `hiltViewModel` from `androidx.hilt.navigation.compose.hiltViewModel`
(`hilt-navigation-compose`) — the `androidx.hilt.lifecycle.viewmodel.compose` package
does **not** exist; don't re-introduce it.

## Conventions
- Commit per logical section (per surface/increment), not per file; AGENTS.md in its own
  commit.
- No dead weight in the repo: legacy classes, layouts, and prefs XML are deleted in the
  same increment that re-points their callers.
- Formatting: the whole tree is Spotless/ktlint-formatted and CI gates on
  `spotlessCheck` — run `./gradlew spotlessApply` before committing. CI runs
  `assembleDebug`/`assembleRelease`, `pmd`, `checkstyle`, `lint`, `spotlessCheck`, and
  `test`; `justfile precommit` mirrors the local gates.
- Unit suite: 261 tests across 34 files (plain JUnit + Robolectric). The connected
  (`androidTest`) suite is 6 screen tests + `StartupBenchmark`; its manifest
  (`src/androidTest/AndroidManifest.xml`) disables the inherited
  `androidx.startup.InitializationProvider` node (`android:enabled="false"`) — the
  startup classes are packaged only into the app under test, so without this the test
  process dies in `installContentProviders`. The 3 `StartupBenchmark` macro tests always
  fail on an emulator/debuggable build (the benchmark lib's `EMULATOR DEBUGGABLE
  NOT-SELF-INSTRUMENTING` guard) — the real connected baseline is the non-benchmark
  tests passing.
