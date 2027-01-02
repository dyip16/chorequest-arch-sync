# ChoreQuest -- Zero-Source Codebase Specification

- **Generated (UTC)**: 2027-01-02T02:56:05Z
- **Parent Repo HEAD**: `1d963a2`

## Section 1 -- Build, SDK & Dependency Manifests

### `app/build.gradle.kts`
```kts
import java.util.Properties

plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
    id("org.jetbrains.kotlin.plugin.serialization")
}

val localProps = Properties().apply {
    val file = rootProject.file("local.properties")
    if (file.exists()) {
        file.inputStream().use { load(it) }
    }
}
val spreadsheetId = localProps.getProperty("CHOREQUEST_SPREADSHEET_ID", "")

android {
    namespace = "com.family.chorequest"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.family.chorequest"
        minSdk = 26
        targetSdk = 35
        versionCode = 15
        versionName = "0.15"

        // Loaded from local.properties (gitignored) so live Sheet IDs never enter Git
        buildConfigField(
            "String",
            "SPREADSHEET_ID",
            "\"$spreadsheetId\""
        )
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }

    buildFeatures {
        compose = true
        buildConfig = true
    }

    packaging {
        jniLibs {
            // 16 KB ELF page alignment readiness for Pixel 8/9/10 Tensor G3-G5 & Android 15-17
            useLegacyPackaging = false
        }
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
        }
    }
}

dependencies {
    val composeBom = platform("androidx.compose:compose-bom:2024.09.00")
    implementation(composeBom)
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    debugImplementation("androidx.compose.ui:ui-tooling")

    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.activity:activity-compose:1.9.2")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.6")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.6")

    // Google Sign-In & OAuth token for Google Sheets + Drive APIs
    implementation("com.google.android.gms:play-services-auth:21.2.0")

    // Networking & JSON
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")

    // Image loading for Drive photo proofs (with custom OAuth headers)
    implementation("io.coil-kt:coil-compose:2.7.0")

    // Periodic background polling (~15 min) for Parent push notifications
    implementation("androidx.work:work-runtime-ktx:2.9.1")

    // Local JVM unit tests
    testImplementation("junit:junit:4.13.2")
}
```

### `app/src/main/AndroidManifest.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />

    <uses-feature
        android:name="android.hardware.camera"
        android:required="false" />

    <queries>
        <package android:name="com.spotify.music" />
    </queries>

    <application
        android:name=".ChoreQuestApp"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.ChoreQuest">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.ChoreQuest">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>

        <receiver
            android:name=".notifications.ChoreReminderReceiver"
            android:exported="false" />

        <receiver
            android:name=".notifications.BootCompletedReceiver"
            android:exported="false">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
            </intent-filter>
        </receiver>

        <receiver
            android:name=".updater.PackageReplacedReceiver"
            android:exported="false">
            <intent-filter>
                <action android:name="android.intent.action.MY_PACKAGE_REPLACED" />
            </intent-filter>
        </receiver>

        <service
            android:name=".audio.SpotifyBridgeService"
            android:exported="false"
            android:label="Chore Quest Spotify Controls"
            android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE">
            <intent-filter>
                <action android:name="android.service.notification.NotificationListenerService" />
            </intent-filter>
        </service>
    </application>
</manifest>
```

### `build.gradle.kts`
```kts
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "2.0.20" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.20" apply false
    id("org.jetbrains.kotlin.plugin.serialization") version "2.0.20" apply false
}
```

### `gradle.properties`
```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
android.suppressUnsupportedCompileSdk=36
```

### `gradle/wrapper/gradle-wrapper.properties`
```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.7-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

### `settings.gradle.kts`
```kts
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "ChoreQuest"
include(":app")
```

### String Resource Keys (Values Omitted)
- `app/src/main/res/values/strings.xml`: app_name

## Section 2 -- Directory Map & File Line-Count Inventory

| File Path | Lines | Flag |
|---|---:|---|
| `.agents/skills/publish-update/SKILL.md` | 49 |  |
| `.gitignore` | 54 |  |
| `app/build.gradle.kts` | 103 |  |
| `app/proguard-rules.pro` | 16 |  |
| `app/src/main/AndroidManifest.xml` | 77 |  |
| `app/src/main/java/com/family/chorequest/audio/ChiptuneSfx.kt` | 137 |  |
| `app/src/main/java/com/family/chorequest/audio/SpotifyBridgeService.kt` | 291 |  |
| `app/src/main/java/com/family/chorequest/ChoreQuestApp.kt` | 15 |  |
| `app/src/main/java/com/family/chorequest/data/AppErrorHandler.kt` | 158 |  |
| `app/src/main/java/com/family/chorequest/data/DemoData.kt` | 97 |  |
| `app/src/main/java/com/family/chorequest/data/GoogleAuthManager.kt` | 115 |  |
| `app/src/main/java/com/family/chorequest/data/LocalPrefs.kt` | 98 |  |
| `app/src/main/java/com/family/chorequest/data/Models.kt` | 603 |  |
| `app/src/main/java/com/family/chorequest/data/SheetSecuritySanitizer.kt` | 58 |  |
| `app/src/main/java/com/family/chorequest/data/SheetsRepository.kt` | 1649 | [MONOLITH >800L] |
| `app/src/main/java/com/family/chorequest/data/SheetsRepositoryRaidTickets.kt` | 376 |  |
| `app/src/main/java/com/family/chorequest/MainActivity.kt` | 787 |  |
| `app/src/main/java/com/family/chorequest/notifications/ChoreReminderScheduler.kt` | 393 |  |
| `app/src/main/java/com/family/chorequest/notifications/ParentNotificationWorker.kt` | 87 |  |
| `app/src/main/java/com/family/chorequest/pixel/MonsterSpriteCanvas.kt` | 584 |  |
| `app/src/main/java/com/family/chorequest/pixel/PixelBackgroundCanvas.kt` | 302 |  |
| `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt` | 1363 | [MONOLITH >800L] |
| `app/src/main/java/com/family/chorequest/pixel/PixelIconCanvas.kt` | 124 |  |
| `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt` | 320 |  |
| `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt` | 2348 | [MONOLITH >800L] |
| `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModelGrantsAndTickets.kt` | 446 |  |
| `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt` | 211 |  |
| `app/src/main/java/com/family/chorequest/ui/components/ColorWheelDialog.kt` | 263 |  |
| `app/src/main/java/com/family/chorequest/ui/components/ErrorDialog.kt` | 152 |  |
| `app/src/main/java/com/family/chorequest/ui/components/MonthlyMoneyBreakdownCard.kt` | 345 |  |
| `app/src/main/java/com/family/chorequest/ui/components/ParentGrantGpXpDialog.kt` | 328 |  |
| `app/src/main/java/com/family/chorequest/ui/components/PlayerInfoDialog.kt` | 136 |  |
| `app/src/main/java/com/family/chorequest/ui/components/QuestReturnedDialog.kt` | 160 |  |
| `app/src/main/java/com/family/chorequest/ui/components/RaidTicketVaultComponents.kt` | 606 |  |
| `app/src/main/java/com/family/chorequest/ui/components/SpotifyMiniPlayer.kt` | 227 |  |
| `app/src/main/java/com/family/chorequest/ui/DeviceLayoutPolicy.kt` | 48 |  |
| `app/src/main/java/com/family/chorequest/ui/screens/ActiveChoreScreen.kt` | 378 |  |
| `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt` | 431 |  |
| `app/src/main/java/com/family/chorequest/ui/screens/MonsterBattleScreen.kt` | 203 |  |
| `app/src/main/java/com/family/chorequest/ui/screens/MonsterTierSelectScreen.kt` | 162 |  |
| `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt` | 1027 | [MONOLITH >800L] |
| `app/src/main/java/com/family/chorequest/ui/screens/QuestBoardScreen.kt` | 722 |  |
| `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt` | 930 | [MONOLITH >800L] |
| `app/src/main/java/com/family/chorequest/updater/AppUpdateManager.kt` | 97 |  |
| `app/src/main/res/drawable/ic_launcher_background.xml` | 7 |  |
| `app/src/main/res/drawable/ic_launcher_foreground.xml` | 18 |  |
| `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml` | 5 |  |
| `app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml` | 5 |  |
| `app/src/main/res/values/strings.xml` | 3 |  |
| `app/src/main/res/values/themes.xml` | 7 |  |
| `app/src/main/res/xml/file_paths.xml` | 5 |  |
| `app/src/test/java/com/family/chorequest/data/ChoreQuestDomainAndSecurityTest.kt` | 298 |  |
| `app/src/test/java/com/family/chorequest/data/ParentGrantCalculationTest.kt` | 178 |  |
| `app/src/test/java/com/family/chorequest/data/RaidTicketCodecTest.kt` | 117 |  |
| `app/src/test/java/com/family/chorequest/data/SignedMonthlyEarningsTest.kt` | 181 |  |
| `app/src/test/java/com/family/chorequest/ui/DeviceLayoutPolicyTest.kt` | 60 |  |
| `apps-script/weekly_rollover.gs` | 176 |  |
| `build.gradle.kts` | 6 |  |
| `docs/MASTER_ARCHITECTURE.md` | 97 |  |
| `docs/project-state.json` | 89 |  |
| `gradle.properties` | 5 |  |
| `gradle/wrapper/gradle-wrapper.properties` | 7 |  |
| `PROJECT_CONTEXT.md` | 42 |  |
| `PUBLIC_SYNC_LOG.md` | 90 |  |
| `README.md` | 32 |  |
| `scripts/build_apk.ps1` | 20 |  |
| `scripts/sync-gemini-spec.ps1` | 533 |  |
| `scripts/verify-project-state.ps1` | 201 |  |
| `settings.gradle.kts` | 18 |  |
| `UPGRADE_BACKLOG.md` | 41 |  |

## Section 3 -- Cross-File Dependency & Blast-Radius Index

- `app/src/main/java/com/family/chorequest/audio/ChiptuneSfx.kt` | outbound=0 | inbound=3
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModelGrantsAndTickets.kt`, `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt`
- `app/src/main/java/com/family/chorequest/audio/SpotifyBridgeService.kt` | outbound=0 | inbound=3
  - Inbound callers: `app/src/main/java/com/family/chorequest/ChoreQuestApp.kt`, `app/src/main/java/com/family/chorequest/MainActivity.kt`, `app/src/main/java/com/family/chorequest/ui/components/SpotifyMiniPlayer.kt`
- `app/src/main/java/com/family/chorequest/ChoreQuestApp.kt` | outbound=3 | inbound=0
  - Outbound: `app/src/main/java/com/family/chorequest/audio/SpotifyBridgeService.kt`, `app/src/main/java/com/family/chorequest/data/AppErrorHandler.kt`, `app/src/main/java/com/family/chorequest/notifications/ChoreReminderScheduler.kt`
- `app/src/main/java/com/family/chorequest/data/AppErrorHandler.kt` | outbound=0 | inbound=4
  - Inbound callers: `app/src/main/java/com/family/chorequest/ChoreQuestApp.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`, `app/src/main/java/com/family/chorequest/ui/components/ErrorDialog.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt`
- `app/src/main/java/com/family/chorequest/data/DemoData.kt` | outbound=0 | inbound=1
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`
- `app/src/main/java/com/family/chorequest/data/GoogleAuthManager.kt` | outbound=0 | inbound=2
  - Inbound callers: `app/src/main/java/com/family/chorequest/notifications/ParentNotificationWorker.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`
- `app/src/main/java/com/family/chorequest/data/LocalPrefs.kt` | outbound=0 | inbound=2
  - Inbound callers: `app/src/main/java/com/family/chorequest/notifications/ParentNotificationWorker.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`
- `app/src/main/java/com/family/chorequest/data/Models.kt` | outbound=0 | inbound=20
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`, `app/src/main/java/com/family/chorequest/notifications/ChoreReminderScheduler.kt`, `app/src/main/java/com/family/chorequest/notifications/ParentNotificationWorker.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelIconCanvas.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModelGrantsAndTickets.kt`, `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/MonthlyMoneyBreakdownCard.kt`, `app/src/main/java/com/family/chorequest/ui/components/ParentGrantGpXpDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/PlayerInfoDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/QuestReturnedDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/RaidTicketVaultComponents.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ActiveChoreScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/MonsterBattleScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/MonsterTierSelectScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/QuestBoardScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt`
- `app/src/main/java/com/family/chorequest/data/SheetSecuritySanitizer.kt` | outbound=0 | inbound=0
- `app/src/main/java/com/family/chorequest/data/SheetsRepository.kt` | outbound=0 | inbound=2
  - Inbound callers: `app/src/main/java/com/family/chorequest/notifications/ParentNotificationWorker.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`
- `app/src/main/java/com/family/chorequest/data/SheetsRepositoryRaidTickets.kt` | outbound=0 | inbound=1
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModelGrantsAndTickets.kt`
- `app/src/main/java/com/family/chorequest/MainActivity.kt` | outbound=19 | inbound=2
  - Outbound: `app/src/main/java/com/family/chorequest/audio/SpotifyBridgeService.kt`, `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelIconCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`, `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/ErrorDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/PlayerInfoDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/QuestReturnedDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/SpotifyMiniPlayer.kt`, `app/src/main/java/com/family/chorequest/ui/DeviceLayoutPolicy.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ActiveChoreScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/MonsterBattleScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/MonsterTierSelectScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/QuestBoardScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/notifications/ChoreReminderScheduler.kt`, `app/src/main/java/com/family/chorequest/updater/AppUpdateManager.kt`
- `app/src/main/java/com/family/chorequest/notifications/ChoreReminderScheduler.kt` | outbound=2 | inbound=3
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/MainActivity.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/ChoreQuestApp.kt`, `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`, `app/src/main/java/com/family/chorequest/updater/AppUpdateManager.kt`
- `app/src/main/java/com/family/chorequest/notifications/ParentNotificationWorker.kt` | outbound=4 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/GoogleAuthManager.kt`, `app/src/main/java/com/family/chorequest/data/LocalPrefs.kt`, `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/data/SheetsRepository.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`
- `app/src/main/java/com/family/chorequest/pixel/MonsterSpriteCanvas.kt` | outbound=0 | inbound=4
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt`, `app/src/main/java/com/family/chorequest/ui/screens/MonsterBattleScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt`
- `app/src/main/java/com/family/chorequest/pixel/PixelBackgroundCanvas.kt` | outbound=0 | inbound=3
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/components/PlayerInfoDialog.kt`, `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt`
- `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt` | outbound=1 | inbound=8
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`, `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/PlayerInfoDialog.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ActiveChoreScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/MonsterBattleScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/QuestBoardScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt`
- `app/src/main/java/com/family/chorequest/pixel/PixelIconCanvas.kt` | outbound=1 | inbound=2
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`, `app/src/main/java/com/family/chorequest/ui/screens/QuestBoardScreen.kt`
- `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt` | outbound=0 | inbound=17
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`, `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/ColorWheelDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/ErrorDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/MonthlyMoneyBreakdownCard.kt`, `app/src/main/java/com/family/chorequest/ui/components/ParentGrantGpXpDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/PlayerInfoDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/QuestReturnedDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/RaidTicketVaultComponents.kt`, `app/src/main/java/com/family/chorequest/ui/components/SpotifyMiniPlayer.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ActiveChoreScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/MonsterBattleScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/MonsterTierSelectScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/QuestBoardScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt`
- `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt` | outbound=10 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/audio/ChiptuneSfx.kt`, `app/src/main/java/com/family/chorequest/data/AppErrorHandler.kt`, `app/src/main/java/com/family/chorequest/data/DemoData.kt`, `app/src/main/java/com/family/chorequest/data/GoogleAuthManager.kt`, `app/src/main/java/com/family/chorequest/data/LocalPrefs.kt`, `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/data/SheetsRepository.kt`, `app/src/main/java/com/family/chorequest/notifications/ChoreReminderScheduler.kt`, `app/src/main/java/com/family/chorequest/notifications/ParentNotificationWorker.kt`, `app/src/main/java/com/family/chorequest/updater/AppUpdateManager.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModelGrantsAndTickets.kt` | outbound=3 | inbound=0
  - Outbound: `app/src/main/java/com/family/chorequest/audio/ChiptuneSfx.kt`, `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/data/SheetsRepositoryRaidTickets.kt`
- `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt` | outbound=5 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/audio/ChiptuneSfx.kt`, `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/MonsterSpriteCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/components/ColorWheelDialog.kt` | outbound=1 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt`
- `app/src/main/java/com/family/chorequest/ui/components/ErrorDialog.kt` | outbound=2 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/AppErrorHandler.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/components/MonthlyMoneyBreakdownCard.kt` | outbound=2 | inbound=2
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt`
- `app/src/main/java/com/family/chorequest/ui/components/ParentGrantGpXpDialog.kt` | outbound=2 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt`
- `app/src/main/java/com/family/chorequest/ui/components/PlayerInfoDialog.kt` | outbound=4 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelBackgroundCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/components/QuestReturnedDialog.kt` | outbound=2 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/components/RaidTicketVaultComponents.kt` | outbound=2 | inbound=2
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt`, `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt`
- `app/src/main/java/com/family/chorequest/ui/components/SpotifyMiniPlayer.kt` | outbound=2 | inbound=2
  - Outbound: `app/src/main/java/com/family/chorequest/audio/SpotifyBridgeService.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`, `app/src/main/java/com/family/chorequest/ui/screens/ActiveChoreScreen.kt`
- `app/src/main/java/com/family/chorequest/ui/DeviceLayoutPolicy.kt` | outbound=0 | inbound=1
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/screens/ActiveChoreScreen.kt` | outbound=4 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`, `app/src/main/java/com/family/chorequest/ui/components/SpotifyMiniPlayer.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt` | outbound=5 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelBackgroundCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`, `app/src/main/java/com/family/chorequest/ui/components/ColorWheelDialog.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/screens/MonsterBattleScreen.kt` | outbound=4 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/MonsterSpriteCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/screens/MonsterTierSelectScreen.kt` | outbound=2 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt` | outbound=7 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/AppErrorHandler.kt`, `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/MonsterSpriteCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`, `app/src/main/java/com/family/chorequest/ui/components/MonthlyMoneyBreakdownCard.kt`, `app/src/main/java/com/family/chorequest/ui/components/ParentGrantGpXpDialog.kt`, `app/src/main/java/com/family/chorequest/ui/components/RaidTicketVaultComponents.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/screens/QuestBoardScreen.kt` | outbound=4 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelIconCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt` | outbound=7 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/data/Models.kt`, `app/src/main/java/com/family/chorequest/pixel/MonsterSpriteCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelBackgroundCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt`, `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt`, `app/src/main/java/com/family/chorequest/ui/components/MonthlyMoneyBreakdownCard.kt`, `app/src/main/java/com/family/chorequest/ui/components/RaidTicketVaultComponents.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/MainActivity.kt`
- `app/src/main/java/com/family/chorequest/updater/AppUpdateManager.kt` | outbound=2 | inbound=1
  - Outbound: `app/src/main/java/com/family/chorequest/MainActivity.kt`, `app/src/main/java/com/family/chorequest/notifications/ChoreReminderScheduler.kt`
  - Inbound callers: `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt`
- `app/src/test/java/com/family/chorequest/data/ChoreQuestDomainAndSecurityTest.kt` | outbound=0 | inbound=0
- `app/src/test/java/com/family/chorequest/data/ParentGrantCalculationTest.kt` | outbound=0 | inbound=0
- `app/src/test/java/com/family/chorequest/data/RaidTicketCodecTest.kt` | outbound=0 | inbound=0
- `app/src/test/java/com/family/chorequest/data/SignedMonthlyEarningsTest.kt` | outbound=0 | inbound=0
- `app/src/test/java/com/family/chorequest/ui/DeviceLayoutPolicyTest.kt` | outbound=0 | inbound=0

## Section 4 -- Public/Exported API & Signature Index (Zero Method Bodies)

### `app/src/main/java/com/family/chorequest/audio/ChiptuneSfx.kt` (137 lines | package: `com.family.chorequest.audio`)
```text
object ChiptuneSfx
var enabled: Boolean = true
fun playBlip()
fun playCoin()
fun playQuestStart()
fun playThumbsUpWink()
fun playAttack()
fun playDamage()
fun playVictory()
fun playLevelUp()
```

### `app/src/main/java/com/family/chorequest/audio/SpotifyBridgeService.kt` (291 lines | package: `com.family.chorequest.audio`)
```text
data class SpotifyState(
val isSpotifyInstalled: Boolean = false,
val isListenerEnabled: Boolean = false,
val isConnected: Boolean = false,
val isPlaying: Boolean = false,
val trackTitle: String = "[REDACTED_LITERAL]",
val artist: String = "[REDACTED_LITERAL]",
val album: String = "[REDACTED_LITERAL]"
val hasTrackInfo: Boolean
val nowPlayingLabel: String
object SpotifyController
const val SPOTIFY_PACKAGE = "[REDACTED_LITERAL]"
val state: StateFlow<SpotifyState> = _state.asStateFlow()
fun registerBroadcastReceiver(context: Context)
fun refreshAvailability(context: Context)
internal fun attachToActiveSpotifySession(context: Context)
internal fun bindControllers(controllers: List<MediaController>?)
fun togglePlayPause(context: Context)
fun skipNext(context: Context)
fun skipPrevious(context: Context)
fun openSpotifyApp(context: Context)
fun openListenerSettings(context: Context)
class SpotifyBridgeService : NotificationListenerService()
override fun onListenerConnected()
override fun onListenerDisconnected()
```

### `app/src/main/java/com/family/chorequest/ChoreQuestApp.kt` (15 lines | package: `com.family.chorequest`)
```text
class ChoreQuestApp : Application()
override fun onCreate()
```

### `app/src/main/java/com/family/chorequest/data/AppErrorHandler.kt` (158 lines | package: `com.family.chorequest.data`)
```text
@Serializable
data class AppErrorRecord(
val id: String = UUID.randomUUID().toString().take(8),
val timestamp: String = DateTimeFormatter.ofPattern("MM/dd HH:mm:ss")
val playerName: String = "[REDACTED_LITERAL]",
val appVersion: String = BuildConfig.VERSION_NAME,
val area: String,
val userMessage: String,
val technicalDetails: String,
val canRetry: Boolean = true
object AppErrorHandler
fun classify(
object ErrorLogStore
val logs: StateFlow<List<AppErrorRecord>> = _logs.asStateFlow()
fun init(context: Context)
fun record(entry: AppErrorRecord)
fun clear()
fun consumeLastCrash(): AppErrorRecord?
```

### `app/src/main/java/com/family/chorequest/data/DemoData.kt` (97 lines | package: `com.family.chorequest.data`)
```text
object DemoData
fun initialSnapshot(): SpreadsheetSnapshot
```

### `app/src/main/java/com/family/chorequest/data/GoogleAuthManager.kt` (115 lines | package: `com.family.chorequest.data`)
```text
data class ConnectedGoogleAccount(
val email: String,
val accessToken: String = "[REDACTED_LITERAL]"
sealed class AccountPickResult
data class Picked(val email: String) : AccountPickResult()
data class Cancelled(val detail: String) : AccountPickResult()
class GoogleAuthManager(private val context: Context)
fun getSavedAccount(): ConnectedGoogleAccount?
fun clearSavedAccount()
@Suppress("DEPRECATION")
fun createAccountPickerIntent(currentEmail: String?
fun parseAccountPickerResult(resultCode: Int, data: Intent?): AccountPickResult
suspend fun getAccessToken(account: ConnectedGoogleAccount): String
suspend fun invalidateToken(token: String)
```

### `app/src/main/java/com/family/chorequest/data/LocalPrefs.kt` (98 lines | package: `com.family.chorequest.data`)
```text
class LocalPrefs(context: Context)
fun getQueuedQuestRows(): Set<Int>
fun setQueuedQuestRows(rows: Set<Int>)
fun isSfxEnabled(): Boolean
fun setSfxEnabled(enabled: Boolean)
fun isDemoMode(): Boolean
fun setDemoMode(enabled: Boolean)
fun getDemoPlayerName(): String
fun setDemoPlayerName(name: String)
fun getLastSeenBossHitId(): String
fun setLastSeenBossHitId(hitId: String)
fun getSafeAreaLevel(): Int
fun setSafeAreaLevel(level: Int)
fun getSeenRejectedIds(): Set<String> =
fun markRejectedSeen(ids: Collection<String>)
fun getSeenApprovedIds(): Set<String> =
fun markApprovedSeen(ids: Collection<String>)
fun getSeenBattleReadyIds(): Set<String> =
fun markBattleReadySeen(ids: Collection<String>)
fun getSeenParentNotifIds(): Set<String> =
fun markParentNotifsSeen(ids: Collection<String>)
fun getLastGoalCelebratedKey(): String =
fun setLastGoalCelebratedKey(key: String)
fun getSavedGoogleEmail(): String =
fun setSavedGoogleEmail(email: String)
```

### `app/src/main/java/com/family/chorequest/data/Models.kt` (603 lines | package: `com.family.chorequest.data`)
```text
enum class ChoreAnimationType
enum class PlayerRole
enum class SubmissionStatus
@Serializable
data class AvatarConfig(
val gender: Int = 0,           // 0=Boy, 1=Girl, 2=Neutral
val skinTone: Int = 1,         // 0..5
val hairStyle: Int = 1,        // 0..5
val hairColor: Int = 1,        // 0..7
val eyeStyle: Int = 0,         // 0..5 (Classic, Sparkle, Determined, Sleepy, Happy, Starry)
val eyeColor: Int = 0,         // 0..7 (Dark, Blue, Green, Amber, Violet, Teal, Hazel, Crimson)
val mouthStyle: Int = 0,       // 0..5 (Smile, Big Grin, Cat :3, Smirk, Surprised, Cheerful)
val hatStyle: Int = 0,         // 0..6 (None, Cap, Wizard, Headband, Crown, Beanie, Headphones)
val hatColor: Int = 1,         // 0..7
val glassesStyle: Int = 0,     // 0..4 (None, Square, Round, Shades, Visor)
val glassesColor: Int = 0,     // 0..7
val shirtStyle: Int = 0,       // 0..4 (Tunic, Hoodie, Stripes, Armor Vest, Cape)
val shirtColor: Int = 0,       // 0..7
val pantsStyle: Int = 0,       // 0..4 (Jeans, Shorts, Skirt, Knight Greaves, Cargo)
val pantsColor: Int = 0,       // 0..5
val facialHairStyle: Int = 0,  // 0..5 (None, Stubble, Mustache, Goatee, Full Beard, Wizard Beard)
val facialHairColor: Int = 1,  // 0..7
val backgroundStyle: Int = 0,  // 0..5
val windowFlavor: Int = 0      // 0=Plain Navy, 1=Mint, 2=Strawberry, 3=Banana, 4=Forest
data class Quest(
val sheetRow: Int,           // 1-indexed row in Google Sheet (2..N)
val name: String,
val location: String,
val isDone: Boolean,
val finishedBy: String,
val mins: Int,
val delayBonus: Int,
val bountyUsd: Double,
val description: String,
val successCriteria: List<String>,
val animation: ChoreAnimationType,
val reminderSchedule: String
val xpReward: Int get() = (mins * delayBonus).coerceAtLeast(5)
val goldReward: Int get() = (xpReward / 2).coerceAtLeast(5)
val isSpringOnly: Boolean
fun isInSeason(today: java.time.LocalDate
fun formatSignedUsd(amount: Double, showPlus: Boolean
val cents = kotlin.math.round(amount * 100.0).toLong()
val absUsd = kotlin.math.abs(cents) / 100.0
val formatted = String.format(java.util.Locale.US, "%.2f", absUsd)
fun parseSignedSheetMoney(raw: String?): Double
val trimmed = raw.trim()
val isAccountingNeg = trimmed.startsWith("(") && trimmed.endsWith(")")
val inner = if (isAccountingNeg) trimmed.substring(1, trimmed.length - 1) else trimmed
val cleaned = inner
val parsed = cleaned.toDoubleOrNull() ?: return 0.0
data class MoneyWaterfallResult(
val newMonthlyEarned: Double,
val newGoalRemaining: Double,
val newBankedNextMonth: Double,
val monthlyQuotaJustMet: Boolean,
val goalJustCompleted: Boolean,
val appliedToGoal: Double,
val appliedToBank: Double
data class ParentGrantCalculation(
val newGold: Int,
val newXp: Int,
val newLevel: Int,
val newMaxHp: Int,
val didLevelUp: Boolean
data class PlayerProfile(
val sheetRow: Int,           // 1-indexed row in Players tab
val name: String,
val email: String,
val role: PlayerRole,
val monthlyDue: Double,
val monthlyEarned: Double,
val goalName: String,
val goalTarget: Double,
val goalRemaining: Double,
val xp: Int,
val level: Int,
val gold: Int,
val maxHp: Int,
val avatar: AvatarConfig,
val ownedItems: List<String>,
val equippedWeapon: String,
val equippedArmor: String,
val rebirths: Int = 0,
val bankedNextMonth: Double = 0.0
val monthlyRemaining: Double get() = (monthlyDue - monthlyEarned).coerceAtLeast(0.0)
val monthlySurplus: Double get() = (monthlyEarned - monthlyDue).coerceAtLeast(0.0)
val netMonthlyBalanceUsd: Double get() = monthlyEarned - monthlyDue
val amountNeededBeforeGoalFundingUsd: Double get() = (monthlyDue - monthlyEarned).coerceAtLeast(0.0)
val monthlyEarnedTowardGoalUsd: Double
val goalSaved: Double get() = (goalTarget - goalRemaining).coerceAtLeast(0.0)
val hasActiveGoal: Boolean get() = goalTarget > 0.0 && goalRemaining > 0.0
val isGoalCompleted: Boolean get() = goalTarget > 0.0 && goalRemaining <= 0.0
fun surplusGoalPaydownFor(addedEarnedUsd: Double): Double
fun applyMoneyWaterfall(addedUsd: Double): MoneyWaterfallResult
fun computeRebirthCarryoverXp(rebirthMinLevel: Int): Int
val goalProgress: Float
val xpIntoCurrentLevel: Int get() = xp % 100
val xpProgress: Float get() = xpIntoCurrentLevel / 100f
val scaledMaxHp: Int get() = 10 + (level - 1) * 3
val levelAttackBonus: Int get() = level / 2
fun computeParentGpXpGrant(bonusGp: Int, bonusXp: Int): ParentGrantCalculation
data class ShopItem(
val name: String,
val type: String,            // "Damage" or "Defense"
val bonus: Int,              // positive magnitude
val costGp: Int
val isWeapon: Boolean get() = type.equals("Damage", ignoreCase = true)
val isArmor: Boolean get() = type.equals("Defense", ignoreCase = true)
data class Monster(
val name: String,
val hpDice: String,          // e.g. "1d6", "1d8", "2d6", "2d8"
val damageDice: String,      // e.g. "1d4", "1d6", "1d8"
val encounterLocations: String,
val bonusXp: Int = 10,
val bonusGp: Int = 15
val tier: Int
fun matchesLocation(questLocation: String): Boolean
data class Submission(
val sheetRow: Int,
val submissionId: String,
val questRow: Int,
val questName: String,
val location: String,
val playerName: String,
val claimedAt: String,
val durationMins: Int,
val bountyUsd: Double,
val delayBonusAtClaim: Int,
val photoDriveId: String,
val photoUrl: String,
val status: SubmissionStatus,
val reviewedBy: String,
val reviewedAt: String,
val parentNote: String,
val monsterResult: String
val isParentGrant: Boolean
val isBattleReady: Boolean
val isGoalRequest: Boolean
val isRewardRedemption: Boolean
data class AppConfig(
val proofsFolderId: String = "[REDACTED_LITERAL]",
val lastWeeklyRollover: String = "[REDACTED_LITERAL]",
val defaultGoalName: String = "[REDACTED_LITERAL]",
val defaultGoalTarget: Double = 375.0,
val latestAppVersionCode: Int = 1,
val latestApkDriveId: String = "[REDACTED_LITERAL]",
val rebirthMinLevel: Int = 10,
val rebirthBonusUsd: Double = 10.0,
val lastMonthlyRollover: String = "[REDACTED_LITERAL]"
enum class NotificationStatus
data class ParentNotification(
val sheetRow: Int,
val id: String,
val timestamp: String,
val type: String,
val playerName: String,
val title: String,
val body: String,
val status: NotificationStatus = NotificationStatus.ACTIVE,
val clearedBy: String = "[REDACTED_LITERAL]",
val clearedAt: String = "[REDACTED_LITERAL]"
data class RedeemableReward(
val name: String,
val costGp: Int,
val type: String,            // "CASH", "GOAL", or "PERK"
val cashValueUsd: Double,
val description: String
val isCash: Boolean get() = type.equals("CASH", ignoreCase = true)
val isGoalPaydown: Boolean
enum class RaidTicketStatus
data class BossRaidTicket(
val sheetRow: Int,
val ticketId: String,
val createdAt: String,
val weekOf: String,
val bossName: String,
val rewardTitle: String,
val bonusGp: Int = 0,
val bonusXp: Int = 0,
val bonusDistributed: Boolean = false,
val participants: String = "[REDACTED_LITERAL]",
val status: RaidTicketStatus = RaidTicketStatus.AVAILABLE,
val redeemedAt: String = "[REDACTED_LITERAL]",
val redeemedBy: String = "[REDACTED_LITERAL]",
val notes: String = "[REDACTED_LITERAL]"
data class BossRaidState(
val bossName: String,
val maxHp: Int,
val currentHp: Int,
val reward: String,
val active: Boolean,
val defeated: Boolean,
val weekOf: String,
val lastHitId: String = "[REDACTED_LITERAL]",
val lastAttacker: String = "[REDACTED_LITERAL]",
val lastDamage: Int = 0,
val lastQuestName: String = "[REDACTED_LITERAL]",
val bonusGp: Int = 0,
val bonusXp: Int = 0
val hpProgress: Float
val isRaidAvailable: Boolean get() = active && !defeated && currentHp > 0
data class BossHitEvent(
val hitId: String,
val attacker: PlayerProfile,
val bossName: String,
val damage: Int,
val prevHp: Int,
val newHp: Int,
val maxHp: Int,
val questName: String,
val reward: String,
val defeated: Boolean
data class SpreadsheetSnapshot(
val quests: List<Quest>,
val players: List<PlayerProfile>,
val items: List<ShopItem>,
val monsters: List<Monster>,
val submissions: List<Submission>,
val config: AppConfig,
val rewards: List<RedeemableReward> = emptyList(),
val bossRaid: BossRaidState? = null,
val notifications: List<ParentNotification> = emptyList(),
val raidTickets: List<BossRaidTicket> = emptyList()
data class ActiveBattle(
val submission: Submission,
val monster: Monster,
val monsterMaxHp: Int,
val monsterHp: Int,
val playerMaxHp: Int,
val playerHp: Int,
val playerBaseAttackBonus: Int,
val playerAttackBonus: Int,
val playerDefenseBonus: Int,
val isDefending: Boolean = false,
val chargedPowerStrike: Boolean = false,
val combatLog: List<String> = emptyList(),
val outcome: BattleOutcome = BattleOutcome.IN_PROGRESS
enum class BattleOutcome
data class WeeklyPlayerSummary(
val playerName: String,
val thisWeekApprovedUsd: Double,
val thisWeekChoreCount: Int,
val thisWeekPendingUsd: Double,
val lastWeekApprovedUsd: Double
object WeeklyEarningsCalculator
fun currentWeekMonday(today: java.time.LocalDate
fun parseClaimDate(raw: String): java.time.LocalDate?
fun summarizeForPlayer(
```

### `app/src/main/java/com/family/chorequest/data/SheetSecuritySanitizer.kt` (58 lines | package: `com.family.chorequest.data`)
```text
object SheetSecuritySanitizer
fun sanitizeUserCellText(raw: String, maxLen: Int
fun escapeDriveQueryLiteral(raw: String): String =
fun isValidDriveResourceId(raw: String): Boolean =
```

### `app/src/main/java/com/family/chorequest/data/SheetsRepository.kt` (1649 lines | package: `com.family.chorequest.data`)
```text
class SheetsRepository(
internal val spreadsheetId: String = BuildConfig.SPREADSHEET_ID
internal val json = Json
internal val jsonMediaType = "[REDACTED_LITERAL]".toMediaType()
suspend fun fetchSnapshot(accessToken: String): SpreadsheetSnapshot
suspend fun ensureProofsFolder(accessToken: String, currentFolderId: String): String =
suspend fun uploadProofPhoto(
suspend fun shareFileWithEmails(
suspend fun appendErrorLog(
suspend fun submitChoreClaim(
suspend fun claimQuestReservation(
suspend fun releaseQuestReservation(
suspend fun performWeeklyRolloverIfNeeded(
suspend fun performMonthlyRolloverIfNeeded(
suspend fun appendParentNotification(
suspend fun clearParentNotifications(
suspend fun submitGoalRequest(
suspend fun completeAndAutoApproveParentChore(
suspend fun redeemReward(
suspend fun approveSubmission(
suspend fun markBattleInProgress(
suspend fun completePostApprovalBattle(
suspend fun forfeitRejectedSubmission(
suspend fun rejectSubmission(
suspend fun applyBankedSurplusToGoal(
suspend fun updateBossRaid(
suspend fun performRebirth(
data class ParentGrantWriteResult(
val updatedPlayers: List<String>,
val anyLeveledUp: Boolean
suspend fun grantPlayerGpAndXp(
suspend fun savePlayerProfile(
suspend fun downloadApkFromDrive(
internal fun executeGet(url: String, accessToken: String): String
internal fun writeRange(accessToken: String, range: String, rows: List<List<Any>>)
internal fun appendRow(accessToken: String, range: String, row: List<Any>)
internal fun batchWrite(accessToken: String, updates: List<Pair<String, List<List<Any>>>>)
internal fun executeRequest(req: Request): String
```

### `app/src/main/java/com/family/chorequest/data/SheetsRepositoryRaidTickets.kt` (376 lines | package: `com.family.chorequest.data`)
```text
object RaidTicketCodec
const val SHEET_NAME = "[REDACTED_LITERAL]"
const val HEADER_RANGE = "[REDACTED_LITERAL]"
const val DATA_RANGE = "[REDACTED_LITERAL]"
const val APPEND_RANGE = "[REDACTED_LITERAL]"
val HEADER_ROW: List<String> = listOf(
fun sanitizeBossSlug(bossName: String): String
fun buildDeterministicTicketId(weekOf: String, bossName: String): String
fun hasExistingTicketForRaid(
fun sanitizeCellText(raw: String, maxLen: Int
fun toSheetRow(ticket: BossRaidTicket): List<Any>
fun parseRows(rows: List<List<String>>): List<BossRaidTicket>
data class RedeemRaidTicketResult(
val ticket: BossRaidTicket,
val distributedTo: List<String> = emptyList(),
val anyLeveledUp: Boolean = false
suspend fun SheetsRepository.fetchRaidTicketsOrEmpty(accessToken: String): List<BossRaidTicket> =
suspend fun SheetsRepository.ensureRaidTicketsSheet(accessToken: String)
val existingHeader = runCatching
suspend fun SheetsRepository.mintBossRaidTicketIfMissing(
val cleanReward = rewardTitle.trim()
val existing = fetchRaidTicketsOrEmpty(accessToken)
val cleanWeek = weekOf.trim().ifEmpty
val cleanBoss = bossName.trim().ifEmpty
val ticket = BossRaidTicket(
suspend fun SheetsRepository.createOrBackfillRaidTicket(
val existing = fetchRaidTicketsOrEmpty(accessToken)
val cleanWeek = weekOf.trim().ifEmpty
val cleanBoss = bossName.trim().ifEmpty
val cleanReward = rewardTitle.trim().ifEmpty
val cleanRecipients = recipientNames.map
var baseId = RaidTicketCodec.buildDeterministicTicketId(cleanWeek, cleanBoss)
var distributed = false
var distributedTo = emptyList<String>()
var anyLeveledUp = false
val ticket = BossRaidTicket(
suspend fun SheetsRepository.redeemBossRaidTicket(
val freshTickets = fetchRaidTicketsOrEmpty(accessToken)
val liveTicket = freshTickets.firstOrNull
var distributed = liveTicket.bonusDistributed
var distributedTo = emptyList<String>()
var anyLeveledUp = false
val nowIso = Instant.now().toString()
val mergedNotes = listOf(liveTicket.notes.trim(), notes.trim())
val updated = liveTicket.copy(
```

### `app/src/main/java/com/family/chorequest/MainActivity.kt` (787 lines | package: `com.family.chorequest`)
```text
class MainActivity : ComponentActivity()
override fun onCreate(savedInstanceState: Bundle?)
override fun onResume()
override fun onConfigurationChanged(newConfig: Configuration)
@Composable
fun ChoreQuestRoot(vm: ChoreQuestViewModel
val state by vm.uiState.collectAsState()
val snackbarHostState = remember
var crtEnabled by remember
val flavorIdx = state.currentPlayer?.avatar?.windowFlavor ?: 0
@Composable
val player = state.currentPlayer
val snapshot = state.snapshot
val flavor = LocalSnesFlavor.current
var inspectedPlayer by remember
@Composable
@Composable
@Composable
@Composable
```

### `app/src/main/java/com/family/chorequest/notifications/ChoreReminderScheduler.kt` (393 lines | package: `com.family.chorequest.notifications`)
```text
object ChoreReminderScheduler
const val CHANNEL_ID = "[REDACTED_LITERAL]"
const val EXTRA_TITLE = "[REDACTED_LITERAL]"
const val EXTRA_DESC = "[REDACTED_LITERAL]"
const val EXTRA_CRITERIA = "[REDACTED_LITERAL]"
const val EXTRA_REQUEST_CODE = "[REDACTED_LITERAL]"
fun hasNotificationPermission(context: Context): Boolean
internal fun postNotificationSafely(context: Context, id: Int, notification: Notification)
fun createNotificationChannel(context: Context)
fun syncReminders(context: Context, quests: List<Quest>)
fun notifyBossRaidAvailable(context: Context, bossName: String, currentHp: Int, maxHp: Int, reward: String)
fun notifyBossRaidStrike(
fun notifyQuestReturned(context: Context, questName: String, parentNote: String)
fun notifyQuestApproved(context: Context, questName: String, bountyUsd: Double)
fun notifyBattleReady(context: Context, questName: String)
fun notifyParentAlert(context: Context, notifId: String, title: String, body: String)
class ChoreReminderReceiver : BroadcastReceiver()
override fun onReceive(context: Context, intent: Intent)
class BootCompletedReceiver : BroadcastReceiver()
override fun onReceive(context: Context, intent: Intent)
```

### `app/src/main/java/com/family/chorequest/notifications/ParentNotificationWorker.kt` (87 lines | package: `com.family.chorequest.notifications`)
```text
class ParentNotificationWorker(
override suspend fun doWork(): Result
```

### `app/src/main/java/com/family/chorequest/pixel/MonsterSpriteCanvas.kt` (584 lines | package: `com.family.chorequest.pixel`)
```text
val spec: Color,    // Specular highlight
val light: Color,   // Lit surface
val mid: Color,     // Primary midtone
val shadow: Color,  // Shaded side
val deep: Color,    // Deep crease / outline tint
val accent: Color,  // Secondary contrast (belly, spots, runes)
val accentDark: Color,
val eye: Color      // Glowing eye iris
@Composable
fun MonsterSpriteCanvas(
var frame by remember
```

### `app/src/main/java/com/family/chorequest/pixel/PixelBackgroundCanvas.kt` (302 lines | package: `com.family.chorequest.pixel`)
```text
@Composable
fun PixelBackgroundCanvas(
var tick by remember
```

### `app/src/main/java/com/family/chorequest/pixel/PixelCharacterCanvas.kt` (1363 lines | package: `com.family.chorequest.pixel`)
```text
object PixelPalettes
val genderNames = listOf("Boy", "Girl", "Neutral")
val skinTones = listOf(
val hairColors = listOf(
val eyeColors = listOf(
val shirtColors = listOf(
val pantsColors = listOf(
val accentColors = listOf(
val hairStyleNames = listOf(
val eyeStyleNames = listOf("Classic", "Sparkle", "Determined", "Sleepy", "Happy", "Starry")
val mouthStyleNames = listOf("Smile", "Big Grin", "Cat :3", "Smirk", "Surprised", "Cheerful")
val hatStyleNames = listOf("None", "Cap", "Wizard", "Headband", "Crown", "Beanie", "Headphones")
val glassesStyleNames = listOf("None", "Square", "Round", "Shades", "Visor")
val shirtStyleNames = listOf("Tunic", "Hoodie", "Stripes", "Armor Vest", "Cape")
val pantsStyleNames = listOf("Jeans", "Shorts", "Skirt", "Greaves", "Cargo")
val facialHairStyleNames = listOf("None", "Stubble", "Mustache", "Goatee", "Full Beard", "Wizard Beard")
val backgroundStyleNames = listOf("Starry Night", "Hero Castle", "Pixel Forest", "Sunset Beach", "Neon Arcade", "Cozy Home")
fun resolveColor(raw: Int, legacyPalette: List<Color>): Color
@Composable
fun PixelCharacterCanvas(
var frame by remember(animation)
val lx = 23 + lungeX
val rx = 35 + lungeX
val ey = 19 + bobY
fun drawOpenEye(x: Int, isRight: Boolean)
val mx = 28 + lungeX
val my = 25 + bobY
val lip = Color(0xFFC0565B)
val tongue = Color(0xFFEF4444)
val sway = when (frame)
val py = bobY - armMotion
val outline = Color(0xFF140E24)
```

### `app/src/main/java/com/family/chorequest/pixel/PixelIconCanvas.kt` (124 lines | package: `com.family.chorequest.pixel`)
```text
enum class PixelIconType
@Composable
fun PixelIconCanvas(
```

### `app/src/main/java/com/family/chorequest/pixel/PixelTheme.kt` (320 lines | package: `com.family.chorequest.pixel`)
```text
data class SnesFlavorPalette(
val name: String,
val bgDark: Color,
val panelBg: Color,
val panelDark: Color,
val panelHighlight: Color,
val borderLight: Color,
val accent: Color
object SnesFlavors
val all = listOf(
val names = all.map
fun byIndex(idx: Int): SnesFlavorPalette
val LocalSnesFlavor = compositionLocalOf
object PixelColors
val BgDark = Color(0xFF120E24)
val PanelBlue = Color(0xFF1B2452)
val PanelDark = Color(0xFF171430)
val PanelHighlight = Color(0xFF2B3674)
val BorderLight = Color(0xFFF4F1DE)
val BorderGold = Color(0xFFF7D51D)
val BorderShadow = Color(0xFF0A0814)
val TextCream = Color(0xFFFFF8DC)
val TextMuted = Color(0xFFB4BCDF)
val HpGreen = Color(0xFF44D62C)
val XpCyan = Color(0xFF38BDF8)
val GoldYellow = Color(0xFFFFD700)
val BonusOrange = Color(0xFFFF7A1A)
val DangerRed = Color(0xFFEF4444)
val MagicPurple = Color(0xFFA855F7)
@Composable
fun ChoreQuestTheme(
val flavor = SnesFlavors.byIndex(windowFlavor)
@Composable
fun PixelText(
@Composable
fun PixelBox(
val flavor = LocalSnesFlavor.current
val actualBg = bgColor ?: flavor.panelBg
val actualBorder = borderColor ?: flavor.borderLight
@Composable
fun PixelButton(
val actualBg = if (enabled) bgColor else Color(0xFF474966)
val actualText = if (enabled) textColor else PixelColors.TextMuted
@Composable
fun PixelBadge(
@Composable
fun PixelProgressBar(
val clamped = progress.coerceIn(0f, 1f)
@Composable
fun EarthboundBattleBackdrop(modifier: Modifier
var tick by remember
@Composable
fun CrtScanlineOverlay(modifier: Modifier
```

### `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModel.kt` (2348 lines | package: `com.family.chorequest.ui`)
```text
enum class AppTab
data class ChoreQuestUiState(
val isConnecting: Boolean = true,
val needsOneTimeGoogleConsent: Boolean = false,
val pendingAuthRecoveryIntent: Intent? = null,
val connectedEmail: String = "[REDACTED_LITERAL]",
val accessToken: String = "[REDACTED_LITERAL]",
val isDemoMode: Boolean = false,
val isLoading: Boolean = false,
val errorMessage: String? = null,
val activeError: AppErrorRecord? = null,
val toastMessage: String? = null,
val emailNotRegisteredInSheet: Boolean = false,
val snapshot: SpreadsheetSnapshot? = null,
val currentPlayer: PlayerProfile? = null,
val selectedTab: AppTab = AppTab.STATUS,
val queuedQuestRows: Set<Int> = emptySet(),
val activeQuest: Quest? = null,
val activeQuestStartMs: Long = 0L,
val isChoreMinimized: Boolean = false,
val sessionCompletedCount: Int = 0,
val pendingBattleSubmission: Submission? = null,
val activeBattle: ActiveBattle? = null,
val showThumbsUpCelebration: Boolean = false,
val lastClaimedQuestName: String = "[REDACTED_LITERAL]",
val bossHitPopup: BossHitEvent? = null,
val returnedQuestPopup: Submission? = null,
val showGoalCompletedPrompt: Boolean = false,
val sfxEnabled: Boolean = true,
val safeAreaLevel: Int = 0, // 0=System Safe Area, 1=+8dp, 2=+16dp, 3=+24dp
val heroInitialSubTab: Int = 0, // 0=LOOK, 1=GEAR, 2=REWARDS
val isDownloadingUpdate: Boolean = false,
val updateStatusMessage: String? = null,
val needsInstallPermission: Boolean = false,
val isSubmittingGrant: Boolean = false,
val isSubmittingTicket: Boolean = false
val isParent: Boolean get() = currentPlayer?.role == PlayerRole.PARENT
val sessionComboMultiplier: Double
val isBossRaidAvailable: Boolean
val hasAppUpdate: Boolean
val pendingSubmissions: List<Submission>
val pendingQuestRows: Set<Int>
val myReservedQuestRows: Set<Int>
val activeRejectedByQuestRow: Map<Int, Submission>
val activeRejectedSubmissions: List<Submission>
val readyBattles: List<Submission>
val activeParentNotifications: List<ParentNotification>
val archivedParentNotifications: List<ParentNotification>
val myPendingGoalRequest: Submission?
class ChoreQuestViewModel(application: Application) : AndroidViewModel(application)
val uiState: StateFlow<ChoreQuestUiState> = _uiState.asStateFlow()
internal val uiStateMutable: MutableStateFlow<ChoreQuestUiState> get() = _uiState
internal val repository: SheetsRepository get() = repo
internal val currentGoogleAccount: ConnectedGoogleAccount? get() = googleAccount
internal suspend fun <T> runWithFreshToken(account: ConnectedGoogleAccount, block: suspend (String) -> T): T =
internal suspend fun reloadLiveSpreadsheet(account: ConnectedGoogleAccount) =
fun reportError(area: String, throwable: Throwable, retry: (() -> Unit)?
fun dismissActiveError()
fun retryActiveError()
fun hasActiveErrorRetry(): Boolean
fun logPhotoLoadFailure(questName: String, details: String)
fun autoConnectPhoneGoogleAccount()
fun getAccountPickerIntent(): Intent =
fun onAccountPickerResult(resultCode: Int, data: Intent?)
fun enterDemoMode(playerName: String
fun switchDemoPlayer(playerName: String)
fun refresh()
fun refreshSilentlyIfStale(minIntervalMs: Long
fun dismissReturnedQuestPopup()
fun startRedoQuest(submission: Submission)
fun onAuthRecoveryCompleted(approved: Boolean, resultCode: Int
fun selectTab(tab: AppTab, heroSubTab: Int
fun toggleSfx()
fun cycleSafeAreaLevel()
fun muteChiptuneForSpotify()
fun clearToast()
fun downloadAndInstallUpdate(autoTriggered: Boolean
fun openInstallPermissionSettings()
fun onResumeCheckPendingUpdate()
fun dismissUpdateOverlay()
fun toggleQuestInSession(questRow: Int)
fun startQuest(quest: Quest)
fun startNextQueuedQuest()
fun minimizeActiveQuest()
fun resumeActiveQuest()
fun cancelActiveQuest()
fun parentReleaseQuest(quest: Quest)
fun claimActiveQuest(photoJpegBytes: ByteArray?)
fun dismissThumbsUpCelebration()
fun dismissBossHitPopup()
fun openBattleSelector(submission: Submission)
fun closeBattleSelector()
fun selectMonsterTier(tier: Int)
fun skipMonsterTierChoice()
fun battleAttack()
fun battleDefend()
fun finishPostApprovalBattle()
fun approveSubmission(
fun dismissGoalCompletedPrompt()
fun submitNewGoalRequest(goalName: String, targetUsd: Double)
fun applyBankedSurplusToGoal(amountUsd: Double)
fun clearParentNotification(notification: ParentNotification)
fun clearAllParentNotifications()
fun forfeitRejectedSubmission(submission: Submission)
fun rejectSubmission(submission: Submission, note: String
fun updateBossRaid(
fun updateAvatar(newAvatar: AvatarConfig)
fun saveAvatarToSheet()
fun buyOrEquipItem(item: ShopItem)
fun performRebirth()
fun redeemReward(reward: RedeemableReward)
```

### `app/src/main/java/com/family/chorequest/ui/ChoreQuestViewModelGrantsAndTickets.kt` (446 lines | package: `com.family.chorequest.ui`)
```text
fun ChoreQuestViewModel.grantGpAndXpToMembers(
val state = uiStateMutable.value
val cleanTargets = recipientNames.map
val cleanReason = reason.trim().ifEmpty
val grantedBy = state.currentPlayer?.name ?: "Parent"
val awardLabel = buildString
fun ChoreQuestViewModel.askToRedeemRaidTicket(ticket: BossRaidTicket)
val state = uiStateMutable.value
val requester = state.currentPlayer?.name ?: "Adventurer"
val title = "[REDACTED_LITERAL]"
val bonusSuffix = buildString
val body = "[REDACTED_LITERAL]"
fun ChoreQuestViewModel.redeemRaidTicket(
val state = uiStateMutable.value
val redeemedBy = state.currentPlayer?.name ?: "Parent"
val fallbackKids = state.snapshot?.players
fun ChoreQuestViewModel.createOrBackfillBossRaidTicket(
val state = uiStateMutable.value
val cleanReward = rewardTitle.trim()
val cleanBoss = bossName.trim().ifEmpty
val cleanWeek = weekOf.trim().ifEmpty
val safeGp = bonusGp.coerceAtLeast(0)
val safeXp = bonusXp.coerceAtLeast(0)
val cleanRecipients = recipientNames.map
val createdBy = state.currentPlayer?.name ?: "Parent"
```

### `app/src/main/java/com/family/chorequest/ui/components/BossAttackPopupDialog.kt` (211 lines | package: `com.family.chorequest.ui.components`)
```text
@Composable
fun BossAttackPopupOverlay(
var showImpact by remember(event.hitId)
var targetProgress by remember(event.hitId)
val animatedProgress by animateFloatAsState(
```

### `app/src/main/java/com/family/chorequest/ui/components/ColorWheelDialog.kt` (263 lines | package: `com.family.chorequest.ui.components`)
```text
@Composable
fun ColorWheelDialog(
val flavor = LocalSnesFlavor.current
val initialHsv = remember(initialColor)
var hue by remember
var sat by remember
var value by remember
val activeColor = Color(android.graphics.Color.HSVToColor(floatArrayOf(hue, sat, value)))
val hexLabel = String.format("#%06X", 0xFFFFFF and activeColor.toArgb())
```

### `app/src/main/java/com/family/chorequest/ui/components/ErrorDialog.kt` (152 lines | package: `com.family.chorequest.ui.components`)
```text
@Composable
fun SnesErrorDialog(
val context = LocalContext.current
val flavor = LocalSnesFlavor.current
var showDetails by remember(error.id)
```

### `app/src/main/java/com/family/chorequest/ui/components/MonthlyMoneyBreakdownCard.kt` (345 lines | package: `com.family.chorequest.ui.components`)
```text
@Composable
fun MonthlyMoneyBreakdownCard(
val earnedColor = when
val netBalance = player.netMonthlyBalanceUsd
val netColor = when
val toGoalThisMonth = player.monthlyEarnedTowardGoalUsd
val toGoalColor = if (toGoalThisMonth > 0.0) PixelColors.XpCyan else PixelColors.TextMuted
val spacing = if (compact) 6.dp else 8.dp
@Composable
fun FamilyMonthlyEarningsGoalTrackerCard(
val ordered = players.sortedWith(compareBy<PlayerProfile>
@Composable
@Composable
```

### `app/src/main/java/com/family/chorequest/ui/components/ParentGrantGpXpDialog.kt` (328 lines | package: `com.family.chorequest.ui.components`)
```text
@Composable
fun ParentGrantGpXpDialog(
val kidNames = remember(allPlayers)
var selectedNames by remember(allPlayers)
var gpText by remember
var xpText by remember
var reasonText by remember
val bonusGp = gpText.toIntOrNull()?.coerceAtLeast(0) ?: 0
val bonusXp = xpText.toIntOrNull()?.coerceAtLeast(0) ?: 0
val canSubmit = !isSubmitting && selectedNames.isNotEmpty() && (bonusGp > 0 || bonusXp > 0)
```

### `app/src/main/java/com/family/chorequest/ui/components/PlayerInfoDialog.kt` (136 lines | package: `com.family.chorequest.ui.components`)
```text
@Composable
fun PlayerInfoDialog(
```

### `app/src/main/java/com/family/chorequest/ui/components/QuestReturnedDialog.kt` (160 lines | package: `com.family.chorequest.ui.components`)
```text
@Composable
fun QuestReturnedDialog(
val flavor = LocalSnesFlavor.current
val noteText = submission.parentNote.ifBlank
val reviewer = submission.reviewedBy.ifBlank
var confirmingForfeit by remember(submission.submissionId)
```

### `app/src/main/java/com/family/chorequest/ui/components/RaidTicketVaultComponents.kt` (606 lines | package: `com.family.chorequest.ui.components`)
```text
@Composable
fun RaidTicketVaultCard(
val availableTickets = remember(tickets)
val redeemedTickets = remember(tickets)
var showRedeemedHistory by remember
var redeemingTicket by remember
var redeemNote by remember
@OptIn(ExperimentalLayoutApi::class)
@Composable
fun CreateBackfillRaidTicketDialog(
val kids = remember(allPlayers)
val defaultWeek = remember
var bossName by remember
var weekOf by remember
var rewardTitle by remember
var bonusGpText by remember
var bonusXpText by remember
var selectedNames by remember(kids)
var distributeImmediately by remember
var notes by remember
val bonusGp = bonusGpText.toIntOrNull()?.coerceAtLeast(0) ?: 0
val bonusXp = bonusXpText.toIntOrNull()?.coerceAtLeast(0) ?: 0
val canSubmit = !isSubmitting && rewardTitle.trim().isNotEmpty()
@Composable
```

### `app/src/main/java/com/family/chorequest/ui/components/SpotifyMiniPlayer.kt` (227 lines | package: `com.family.chorequest.ui.components`)
```text
@OptIn(ExperimentalFoundationApi::class)
@Composable
fun SpotifyMiniPlayer(
val context = LocalContext.current
val spotify by SpotifyController.state.collectAsState()
var eqTick by remember
@Composable
val textColor = if (accent == SpotifyGreen) PixelColors.BorderShadow else PixelColors.TextCream
```

### `app/src/main/java/com/family/chorequest/ui/DeviceLayoutPolicy.kt` (48 lines | package: `com.family.chorequest.ui`)
```text
object DeviceLayoutPolicy
const val COMPACT_PHONE_MAX_SW_DP: Int = 600
const val MAX_RPG_CONTENT_WIDTH_DP: Int = 620
fun shouldLockPortraitForCompactPhone(
fun isExpandedViewport(smallestScreenWidthDp: Int): Boolean =
fun effectiveContentWidthDp(availableWidthDp: Int): Int =
```

### `app/src/main/java/com/family/chorequest/ui/screens/ActiveChoreScreen.kt` (378 lines | package: `com.family.chorequest.ui.screens`)
```text
@Composable
fun ActiveChoreScreen(
val context = LocalContext.current
var elapsedSec by remember(startTimeMs)
var checkedCriteria by remember(quest.sheetRow)
var proofBitmap by remember(quest.sheetRow)
var proofBytes by remember(quest.sheetRow)
var pendingPhotoFile by remember
var isSubmitting by remember(quest.sheetRow)
val takePictureLauncher = rememberLauncherForActivityResult(
fun launchCamera()
val cameraPermissionLauncher = rememberLauncherForActivityResult(
val mins = elapsedSec / 60
val secs = elapsedSec % 60
val timerLabel = String.format("%02d:%02d", mins, secs)
@Composable
fun ThumbsUpWinkOverlay(
val w = src.width
val h = src.height
val scale = maxDim.toFloat() / maxOf(w, h).toFloat()
```

### `app/src/main/java/com/family/chorequest/ui/screens/CharacterCustomizerScreen.kt` (431 lines | package: `com.family.chorequest.ui.screens`)
```text
@Composable
fun CharacterCustomizerScreen(
var subTab by remember(initialSubTab)
var previewAnim by remember
@Composable
@Composable
var showWheel by remember
val currentColor = PixelPalettes.resolveColor(selectedIndex, colors)
val hexCode = String.format("#%06X", 0xFFFFFF and currentColor.toArgb())
@Composable
val safeIdx = selectedIndex.coerceIn(options.indices)
```

### `app/src/main/java/com/family/chorequest/ui/screens/MonsterBattleScreen.kt` (203 lines | package: `com.family.chorequest.ui.screens`)
```text
@Composable
fun MonsterBattleScreen(
var hitFlash by remember
var heroAttackAnim by remember
val heroAnim = when
```

### `app/src/main/java/com/family/chorequest/ui/screens/MonsterTierSelectScreen.kt` (162 lines | package: `com.family.chorequest.ui.screens`)
```text
val tier: Int,
val title: String,
val recLevelLabel: String,
val minRecLevel: Int,
val diceLabel: String,
val defaultXp: Int,
val defaultGp: Int,
val accent: Color
@Composable
fun MonsterTierSelectScreen(
```

### `app/src/main/java/com/family/chorequest/ui/screens/ParentApprovalScreen.kt` (1027 lines | package: `com.family.chorequest.ui.screens`)
```text
@Composable
fun ParentApprovalScreen(
val context = LocalContext.current
val errorLogs by ErrorLogStore.logs.collectAsState()
var showBossEditor by remember
var showGrantDialog by remember
var showCreateTicketDialog by remember
var showErrorLog by remember
var notifSubTab by remember
var zoomedPhotoSub by remember
var rejectingSub by remember
var rejectNote by remember
var bossName by remember(bossRaid?.bossName)
var bossHpText by remember(bossRaid?.maxHp)
var bossReward by remember(bossRaid?.reward)
var bossBonusGpText by remember(bossRaid?.bonusGp)
var bossBonusXpText by remember(bossRaid?.bonusXp)
var savePrevBossAsTicket by remember(bossRaid?.bossName, bossRaid?.weekOf, bossRaid?.defeated)
```

### `app/src/main/java/com/family/chorequest/ui/screens/QuestBoardScreen.kt` (722 lines | package: `com.family.chorequest.ui.screens`)
```text
enum class QuestSortMode
@Composable
fun QuestBoardScreen(
var selectedLocation by remember
var sortMode by remember
var briefingQuest by remember
var forfeitConfirmSub by remember
val today = remember
val inSeasonQuests = remember(quests, today, pendingRows, rejectedByQuestRow)
val locations = remember(inSeasonQuests)
val activeLocation = if (selectedLocation in locations) selectedLocation else "ALL"
val filteredQuests = remember(inSeasonQuests, activeLocation, sortMode, rejectedByQuestRow)
val queuedQuests = remember(inSeasonQuests, queuedRows, pendingRows)
val sessionTotalUsd = queuedQuests.sumOf
val sessionTotalMins = queuedQuests.sumOf
val projectedCombo = when
val sessionTotalGp = (queuedQuests.sumOf
@Composable
@OptIn(ExperimentalLayoutApi::class)
@Composable
val needsRedo = rejectedSubmission != null && !isPending
val borderColor = when
val roomStripeColor = when
```

### `app/src/main/java/com/family/chorequest/ui/screens/StatusScreen.kt` (930 lines | package: `com.family.chorequest.ui.screens`)
```text
@Composable
fun StatusScreen(
var showRebirthConfirm by remember
var showNewGoalDialog by remember
var newGoalNameInput by remember
var newGoalTargetInput by remember
var showBankChoiceDialog by remember
var bankToGoalInput by remember
var forfeitConfirmSub by remember
val today = LocalDate.now()
val yearMonth = YearMonth.from(today)
val daysRemaining = (yearMonth.lengthOfMonth() - today.dayOfMonth).coerceAtLeast(0)
val monthLabel = today.format(DateTimeFormatter.ofPattern("MMMM yyyy")).uppercase()
val myPending = pendingSubmissions.filter
val pendingBounty = myPending.sumOf
val myWeekly = WeeklyEarningsCalculator.summarizeForPlayer(player.name, allSubmissions, today)
@Composable
```

### `app/src/main/java/com/family/chorequest/updater/AppUpdateManager.kt` (97 lines | package: `com.family.chorequest.updater`)
```text
object AppUpdateManager
fun getCachedApkFile(context: Context): File
fun canInstallPackages(context: Context): Boolean
fun openInstallPermissionSettings(context: Context)
fun launchApkInstaller(context: Context, apkFile: File)
class PackageReplacedReceiver : BroadcastReceiver()
override fun onReceive(context: Context, intent: Intent?)
```

### `app/src/test/java/com/family/chorequest/data/ChoreQuestDomainAndSecurityTest.kt` (298 lines | package: `com.family.chorequest.data`)
```text
class ChoreQuestDomainAndSecurityTest
fun sanitizeUserCellText_blocksSpreadsheetFormulaAndDdePayloads()
fun sanitizeUserCellText_preservesSignedNumbersMultiLineNotesAndStripsControlChars()
fun escapeDriveQueryLiteral_escapesBackslashesAndSingleQuotes()
fun isValidDriveResourceId_enforcesStrictAllowlist()
fun applyMoneyWaterfall_routesMonthlyDueThenGoalThenBankedSurplus()
fun applyMoneyWaterfall_ignoresNonPositiveAdditions()
fun computeRebirthCarryoverXp_carriesExcessAboveThresholdAndFloorsAtZero()
fun weeklyEarningsCalculator_separatesThisWeekLastWeekPendingAndExcludesMetaRows()
```

### `app/src/test/java/com/family/chorequest/data/ParentGrantCalculationTest.kt` (178 lines | package: `com.family.chorequest.data`)
```text
class ParentGrantCalculationTest
fun multiLevelXpJump_updatesLevelAndScaledMaxHp()
fun gpOnlyGrant_preservesLevelAndDoesNotLevelUp()
fun existingHigherLevel_isNeverLoweredByGrant()
fun zeroGpAndZeroXp_throwsIllegalArgumentException()
fun negativeGp_throwsIllegalArgumentException()
fun negativeXp_throwsIllegalArgumentException()
fun parentGrantSubmissions_areExcludedFromWeeklyChoreCountUsdAndBattleQueues()
```

### `app/src/test/java/com/family/chorequest/data/RaidTicketCodecTest.kt` (117 lines | package: `com.family.chorequest.data`)
```text
class RaidTicketCodecTest
fun buildDeterministicTicketId_normalizesBossSlugAndWeek()
fun hasExistingTicketForRaid_detectsDuplicateByWeekAndBossOrTicketId()
fun toSheetRowAndParseRows_roundTripPreservesAllThirteenColumns()
fun parseRows_skipsEmptyRowsAndDefaultsInvalidNumbers()
fun sanitizeCellText_blocksFormulaInjectionAndPreservesSignedNumbers()
fun raidTicketStatus_fromSheetValue_handlesAllStatesAndUnknownFallback()
```

### `app/src/test/java/com/family/chorequest/data/SignedMonthlyEarningsTest.kt` (181 lines | package: `com.family.chorequest.data`)
```text
class SignedMonthlyEarningsTest
fun formatSignedUsd_formatsNegativeZeroAndPositiveCleanly()
fun parseSignedSheetMoney_preservesNegativeFormats()
fun negativeMonthlyEarned_withMonthlyDue_computesSignedNetAndNeededBeforeGoal()
fun negativeMonthlyEarned_withZeroMonthlyDue_stillRequiresClearingDeficit()
fun positiveSurplus_computesMonthlyEarnedTowardGoalWithAndWithoutBankOverflow()
fun applyMoneyWaterfall_transitionsFromNegativeToBreakEvenDueMetGoalPaydownAndOverflow()
fun applyMoneyWaterfall_lumpSumFromNegativeWithDueAndZeroDue()
```

### `app/src/test/java/com/family/chorequest/ui/DeviceLayoutPolicyTest.kt` (60 lines | package: `com.family.chorequest.ui`)
```text
class DeviceLayoutPolicyTest
fun compactSlabPhonesLockToPortrait()
fun foldableUnfoldedAndTabletsAllowFreeRotation()
fun multiWindowModeNeverLocksOrientationOnCompactPhones()
fun undefinedOrNonPositiveScreenWidthDoesNotForceLock()
fun expandedViewportMatchesSw600Breakpoint()
fun effectiveContentWidthCapsAtMaxRpgWidth620Dp()
```

