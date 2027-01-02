# ChoreQuest -- Commit & Governance Gate Feed

- **Generated (UTC)**: 2027-01-02T02:56:05Z
- **Parent Repo HEAD**: `1d963a25f4d975bdb8e4e62fb37454997d28e6bf`

## Live Workspace Status (git status -sb)
```text
## main...origin/main
```

## Latest Verification Gate Output (verify-project-state.ps1)
```text
[PASS] docs/project-state.json encoding is UTF-8 without BOM
[PASS] docs/project-state.json project metadata valid (ChoreQuest)
[PASS] docs/project-state.json backlog schema valid (7 items: done=7, in_progress=0, todo=0)
[PASS] docs/MASTER_ARCHITECTURE.md exists and is UTF-8 without BOM
[PASS] docs/MASTER_ARCHITECTURE.md has zero three-dash horizontal rule lines
[PASS] All 3 scripts/*.ps1 files use UTF-8 with BOM and pure 7-bit ASCII
[PASS] git ls-files clean: zero prohibited credential or keystore files tracked
[PASS] Governance docs secret scan clean (zero raw GCP keys, OAuth secrets, or Client IDs)
[PASS] All governance gates passed | Backlog summary: done=7 in_progress=0 todo=0
```

## Rolling Last 20 Commits

### 1d963a2 (2027-01-01T21:55:56-05:00)
**Subject**: chore(housekeeping): bump compileSdk to 36 and commit publish-update skill

```text
 .agents/skills/publish-update/SKILL.md | 49 ++++++++++++++++++++++++++++++++++
 app/build.gradle.kts                   |  2 +-
 docs/MASTER_ARCHITECTURE.md            |  6 ++---
 docs/project-state.json                |  4 +--
 gradle.properties                      |  1 +
 5 files changed, 56 insertions(+), 6 deletions(-)
```

### ff3be93 (2026-12-29T00:16:26-05:00)
**Subject**: Release v0.15 (versionCode 15): Parent GP/XP grants, Raid Ticket Vault, signed monthly earnings & Android 17 Pixel 6-10 readiness

```text
 PROJECT_CONTEXT.md          |  9 +++++----
 PUBLIC_SYNC_LOG.md          | 13 +++++++++++++
 UPGRADE_BACKLOG.md          | 19 ++++++++++---------
 app/build.gradle.kts        |  4 ++--
 docs/MASTER_ARCHITECTURE.md |  4 ++--
 docs/project-state.json     |  8 ++++----
 6 files changed, 36 insertions(+), 21 deletions(-)
```

### 15222b4 (2026-12-29T00:13:42-05:00)
**Subject**: chore(backlog): seed bl-007 Release v0.15 cut and family APK build

```text
 docs/project-state.json | 10 ++++++++++
 1 file changed, 10 insertions(+)
```

### 2ab2b03 (2026-12-28T23:46:56-05:00)
**Subject**: feat(android17): bl-003 Pixel 6-10 edge-to-edge, foldable adaptive layout, 16KB page alignment & alarm guards

```text
 app/build.gradle.kts                               |   4 +
 app/src/main/AndroidManifest.xml                   |   1 -
 .../java/com/family/chorequest/MainActivity.kt     |  42 ++++++++-
 .../notifications/ChoreReminderScheduler.kt        | 105 +++++++++++++++------
 .../com/family/chorequest/ui/DeviceLayoutPolicy.kt |  48 ++++++++++
 .../family/chorequest/ui/DeviceLayoutPolicyTest.kt |  60 ++++++++++++
 docs/MASTER_ARCHITECTURE.md                        |  15 ++-
 docs/project-state.json                            |   4 +-
 8 files changed, 239 insertions(+), 40 deletions(-)
```

### 71cab08 (2026-12-28T23:43:24-05:00)
**Subject**: feat(security,test): bl-002 add SheetSecuritySanitizer and JUnit domain/security verification

```text
 .../chorequest/data/SheetSecuritySanitizer.kt      |  58 ++++
 .../com/family/chorequest/data/SheetsRepository.kt | 138 ++++++----
 .../chorequest/data/SheetsRepositoryRaidTickets.kt |  13 +-
 .../data/ChoreQuestDomainAndSecurityTest.kt        | 298 +++++++++++++++++++++
 docs/MASTER_ARCHITECTURE.md                        |   6 +-
 docs/project-state.json                            |   6 +-
 6 files changed, 457 insertions(+), 62 deletions(-)
```

### a474994 (2026-12-28T23:38:31-05:00)
**Subject**: feat(finance): support signed net monthly earnings and goal breakdown (bl-006)

```text
 .../main/java/com/family/chorequest/data/Models.kt |  63 ++++
 .../com/family/chorequest/data/SheetsRepository.kt |   6 +-
 .../ui/components/MonthlyMoneyBreakdownCard.kt     | 345 +++++++++++++++++++++
 .../chorequest/ui/components/PlayerInfoDialog.kt   |  22 +-
 .../chorequest/ui/screens/ParentApprovalScreen.kt  |  14 +
 .../family/chorequest/ui/screens/StatusScreen.kt   |  57 ++--
 .../chorequest/data/SignedMonthlyEarningsTest.kt   | 181 +++++++++++
 docs/MASTER_ARCHITECTURE.md                        |   6 +-
 docs/project-state.json                            |   4 +-
 9 files changed, 646 insertions(+), 52 deletions(-)
```

### 329be2c (2026-12-28T23:34:24-05:00)
**Subject**: feat(raid): implement Boss Raid redeemable ticket vault (bl-005)

```text
 .../java/com/family/chorequest/MainActivity.kt     |  30 +-
 .../main/java/com/family/chorequest/data/Models.kt |  39 +-
 .../com/family/chorequest/data/SheetsRepository.kt |  85 ++-
 .../chorequest/data/SheetsRepositoryRaidTickets.kt | 385 +++++++++++++
 .../family/chorequest/ui/ChoreQuestViewModel.kt    | 106 +++-
 .../ui/ChoreQuestViewModelGrantsAndTickets.kt      | 308 +++++++++++
 .../ui/components/RaidTicketVaultComponents.kt     | 606 +++++++++++++++++++++
 .../chorequest/ui/screens/ParentApprovalScreen.kt  | 105 +++-
 .../family/chorequest/ui/screens/StatusScreen.kt   |  16 +
 .../family/chorequest/data/RaidTicketCodecTest.kt  | 117 ++++
 docs/MASTER_ARCHITECTURE.md                        |   6 +-
 docs/project-state.json                            |   4 +-
 12 files changed, 1772 insertions(+), 35 deletions(-)
```

### b37ed64 (2026-12-28T23:28:05-05:00)
**Subject**: feat(parent): implement direct GP & XP grant system (bl-004)

```text
 app/build.gradle.kts                               |   3 +
 .../java/com/family/chorequest/MainActivity.kt     |   6 +
 .../main/java/com/family/chorequest/data/Models.kt |  38 ++-
 .../com/family/chorequest/data/SheetsRepository.kt |  92 ++++++
 .../family/chorequest/ui/ChoreQuestViewModel.kt    |  22 +-
 .../ui/ChoreQuestViewModelGrantsAndTickets.kt      | 138 +++++++++
 .../ui/components/ParentGrantGpXpDialog.kt         | 328 +++++++++++++++++++++
 .../chorequest/ui/screens/ParentApprovalScreen.kt  |  43 ++-
 .../chorequest/data/ParentGrantCalculationTest.kt  | 178 +++++++++++
 docs/MASTER_ARCHITECTURE.md                        |   7 +-
 docs/project-state.json                            |   6 +-
 11 files changed, 844 insertions(+), 17 deletions(-)
```

### 5f0e594 (2026-12-28T23:22:39-05:00)
**Subject**: chore(backlog): seed bl-002..bl-006 future backlog specs in project-state.json

```text
 UPGRADE_BACKLOG.md               |  7 +++++-
 docs/MASTER_ARCHITECTURE.md      | 14 ++---------
 docs/project-state.json          | 50 ++++++++++++++++++++++++++++++++++++++++
 scripts/verify-project-state.ps1 | 10 +++++++-
 4 files changed, 67 insertions(+), 14 deletions(-)
```

### 0ec040e (2026-12-28T10:39:40-05:00)
**Subject**: fix(governance): keep PS 5.1 Continue around git fetch/pull in mirror sync

```text
 scripts/sync-gemini-spec.ps1 | 7 ++-----
 1 file changed, 2 insertions(+), 5 deletions(-)
```

### 6bd4850 (2026-12-28T10:39:05-05:00)
**Subject**: fix(governance): handle git stderr cleanly on PowerShell 5.1 during mirror push

```text
 scripts/sync-gemini-spec.ps1 | 12 +++++++++---
 1 file changed, 9 insertions(+), 3 deletions(-)
```

### 6989acf (2026-12-28T10:37:26-05:00)
**Subject**: fix(governance): inherit parent git author identity in mirror staging repo

```text
 scripts/sync-gemini-spec.ps1 | 6 ++++++
 1 file changed, 6 insertions(+)
```

### 96510e0 (2026-12-28T10:34:29-05:00)
**Subject**: chore(governance): Bootstrap Box 0 dual-agent architecture mirror & verification gates

```text
 .gitignore                       |  24 +-
 docs/MASTER_ARCHITECTURE.md      |  99 ++++++++
 docs/project-state.json          |  29 +++
 scripts/build_apk.ps1            |   2 +-
 scripts/sync-gemini-spec.ps1     | 524 +++++++++++++++++++++++++++++++++++++++
 scripts/verify-project-state.ps1 | 193 ++++++++++++++
 6 files changed, 867 insertions(+), 4 deletions(-)
```

### 106cc61 (2026-12-27T17:36:14-05:00)
**Subject**: docs: propagate v0.14 Google Cloud Console & OAuth collision rules to PUBLIC_SYNC_LOG

```text
 PROJECT_CONTEXT.md |  9 ++++++---
 PUBLIC_SYNC_LOG.md | 26 +++++++++++++++++++-------
 2 files changed, 25 insertions(+), 10 deletions(-)
```

### 66741b9 (2026-12-27T16:43:21-05:00)
**Subject**: Release v0.14 (versionCode 14): Direct OS AccountManager + GoogleAuthUtil auth (fixes Code 8 / 12500 without Web Client ID)

```text
 PUBLIC_SYNC_LOG.md                                 |   9 +-
 UPGRADE_BACKLOG.md                                 |   8 +-
 app/build.gradle.kts                               |   4 +-
 .../java/com/family/chorequest/MainActivity.kt     |  17 +-
 .../family/chorequest/data/GoogleAuthManager.kt    | 238 +++++++--------------
 .../java/com/family/chorequest/data/LocalPrefs.kt  |   7 +
 .../notifications/ParentNotificationWorker.kt      |   7 +-
 .../family/chorequest/ui/ChoreQuestViewModel.kt    | 167 ++++++---------
 8 files changed, 164 insertions(+), 293 deletions(-)
```

### d63ba86 (2026-12-27T16:24:43-05:00)
**Subject**: Release v0.13 (versionCode 13): Migrate to modern Identity AuthorizationClient (fixes Google Sign-In 12500)

```text
 PUBLIC_SYNC_LOG.md                                 |   9 +-
 UPGRADE_BACKLOG.md                                 |   8 +-
 app/build.gradle.kts                               |   4 +-
 .../java/com/family/chorequest/MainActivity.kt     |  11 +-
 .../family/chorequest/data/GoogleAuthManager.kt    | 246 +++++++++++++--------
 .../notifications/ParentNotificationWorker.kt      |   9 +-
 .../family/chorequest/ui/ChoreQuestViewModel.kt    | 147 ++++++++----
 7 files changed, 284 insertions(+), 150 deletions(-)
```

### 1d50f45 (2026-12-27T16:13:43-05:00)
**Subject**: Release v0.12 (versionCode 12): OAuth diagnostics, reward cancel alert sync, banked surplus choice

```text
 PUBLIC_SYNC_LOG.md                                 |  11 +-
 UPGRADE_BACKLOG.md                                 |  10 +-
 app/build.gradle.kts                               |   4 +-
 .../java/com/family/chorequest/MainActivity.kt     |  11 +-
 .../family/chorequest/data/GoogleAuthManager.kt    |  63 +++++-
 .../com/family/chorequest/data/SheetsRepository.kt |  40 +++-
 .../family/chorequest/ui/ChoreQuestViewModel.kt    | 129 ++++++++++--
 .../chorequest/ui/screens/ParentApprovalScreen.kt  | 226 +++++++++++++--------
 .../family/chorequest/ui/screens/StatusScreen.kt   | 101 ++++++++-
 9 files changed, 472 insertions(+), 123 deletions(-)
```

### 919f457 (2026-12-24T21:22:33-05:00)
**Subject**: Release v0.11 (versionCode 11): surplus banking, monthly rollover, goal approval, rebirth XP carryover & parent notifications

```text
 PROJECT_CONTEXT.md                                 |   7 +-
 PUBLIC_SYNC_LOG.md                                 |  33 +-
 UPGRADE_BACKLOG.md                                 |  57 +---
 app/build.gradle.kts                               |   7 +-
 .../java/com/family/chorequest/MainActivity.kt     |  13 +-
 .../java/com/family/chorequest/data/DemoData.kt    |   6 +-
 .../java/com/family/chorequest/data/LocalPrefs.kt  |  16 +
 .../main/java/com/family/chorequest/data/Models.kt | 102 +++++-
 .../com/family/chorequest/data/SheetsRepository.kt | 372 ++++++++++++++++++---
 .../notifications/ChoreReminderScheduler.kt        |  27 ++
 .../notifications/ParentNotificationWorker.kt      |  87 +++++
 .../family/chorequest/ui/ChoreQuestViewModel.kt    | 277 ++++++++++++---
 .../chorequest/ui/screens/ActiveChoreScreen.kt     |  13 +-
 .../ui/screens/CharacterCustomizerScreen.kt        |  12 +-
 .../chorequest/ui/screens/ParentApprovalScreen.kt  | 162 ++++++++-
 .../family/chorequest/ui/screens/StatusScreen.kt   | 220 ++++++++++--
 16 files changed, 1214 insertions(+), 197 deletions(-)
```

### ea730c7 (2026-12-24T19:15:04-05:00)
**Subject**: docs: queue v0.11 upgrades and add PUBLIC_SYNC_LOG.md for public branch tracking

```text
 PUBLIC_SYNC_LOG.md | 45 +++++++++++++++++++++++++++++++++++++++++++++
 UPGRADE_BACKLOG.md | 34 +++++++++++++++++++++++++++++++++-
 2 files changed, 78 insertions(+), 1 deletion(-)
```

### 10c497f (2026-12-21T09:25:52-05:00)
**Subject**: Release v0.10 (versionCode 10): weekly family upgrades & code check fixes

```text
 PROJECT_CONTEXT.md                                 |  94 +++----
 README.md                                          |  64 ++---
 UPGRADE_BACKLOG.md                                 |  48 +---
 app/build.gradle.kts                               |   4 +-
 .../java/com/family/chorequest/MainActivity.kt     |   3 +
 .../java/com/family/chorequest/data/DemoData.kt    |  31 ++-
 .../main/java/com/family/chorequest/data/Models.kt |  30 ++-
 .../com/family/chorequest/data/SheetsRepository.kt | 265 ++++++++++++++-----
 .../family/chorequest/ui/ChoreQuestViewModel.kt    | 120 ++++++---
 .../chorequest/ui/components/PlayerInfoDialog.kt   |   2 +-
 .../ui/screens/CharacterCustomizerScreen.kt        |  11 +-
 .../chorequest/ui/screens/ParentApprovalScreen.kt  |   2 +-
 .../chorequest/ui/screens/QuestBoardScreen.kt      | 282 +++++++++++++++++----
 .../family/chorequest/ui/screens/StatusScreen.kt   |  45 +++-
 apps-script/weekly_rollover.gs                     | 113 ++++++---
 scripts/build_apk.ps1                              |  20 ++
 16 files changed, 780 insertions(+), 354 deletions(-)
```

