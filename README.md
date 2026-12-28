# Namma Hasiru

An offline-first Android app for tree-plantation volunteers: log each sapling with a photo and GPS fix, get a reminder 90 days later, and record whether it survived.

"Namma Hasiru" is Kannada for "our green". The app label is "Namma-Hasiru Plantation Tracker".

## What it does

- Records a sapling with a camera photo, device GPS coordinates, a species chosen from a built-in list, and an optional note (200 characters max).
- Schedules a one-time background job per sapling that posts a notification 90 days after planting.
- Opens the status screen straight from that notification through a deep link (`nammahasiru://status/{id}`), where the volunteer marks the sapling Alive or Died.
- Shows a survival score (alive / total, as a percentage) with Total, Alive, Pending and Died counts.
- Plots every sapling on a Google Map with markers coloured by status and filter chips for All / Alive / Pending / Died.
- Ranks species by observed survival rate, computed by a SQL view over the local data.
- Lists pending saplings with the number of days until (or since) their 90-day check.

All data stays on the device. There is no account, backend or sync.

## Screens

| Screen | Route | Purpose |
| --- | --- | --- |
| Home (dashboard) | `home` | Survival score, four counters, shortcuts to the other screens |
| Tree Map | `map` | Google Map with status-coloured markers, status filter, card with an "Update Status" action |
| Species Guide | `species` | Searchable list of species with survival rate, count and a recommendation badge |
| Profile | `profile` | The same counters as a volunteer summary, plus the app version |
| New Plant | `new_plant` | CameraX preview and capture, GPS refresh, species picker, notes, save |
| Reminders | `reminders` | Pending saplings and their 90-day check dates |
| Update Status | `status_update/{id}` | Planting photo, planting date, days since planting, Alive / Died buttons |

The first four are bottom-navigation tabs. The other three are pushed on top and hide the bottom bar.

## Architecture

Single-activity Jetpack Compose app using MVVM. Each screen has a `ViewModel` that exposes a `StateFlow` of an immutable UI-state class. ViewModels depend on repository interfaces, which are wired by hand in an `AppContainer` owned by the `Application` class (no DI framework).

```mermaid
flowchart TD
    subgraph UI["UI: Jetpack Compose + Navigation Compose"]
        MA[MainActivity] --> APP[NammaHasiruApp<br/>Scaffold + bottom bar]
        APP --> NAV[NammaHasiruNavHost]
        NAV --> S1[Dashboard]
        NAV --> S2[Tree Map]
        NAV --> S3[Species Guide]
        NAV --> S4[Profile]
        NAV --> S5[New Plant]
        NAV --> S6[Reminders]
        NAV --> S7[Update Status]
    end

    subgraph VM["ViewModels: StateFlow UI state"]
        VMS[One ViewModel per screen<br/>built by AppViewModelProvider]
    end

    subgraph DATA["Data layer"]
        SR[SaplingRepository]
        LR[LocationRepository]
        DAO[SaplingDao]
        DB[(Room: saplings table<br/>species_stats view)]
    end

    subgraph PLATFORM["Device and Google services"]
        CAM[CameraX]
        GPS[Fused Location Provider]
        MAP[Google Maps SDK]
        WM[WorkManager]
        WRK[SaplingReminderWorker]
        NOTIF[Notification]
    end

    S1 & S2 & S3 & S4 & S5 & S6 & S7 --> VMS
    VMS --> SR
    VMS --> LR
    SR --> DAO --> DB
    SR -- "enqueue, 90-day delay" --> WM
    WM --> WRK
    WRK -- "reads sapling" --> DB
    WRK --> NOTIF
    NOTIF -- "deep link nammahasiru://status/id" --> S7
    LR --> GPS
    S5 --> CAM
    S2 --> MAP
```

Data flow for a new sapling:

1. `NewPlantScreen` requests camera, location and (Android 13+) notification permissions.
2. CameraX writes a JPEG to the app's own pictures directory; `LocationRepository` asks the fused location provider for a high-accuracy fix and falls back to the last known location.
3. `DefaultSaplingRepository.insertSapling` inserts the row in a Room transaction, then enqueues a unique `OneTimeWorkRequest` with a 90-day initial delay.
4. Room `Flow` queries update the dashboard, map, species guide and reminders automatically.
5. After 90 days `SaplingReminderWorker` checks that the sapling is still `PENDING` and posts a notification. Saving a status cancels the pending work.

## Tech stack

| Area | Choice | Version |
| --- | --- | --- |
| Language | Kotlin | 2.0.21 |
| UI | Jetpack Compose, Material 3 | Compose BOM 2024.05.00 |
| Navigation | Navigation Compose | 2.7.7 |
| State | ViewModel + Kotlin Flow / StateFlow | Lifecycle 2.8.0, Coroutines 1.8.0 |
| Persistence | Room (entity, DAO, database view), kapt | 2.6.1 |
| Background work | WorkManager | 2.9.0 |
| Camera | CameraX (camera2, lifecycle, view) | 1.3.3 |
| Location | Play Services Location | 21.2.0 |
| Maps | Maps Compose, Play Services Maps | 4.3.3, 18.2.0 |
| Images | Coil Compose | 2.6.0 |
| Build | Android Gradle Plugin, Gradle wrapper, version catalog | AGP 8.7.3, Gradle 9.3.1 |

Android configuration: `minSdk` 26, `targetSdk` 35, `compileSdk` 35, Java 11 bytecode target. The Gradle daemon is pinned to JDK 21 (`gradle/gradle-daemon-jvm.properties`).

## Getting started

Requirements:

- Android Studio with Android SDK Platform 35.
- A device or emulator on Android 8.0 (API 26) or newer, with Google Play services and a camera.
- A Google Maps API key with "Maps SDK for Android" enabled (for the Map tab).

Steps:

1. Clone the repository.

   ```bash
   git clone https://github.com/maazahmed17/Namma-Hasiru.git
   ```

2. Open the folder in Android Studio and let Gradle sync. Android Studio creates `local.properties` with your SDK path.

3. Add your Maps key to `local.properties`. This file is git-ignored.

   ```properties
   MAPS_API_KEY=your_key_here
   ```

   `app/build.gradle.kts` reads this value and injects it into the manifest. If it is missing the script falls back to an empty string, so the project still configures, but the Map tab will not work.

4. Run the `app` configuration from Android Studio, or use the wrapper:

   ```bash
   ./gradlew assembleDebug     # APK at app/build/outputs/apk/debug/
   ./gradlew installDebug      # install on a connected device
   ```

   On Windows use `gradlew.bat` instead of `./gradlew`.

There are no environment variables and no server to start.

## Project structure

```text
app/src/main/java/com/example/nammahasiru/
├── MainActivity.kt               single activity, hosts Compose
├── NammaHasiruApp.kt             Scaffold and bottom navigation bar
├── NammaHasiruApplication.kt     notification channel, AppContainer (manual DI)
├── NammaHasiruDatabase.kt        Room database (version 2)
├── data/
│   ├── SaplingDao.kt             queries, all reads exposed as Flow
│   ├── SaplingRepository.kt      interface + implementation, schedules reminders
│   └── LocationRepository.kt     fused location wrapper
├── model/
│   ├── Sapling.kt                entity and status constants
│   ├── SpeciesStats.kt           Room database view (survival rate per species)
│   └── SpeciesCatalog.kt         built-in species list and fallback rates
├── ui/
│   ├── AppViewModelProvider.kt   ViewModel factory
│   ├── navigation/               routes and NavHost
│   ├── dashboard/  treemap/  speciesguide/  profile/
│   ├── newplant/   reminders/    statusupdate/
│   └── theme/                    colours, Nunito typography
└── worker/
    └── SaplingReminderWorker.kt  90-day notification
```

## Status and limitations

This is a working prototype, not a released app.

- **Local only.** The "Community Survival Score" is computed from saplings stored on this one device. There is no backend, login or sharing between volunteers.
- **Species list is fixed.** A sapling can only be saved with one of ten hard-coded species names.
- **Placeholder survival rates.** Until five saplings have been marked Alive or Died, the Species Guide shows hard-coded illustrative rates from `SpeciesCatalog`, not measured data. The screen labels this state.
- **Status is one-way.** A sapling can move from Pending to Alive or Died once. There is no edit or delete in the UI, although the repository supports delete.
- **Unused fields.** `growthPhotoPath` is never written, and notes are saved but not shown on any screen. `READ_MEDIA_IMAGES` is declared in the manifest but not used.
- **Destructive migrations.** Room uses `fallbackToDestructiveMigration()` with no exported schema, so a schema change wipes local data.
- **No real tests.** Only the Android Studio template tests exist. There is no CI, so the Gradle 9.3.1 / AGP 8.7.3 pairing is only as tested as the last local build.
- **English only, light theme only.** Most UI strings are hard-coded in Kotlin rather than in `strings.xml`.
- **Not release-ready.** The application ID is still `com.example.nammahasiru`, there is no signing configuration, and minification is off.
- **Reminder delivery depends on the OS.** The job requires the battery not to be low, and notifications need the Android 13+ runtime permission.
- **No prebuilt APK.** Build it from source with the steps above.

## Acknowledgements

The manual dependency-injection layout (`AppContainer`, `AppViewModelProvider`, repository-over-DAO with `Flow`) follows the pattern taught in Google's "Android Basics with Compose" Room codelabs. The typeface is Nunito.

## Author

Maaz Ahmed · [github.com/maazahmed17](https://github.com/maazahmed17)
