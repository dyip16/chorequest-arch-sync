# ChoreQuest -- Master Architecture & Dual-Agent Governance Specification

> **Repository**: Private Family Edition (`E:\Antigravity Projects\chorequest` -> `https://github.com/dyip16/chorequest.git`, branch `main`)
> **Public Architecture Mirror**: Zero-source telemetry snapshot published via `scripts/sync-gemini-spec.ps1` to `https://github.com/dyip16/chorequest-arch-sync.git`
> **Last Updated**: 2026-12-28 (`v0.14` / `versionCode = 14`)

## 1. System Overview & Core Product Scope

ChoreQuest is a native Android 1990s SNES / *Earthbound*-inspired family chore RPG application backed by a **Parent-owned Google Drive Spreadsheet** (`Google Sheets API v4` + `Google Drive API v3`) shared across Parent, Spouse, and Children Google accounts.

Core functional capabilities:
- **Quest Board & Task Reservations**: Kids claim chores with check-before-write reservation guards (`Quests` tab), weekly completion locks with idempotent Monday rollovers, seasonal chore filtering, and priority sorting (`WK BONUS`, `$ EARNED`, `TIME`).
- **Parent Approval, Direct GP/XP Grants & Proof Verification**: Kids submit completed chores (with optional Drive-hosted proof photos); parents approve, auto-approve their own chores, send chores back for redo, or grant direct single/multi-member GP & XP bonuses (`SEND GP / XP`) with fresh-snapshot check-before-write concurrency guards and `GIFT-<UUID>` audit rows in `Submissions` (excluded from weekly chore counts, USD earnings, and battle queues).
- **RPG Progression, Battles & Boss Raid Ticket Vault**: Post-approval monster encounters across 5 tiers, weekly cooperative Boss Raids (with optional attached `Bonus GP/XP per Kid` in `BossRaid!L2:M2`), an auto-healing `RaidTickets` sheet tab (`A1:M1`) that idempotently mints redeemable family loot tickets on boss defeat, weekly rollover, or manual boss reset (plus Parent backfill, kid `ASK TO REDEEM` alerts, Parent redemption with deferred/immediate GP/XP distribution, and collapsible redeemed trophy history), 64x64 pixel-art avatar customization, Level 10 Rebirth with XP carryover, and GP reward redemptions.
- **Unified Financial Waterfall**: Signed monthly earnings (preserving negative balances and accounting formats without zero-clamping) flow deterministically through Deficit Paydown -> Monthly Allotment -> Active Long-Term Goal -> `BankedNextMonth` surplus, surfaced via a 4-metric `MonthlyMoneyBreakdownCard` (on `StatusScreen`, `PlayerInfoDialog`) and `FamilyMonthlyEarningsGoalTrackerCard` (on `ParentApprovalScreen`), with automatic 1st-of-month rollover, per-player Goal Request approval, and kid surplus allocation choices.
- **Parent Notifications & OTA Updates**: Shared `Notifications` tab (`ACTIVE` -> `ARCHIVED` with 90-day auto-prune), ~15-minute `WorkManager` background polling (`ParentNotificationWorker`), and in-app Google Drive OTA APK updates (`AppUpdateManager` + `PackageReplacedReceiver`).

## 2. Discovered Tech Stack & Repository Baseline

- **Primary Language**: Kotlin `2.0.20` (JVM target `17`, `kotlin.code.style=official`)
- **UI Framework**: Jetpack Compose (`androidx.compose:compose-bom:2024.09.00`, Material 3, Material Icons Extended, custom Compose `Canvas` pixel-art sprites and chiptune audio synthesis)
- **Build System**: Gradle `8.7` (Kotlin DSL) + Android Gradle Plugin `8.5.2` (`android.useAndroidX=true`, `android.nonTransitiveRClass=true`)
- **Current Android SDK Levels**:
  - `compileSdk = 35`
  - `targetSdk = 35`
  - `minSdk = 26`
  - `applicationId = "com.family.chorequest"`
  - `versionName = "0.14"` / `versionCode = 14` (strict 1-to-1 versioning rule)
- **Google Auth, Sheets & Drive Integration**:
  - `com.google.android.gms:play-services-auth:21.2.0` via native Android OS `AccountManager.newChooseAccountIntent("com.google")` + `GoogleAuthUtil.getToken` + `UserRecoverableAuthException` consent recovery (`spreadsheets` + `drive` OAuth2 scopes; zero hardcoded OAuth client IDs in source)
  - `com.squareup.okhttp3:okhttp:4.12.0` for direct Google Sheets API v4 & Google Drive API v3 REST calls
  - `org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3` & `kotlinx-coroutines-android:1.8.1`
  - `io.coil-kt:coil-compose:2.7.0` for authenticated proof-photo rendering
  - `androidx.work:work-runtime-ktx:2.9.1` for periodic background Parent notifications
- **Repository Directory Map & Source Baseline**:
  - `app/src/main/java/com/family/chorequest/` (39 `.kt` source files across `audio/`, `data/`, `notifications/`, `pixel/`, `ui/`, `ui/components/`, `ui/screens/`, `updater/`, including modular companions `data/SheetSecuritySanitizer.kt`, `data/SheetsRepositoryRaidTickets.kt`, `ui/DeviceLayoutPolicy.kt`, `ui/ChoreQuestViewModelGrantsAndTickets.kt`, `ui/components/ParentGrantGpXpDialog.kt`, `ui/components/RaidTicketVaultComponents.kt`, and `ui/components/MonthlyMoneyBreakdownCard.kt`)
  - `app/src/test/java/com/family/chorequest/` (5 JUnit 4.13.2 unit-test files: `data/ChoreQuestDomainAndSecurityTest.kt` [8 tests], `data/ParentGrantCalculationTest.kt` [7 tests], `data/RaidTicketCodecTest.kt` [6 tests], `data/SignedMonthlyEarningsTest.kt` [7 tests], and `ui/DeviceLayoutPolicyTest.kt` [6 tests]; 34 total test cases)
  - `app/src/main/res/` (7 Android XML resource files)
  - `apps-script/weekly_rollover.gs` (157 lines, Google Apps Script helper)
  - `docs/` (`MASTER_ARCHITECTURE.md`, `project-state.json`)
  - `scripts/` (`build_apk.ps1`, `verify-project-state.ps1`, `sync-gemini-spec.ps1`)
  - **Known Monoliths (`> 800` lines — require targeted reads)**:
    - `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt` (2,106 lines; `> 2,000` lines — split new self-contained subsystems into companion files)
    - `app/src/main/java/com/family/chorequest/data/SheetsRepository.kt` (1,349 lines)
    - `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt` (1,310 lines)
    - `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt` (894 lines)
    - `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt` (862 lines)
- **CLI Verification & Build Commands**:
  - Fast governance & security gate (`< 3s`, zero compiler build): `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/verify-project-state.ps1`
  - Architecture mirror publish: `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/sync-gemini-spec.ps1`
  - Unit tests & Kotlin compile: `testDebugUnitTest :app:compileDebugKotlin` via portable Gradle `8.7` + JDK `17` under `%LOCALAPPDATA%\ChoreQuestTools` (JUnit 4.13.2 suite in `app/src/test/`).
  - Manual APK build (run ONLY when explicitly requested, never during bootstrap/seeding): `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/build_apk.ps1`

## 3. Hardware & OS Compatibility Locks

- **Target OS & Installed Local SDK Baseline**: **Android 17 compatibility** (`API 37` target readiness when SDK 36/37 are installed locally). Local SDK inspection under `%LOCALAPPDATA%\Android\Sdk\platforms` found `android-35` only, so `compileSdk = 35` / `targetSdk = 35` / `minSdk = 26` is preserved for offline Gradle compatibility until `android-36` is installed locally.
- **Target Hardware Matrix**: Google **Pixel 6, 6a, 6 Pro, 7, 7a, 7 Pro, 8, 8a, 8 Pro, 9, 9a, 9 Pro / XL / Fold, and Pixel 10 series** (`arm64-v8a`, Tensor G1 through Tensor G5).
- **16 KB ELF Page Alignment Readiness**: `app/build.gradle.kts` sets `packaging { jniLibs { useLegacyPackaging = false } }` for Pixel 8/9/10 Tensor G3-G5 & Android 15-17 16 KB page-size compliance.
- **Display, Edge-to-Edge & Foldable/Multi-Window Invariants**:
  - `AndroidManifest.xml` removes rigid `android:screenOrientation="portrait"` from `.MainActivity`.
  - `ui/DeviceLayoutPolicy.kt` locks portrait orientation at runtime ONLY on compact slab phones (`smallestScreenWidthDp < 600` outside multi-window), allowing free rotation and unfolding on Pixel 9/10 Pro Fold (`>= 600dp`), tablets, and Android 17 multi-window sessions.
  - `MainActivity.kt` calls `enableEdgeToEdge` with dark transparent system bar styles and centers the interactive SNES RPG viewport inside `Modifier.widthIn(max = 620.dp).fillMaxSize()` with `safeDrawingPadding()` so window frames, camera cutouts, and bottom bars never clip or over-stretch.
- **Notifications & Alarms (Android 13-17)**:
  - `notifications/ChoreReminderScheduler.kt` enforces `PendingIntent.FLAG_IMMUTABLE` on all PendingIntents, checks API 33+ `POST_NOTIFICATIONS` permission before posting notifications (including in `ChoreReminderReceiver`), and wraps `AlarmManager.setRepeating` with `SecurityException`-safe `setInexactRepeating` fallback for Android 14-17.

## 4. Security, Credential & Dual-Repo Isolation Invariants

- **Zero Secrets or Family PII in Tracked Repo or Public Mirror**:
  - Never commit or export OAuth client secrets (`GOCSPX-*`), GCP API keys (`AIza*`), OAuth Client IDs (`*.apps.googleusercontent.com`), Google Spreadsheet/Drive IDs, keystore files (`*.jks`, `*.keystore`, `*.p12`, `*.pem`), `google-services.json`, `.env*`, or family names/emails into Git or the `chorequest-arch-sync` public mirror.
- **Google Sheets Formula-Injection & Drive API Sanitization**:
  - `data/SheetSecuritySanitizer.kt` neutralizes spreadsheet formula/DDE payloads (`=`, `+`, `-`, `@`, `\t`, `\r` prefixed with `'`, while preserving pure signed numbers like `-12.50` and multi-line `\n` notes) across all `USER_ENTERED` user-text writes in `SheetsRepository.kt` and `SheetsRepositoryRaidTickets.kt`, escapes backslashes/single quotes in Drive v3 `q=` search literals, and enforces strict Drive resource ID allowlist validation (`^[A-Za-z0-9_-]{15,120}$`) before Drive file/folder REST calls.
- **Externalized Local Configuration**:
  - Environment-specific identifiers (`CHOREQUEST_SPREADSHEET_ID` in gitignored `local.properties`, local signing keystores, and `PRIVATE_CONFIG.local.md`) remain strictly untracked on disk so core source code stays cleanly separable from personal family data.
  - `scripts/sync-gemini-spec.ps1` enforces multi-pattern PII/secret redaction and a final pre-push secret scan before pushing to `chorequest-arch-sync`.
- **Workspace Isolation & Unified Governance**:
  - A single unified Gemini Macro System Architect governs both `E:\Antigravity Projects\chorequest` (`chorequest-arch-sync`, `com.family.chorequest`, broad `drive` scope for pre-existing family Drive assets/OTA) and the downstream git worktree `E:\Antigravity Projects\chorequest-public` (`chorequest-public-arch-sync`, `com.chorequest.publicapp`, narrow `drive.file` scope), merging shared core features one-way from `main` to `feat/public-multi-family`.
  - Tickets executed in `E:\Antigravity Projects\chorequest` must NEVER read, modify, or cross-contaminate `E:\Antigravity Projects\chorequest-public` unless explicitly authorized by the user.

## 5. Permanent Dual-Agent Governance Charter

ChoreQuest operates under a **Gemini Macro System Architect + Antigravity Local Executor** dual-agent model:

1. **Backlog Single Source of Truth**:
   - All engineering tickets are tracked in `docs/project-state.json` using sequential IDs (`bl-001`, `bl-002`, ...) with statuses `todo`, `in_progress`, or `done`.
2. **Two-Phase Box Execution**:
   - **Box 1 (Idempotent Fast Seeder)**: `SEED ONLY -- DO NOT EXECUTE YET` — records planned tickets in `docs/project-state.json` with `0` compiler builds.
   - **Box 2+ (Individual Execution Boxes)**: Implements one scoped ticket at a time, updates `docs/project-state.json` and `docs/MASTER_ARCHITECTURE.md` as needed, verifies gates, commits cleanly, and publishes the zero-source mirror.
3. **Token-Lean & Anti-Timeout Protocol**:
   - **Targeted Reads on Large Files (`> 800` lines)**: Read at most `<= 140` header lines plus `+-45` lines around target symbols; never read Line 1..EOF on monoliths.
   - **Monolith Decomposition Rule (`> 2,000` lines)**: Split new self-contained subsystems off files exceeding 2,000 lines (such as `ChoreQuestViewModel.kt`) into modular companion files rather than growing the monolith.
   - **Main-Agent CLI Execution Only**: Run all external binaries (`git`, `gh`, `powershell`, `pwsh`, `gradlew`, `npm`, `flutter`, `python`) directly in the main agent (never via subagents) and filter noisy output.
   - **Manual Packaging Only**: Heavy APK/AAB builds and device deployments are run only when explicitly requested.
   - **Strict File Encodings**:
     - `docs/project-state.json`, `docs/MASTER_ARCHITECTURE.md`, `.gitignore`, and source code: **UTF-8 without BOM**, `\n` LF line endings.
     - `scripts/*.ps1`: **UTF-8 with BOM** (`0xEF 0xBB 0xBF`) and **pure 7-bit ASCII characters only** so both Windows PowerShell 5.1 and PowerShell 7 parse cleanly.
4. **End-of-Ticket Mirror Publication**:
   - After committing and pushing to private `origin/main` (`https://github.com/dyip16/chorequest.git`) and confirming a clean `git status -sb`, run `scripts/sync-gemini-spec.ps1` to publish the sanitized zero-source telemetry snapshot to `https://github.com/dyip16/chorequest-arch-sync.git`.
