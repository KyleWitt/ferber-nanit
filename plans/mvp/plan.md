# Ferber for Nanit — MVP Technical & TDD Plan

- **App Name:** Ferber for Nanit (`Code/ferber-nanit/`)
- **Feature Slug:** `mvp`
- **Date:** 2026-12-30
- **Source Spec:** `plans/mvp/research.md`
- **Tech Stack:** Native Android — Kotlin, Jetpack Compose, Gradle (Kotlin DSL)
- **Risk Score:** High

---

## 1. Tech Stack & Platform Decisions

- **Language & UI:** Kotlin + Jetpack Compose (Material 3) — native Android is required for `NotificationListenerService`, Doze-proof `AlarmManager`, `USAGE_MEDIA` audio/volume control, and lock-screen full-screen intents.
- **SDK Targets:** `minSdk = 29` (Android 10, matching the official Nanit app), `targetSdk = 35` (Android 15), `compileSdk = 35`.
- **Architecture:** Single-module (`:app`), unidirectional state flow (`StateFlow`), manual dependency injection via a lightweight `AppContainer` (no Hilt/Dagger boilerplate).
- **Persistence:** `androidx.datastore:datastore-preferences` (with Kotlinx Serialization JSON for the interval list) for atomic, corruption-resistant persistence of settings and active timer state across process death and reboots.
- **Nanit Target Package:** `com.nanit.baby` (official Nanit camera app), with optional toggle for `com.nanit.lite` (Nanit Sound & Light) and a configurable keyword filter (default: `"cry"`, `"crying"`) plus a debug "Recent Nanit Notifications" inspector so exact strings can be verified on-device.
- **Exact Timing & Doze Survival:**
  - Never rely on coroutine `delay()` alone for countdown expiration or settling reset.
  - Persist absolute deadlines (`countdownDeadlineMs`, `settlingDeadlineMs`, `escalationDeadlineMs`) in DataStore and schedule exact wakeups with `AlarmManager.setAlarmClock()` (for the main countdown expiration—Doze-exempt) and `AlarmManager.setExactAndAllowWhileIdle()` (for settling-window reset and alert escalation).
- **Foreground Services (Android 14/15 Compliant):**
  - `MonitoringForegroundService` (`foregroundServiceType="specialUse"` with manifest `<property>` explaining overnight baby-cry timer monitoring) holds active armed state and updates the ongoing status notification.
  - `AlarmForegroundService` (`foregroundServiceType="mediaPlayback"`) plays looping `AudioAttributes.USAGE_MEDIA` (`CONTENT_TYPE_MUSIC`) audio + vibration, requests `AUDIOFOCUS_GAIN_TRANSIENT`, snapshots and restores `STREAM_MUSIC` volume around playback, wakes the lock screen via `FullScreenIntent` (`AlarmActivity`), and ramps `STREAM_MUSIC` volume on escalation.
- **Testing Stack:** JUnit 4/5 + Truth, `kotlinx-coroutines-test`, Robolectric (for Android framework services/receivers), and Compose UI Test (`ui-test-junit4`).

---

## 2. Architecture & File Map

```text
app/src/main/java/com/ferbernanit/
├── FerberApp.kt                        # Application class initializing AppContainer & NotificationChannels
├── di/
│   └── AppContainer.kt                 # Manual DI graph (Clock, DataStore, StateEngine, Schedulers)
├── domain/
│   ├── model/
│   │   ├── FerberConfig.kt             # intervalsSec, settlingWindowSec, escalationDelaySec, resetHour, alertStartVolumePct (default 50), alertEscalatedVolumePct (default 90)
│   │   ├── FerberState.kt              # Sealed state: Disarmed, Armed, Counting, Alarming, Escalated, AwaitingCheckIn
│   │   └── CrySignal.kt                # timestampMs, source, rawTitle, rawText
│   ├── engine/
│   │   ├── FerberStateMachine.kt       # Pure, deterministic reducer (State + Event + NowMs -> NewState + SideEffects)
│   │   ├── FerberEvent.kt              # Arm, Disarm, CryDetected, SettlingExpired, CountdownExpired, EscalateAlarm, AcknowledgeAlarm, LeftTheRoom, CancelTimer, StepInterval, NightlyReset
│   │   └── FerberEffect.kt             # ScheduleCountdownAlarm, ScheduleSettlingCheck, ScheduleEscalation, CancelAlarms, StartAlarm, EscalateAlarmAudio, StopAlarm
│   └── signal/
│       ├── CrySignalSource.kt          # Interface for cry sources (enables future API/audio adapters)
│       └── NanitNotificationMatcher.kt # Pure filter: package name + text/channel matching
├── data/
│   ├── FerberRepository.kt             # DataStore persistence for FerberConfig + persisted FerberState
│   └── Clock.kt                        # Injectable time source (SystemClock.elapsedRealtime / currentTimeMillis)
├── service/
│   ├── NanitNotificationListener.kt    # NotificationListenerService -> NanitNotificationMatcher -> StateCoordinator
│   ├── StateCoordinator.kt             # Orchestrates Repository, FerberStateMachine, and EffectExecutor
│   ├── AlarmScheduler.kt               # Wraps AlarmManager (setAlarmClock / setExactAndAllowWhileIdle)
│   ├── TimerBroadcastReceiver.kt       # Receives exact-alarm intents (countdown, settling, escalation, nightly reset) & BOOT_COMPLETED
│   ├── MonitoringForegroundService.kt  # Overnight armed foreground service + live countdown notification
│   ├── AlarmForegroundService.kt       # USAGE_MEDIA MediaPlayer + Vibrator + STREAM_MUSIC volume snapshot/ramp/restore
│   └── HealthChecker.kt                # Checks NotificationListener, ExactAlarm, FSI (API 34+), DND PRIORITY_CATEGORY_MEDIA, STREAM_MUSIC == 0, Battery optimization
└── ui/
    ├── MainActivity.kt                 # Single-activity Compose host
    ├── AlarmActivity.kt                # Lock-screen full-screen alert UI (showWhenLocked, turnScreenOn, "Left the Room" + "Acknowledge")
    ├── MainViewModel.kt                # Exposes UI state + actions to Compose
    └── screens/
        ├── HomeScreen.kt               # Arm/Disarm toggle, live timer/status, current interval badge, manual overrides, "Left the Room"
        ├── SettingsScreen.kt           # Edit/reorder intervals, settling window, escalation delay, start/escalated alert volumes, reset time, Nanit filter debug log
        └── HealthBanner.kt             # Actionable permission/setup checklist (0-volume warning, DND Media sounds check, "Mute Nanit Cry Channel" reminder)
```

---

## 3. TDD Test Plan & Coverage Strategy

All business logic, state transitions, notification matching, volume handling, and persistence recovery must be written **Red first, Green second**.

### Unit Tests (`app/src/test/java/com/ferbernanit/`)
1. **`domain/engine/FerberStateMachineTest.kt`** *(Core — target 100% branch coverage)*
   - `Disarmed` ignores `CryDetected`.
   - `Armed` + `CryDetected` → `Counting` with `countdownDeadline = now + intervals[index]`, `settlingDeadline = now + settlingWindow`, emits `ScheduleCountdownAlarm` + `ScheduleSettlingCheck`.
   - `Counting` + `CryDetected` (before settling expires) → stays `Counting`, keeps original `countdownDeadline`, refreshes `settlingDeadline = now + settlingWindow`.
   - `Counting` + `SettlingExpired` (when `now >= settlingDeadline`) → returns to `Armed`, cancels countdown alarm, does **not** advance interval index.
   - `Counting` + `SettlingExpired` (stale/early alarm where `now < settlingDeadline`) → ignored.
   - `Counting` + `CountdownExpired` → `Alarming`, emits `StartAlarm` + schedules `Escalation`.
   - `Alarming` + `EscalateAlarm` → `Escalated`, emits `EscalateAlarmAudio`.
   - `Alarming` / `Escalated` / `AwaitingCheckIn` + `LeftTheRoom` → `Armed`, advances `currentIndex = min(index + 1, intervals.lastIndex)`, emits `StopAlarm` + `CancelAlarms`.
   - `NightlyReset` resets `currentIndex = 0` when `Armed` or `Disarmed`, without interrupting an active `Counting` or `Alarming` state.
   - Manual overrides: `CancelTimer` (`Counting` → `Armed`), `StepInterval(+1/-1)` clamped to valid bounds, `Disarm` stops everything.
2. **`domain/signal/NanitNotificationMatcherTest.kt`**
   - Matches `com.nanit.baby` with cry-related title/text (case-insensitive).
   - Ignores non-Nanit packages, Nanit motion/temperature/memory notifications, and ongoing/foreground Nanit notifications.
   - Supports optional `com.nanit.lite` toggle and custom keyword overrides.
3. **`data/FerberRepositoryTest.kt`**
   - Persists and reloads `FerberConfig` (custom intervals, settling window, escalation delay, start/escalated volumes).
   - Persists and reloads `FerberState` across simulated process death.
   - Handles corrupted/empty DataStore gracefully with safe defaults (`[180, 300, 600]`, settling `60s`, start volume `50%`, escalated `90%`).

### Integration & Reliability Tests (`app/src/test/` with Robolectric & `app/src/androidTest/`)
4. **`service/StateCoordinatorRecoveryTest.kt`** *(High-Risk Reliability)*
   - Simulates process death mid-countdown (`Counting` persisted with future deadline) → re-hydrating `StateCoordinator` re-schedules exact alarms.
   - Simulates process death where `countdownDeadline` passed while dead → immediately transitions to `Alarming`.
   - Simulates `BOOT_COMPLETED` receiver restoring armed state and pending alarms.
5. **`service/AlarmSchedulerAndAudioTest.kt`** *(Robolectric)*
   - Verifies `setAlarmClock()` is used for countdown expiration and `setExactAndAllowWhileIdle()` for settling/escalation.
   - Verifies `CancelAlarms` cancels all pending intents cleanly.
   - Verifies `AlarmForegroundService` snapshots `STREAM_MUSIC` volume on `StartAlarm`, sets it to `alertStartVolumePct`, ramps to `alertEscalatedVolumePct` on `EscalateAlarmAudio`, and restores the snapshotted volume on `StopAlarm`.
   - Verifies `HealthChecker` flags `STREAM_MUSIC == 0`, `alertStartVolumePct == 0`, and DND blocking `PRIORITY_CATEGORY_MEDIA`.
6. **`ui/HomeAndSettingsUiTest.kt`** *(Compose UI Test)*
   - Adding, editing, and deleting intervals and adjusting alert volumes in `SettingsScreen`.
   - Arming/disarming, seeing countdown status, seeing the 0-volume warning banner when applicable, and tapping **"Left the Room"** to advance interval.

### Exact Test Commands
```bash
# Unit + Robolectric tests (fast, run on every Red/Green cycle)
./gradlew testDebugUnitTest

# Instrumentation / Compose UI tests (requires emulator or device)
./gradlew connectedDebugAndroidTest
```

---

## 4. Ordered Implementation Steps (Red → Green Slices)

1. **Slice 1 — Project Scaffold & Build Setup**
   - Initialize Gradle Kotlin DSL project (`minSdk 29`, `targetSdk 35`), Compose, DataStore, Serialization, JUnit, Coroutines Test, Robolectric. Verify `./gradlew testDebugUnitTest` runs cleanly.
2. **Slice 2 — Core State Machine (`FR-2`, `FR-3`, `FR-5`, `FR-6`, `FR-7`)**
   - **Red:** Write `FerberStateMachineTest.kt` covering all transitions, stale-alarm guards, clamping, and nightly reset.
   - **Green:** Implement `FerberConfig`, `FerberState`, `FerberEvent`, `FerberEffect`, and `FerberStateMachine`.
3. **Slice 3 — Nanit Notification Matcher (`FR-1`)**
   - **Red:** Write `NanitNotificationMatcherTest.kt` for `com.nanit.baby`, cry vs. non-cry alerts, and ongoing notifications.
   - **Green:** Implement `CrySignalSource` interface and `NanitNotificationMatcher`.
4. **Slice 4 — Persistence & Process-Death Recovery (`FR-2`, NFR Reliability)**
   - **Red:** Write `FerberRepositoryTest.kt` and `StateCoordinatorRecoveryTest.kt`.
   - **Green:** Implement `FerberRepository` (DataStore), `Clock`, `StateCoordinator`, and `TimerBroadcastReceiver` (including `BOOT_COMPLETED`).
5. **Slice 5 — Exact Alarms, Foreground Services & Media-Stream Alert (`FR-1`, `FR-4`, `FR-5`)**
   - **Red:** Write `AlarmSchedulerAndAudioTest.kt` (Robolectric).
   - **Green:** Implement `AlarmScheduler`, `NanitNotificationListener`, `MonitoringForegroundService`, `AlarmForegroundService` (`USAGE_MEDIA` + volume snapshot/ramp/restore), and `AlarmActivity` (lock-screen FSI with **"Acknowledge"** and **"Left the Room"**).
6. **Slice 6 — Health Checks & Compose UI (`FR-2`, `FR-5`, `FR-7`, `FR-8`)**
   - **Red:** Write `HomeAndSettingsUiTest.kt`.
   - **Green:** Implement `HealthChecker`, `HealthBanner` (Notification Listener, Exact Alarm, Android 14+ FSI, DND `PRIORITY_CATEGORY_MEDIA`, `STREAM_MUSIC == 0` warning, Battery Optimization, + Nanit channel mute reminder), `MainViewModel`, `HomeScreen`, and `SettingsScreen`.

---

## 5. Verification & Manual Test Preview (for `test` Gate)

- **Automated (Emulator / ADB):**
  - Run `./gradlew testDebugUnitTest` and `./gradlew connectedDebugAndroidTest`.
  - Inject synthetic notifications via ADB or debug test button to verify `Armed → Counting → Settling Reset` and `Armed → Counting → Alarming → Escalated → Left the Room`.
  - Force-stop process mid-countdown via `adb shell am force-stop` and verify state recovery.
- **Manual (Physical Device with Nanit):**
  - Trigger a real Nanit Cry Detection alert (or inspect Nanit's exact notification text in the debug log) to confirm `NanitNotificationMatcher` matches it and Nanit's own channel is muted.
  - Set media volume to `0` and verify the app's warning banner appears.
  - Lock phone, enable Do Not Disturb (with Media sounds allowed), let countdown expire, and verify `AlarmActivity` wakes the screen and plays over `STREAM_MUSIC` (headphones-only when connected), escalates if ignored, and restores original media volume on dismiss.

---

## 6. Adversarial Review Notes (High Risk)

### Blocking Findings (Resolved in Plan)
1. **B-1 (Coroutine timers die in Doze):** Using `delay()` for the 3–10m countdown or 60s settling window will drift or freeze under Doze.
   - *Resolution:* All deadlines are persisted as timestamps and driven by `AlarmManager.setAlarmClock()` (countdown) and `setExactAndAllowWhileIdle()` (settling/escalation), with `FerberStateMachine` validating `now >= deadline` on wake.
2. **B-2 (Android 14/15 Foreground Service types & FSI restrictions):** Untyped foreground services crash on API 34+, and `USE_FULL_SCREEN_INTENT` is denied by default for non-clock apps on API 34+.
   - *Resolution:* Declared explicit `specialUse` (monitoring) and `mediaPlayback` (alert) FGS types; `HealthChecker` checks `NotificationManager.canUseFullScreenIntent()` and routes the user to `ACTION_MANAGE_APP_USE_FULL_SCREEN_INTENT` during setup, with high-priority heads-up + `USAGE_MEDIA` audio as fallback.
3. **B-3 (Nanit notification text uncertainty):** Hardcoding a single exact Nanit string risks silent failure if Nanit tweaks copy or localization.
   - *Resolution:* `NanitNotificationMatcher` uses case-insensitive keyword matching (`"cry"`, `"crying"`) scoped to `com.nanit.baby` + exposes a "Recent Nanit Notifications" debug log in Settings.
4. **B-4 (`USAGE_MEDIA` silent failure under DND or 0 volume):** Unlike `USAGE_ALARM`, `USAGE_MEDIA` can be silenced by DND or a muted media slider.
   - *Resolution:* `AlarmForegroundService` snapshots `STREAM_MUSIC` volume, sets/ramps to configured `alertStartVolumePct` / `alertEscalatedVolumePct`, and restores on stop; `HealthChecker` warns if `STREAM_MUSIC == 0`, `alertStartVolumePct == 0`, or DND blocks `PRIORITY_CATEGORY_MEDIA`.

### Non-Blocking Findings (Watch During `implement`)
- **NB-1 (`NotificationListenerService` rebind):** After app updates or OEM kills, call `NotificationListenerService.requestRebind()` when arming if the listener isn't bound.
