# Ferber for Nanit — MVP Requirements

- **App Name:** Ferber for Nanit (`Code/ferber-nanit/`)
- **Feature Slug:** `mvp`
- **Date:** 2026-12-30
- **Status:** Research Complete
- **Risk Score:** High

---

## Problem & Goal

During Ferber sleep training, parents need to wait a progressively increasing interval before checking on a crying baby—without being woken up by every brief fuss or having to manually watch a clock in the dark.

**Goal:** Automatically detect crying via Nanit's Cry Detection notifications, run a Ferber-style countdown (with settling-pause/reset logic), and only wake the parents with an unmissable media-stream alert if the baby is still crying when the interval expires.

---

## User Flows

1. **Nightly Setup**
   - Parent opens the app, reviews or edits the ordered list of check-in intervals (e.g., `3m, 5m, 10m, 10m`), verifies the settling-reset duration (default `60s`) and alert volume levels, and arms monitoring for the night.
2. **Cry Detected → Self-Settles**
   - The official Nanit app posts a Cry Detection notification (with Nanit's own notification channel muted).
   - Ferber for Nanit intercepts the notification via `NotificationListenerService` and starts the current interval timer (e.g., `3m`).
   - If no new cry notification arrives within the configured quiet/settling window (default `60s`), the main timer resets to `3m` and monitoring resumes. Parents are never woken.
   - If another cry notification arrives before the settling window elapses, the countdown continues toward `0:00`.
3. **Cry Detected → Timer Expires → Wake Parents**
   - Cry notifications keep the countdown active until it reaches `0:00`.
   - The app fires a persistent media-stream (`USAGE_MEDIA`) alert at the configured starting volume (routing to headphones only when connected, or speaker otherwise).
   - If unacknowledged past a configurable grace period, the alert escalates (louder media volume / stronger vibration / persistent re-alert).
   - Parent acknowledges the alert (restoring their original media volume) and attends to the baby.
4. **Check-In Complete → Escalate Interval**
   - When the parent leaves the nursery, they tap **"Left the Room"** (check-in complete).
   - The app advances to the next interval in the sequence (e.g., `3m` → `5m`; clamps at the last interval if at the end) and re-arms monitoring.
5. **Nightly Reset**
   - After a configurable quiet window or at a scheduled reset time (e.g., daytime), the active interval index resets to the first interval for the next night.

---

## Functional Requirements

- **FR-1 (Nanit Notification Ingestion):** Intercept Cry Detection notifications from the official Nanit Android app via `NotificationListenerService` while armed, without waking the parent on initial cry detection. Keep the signal source behind an abstraction so alternative sources (e.g., unofficial API or audio) can be added post-MVP.
- **FR-2 (Configurable Interval Sequence):** Allow parents to manually configure an ordered list of wait intervals (in minutes/seconds) and reorder/add/remove entries.
- **FR-3 (Settling-Reset Heuristic):** Use a configurable quiet/settling window (default `60s`). If no new cry signal arrives before the quiet window elapses, reset the current countdown to its full duration; if a cry signal arrives before reset, keep the countdown running.
- **FR-4 (Media-Stream Escalating Alert):** When the countdown reaches `0:00`, trigger a persistent alert over Android's media stream (`USAGE_MEDIA` / `STREAM_MUSIC`) so it routes like music (headphones-only when connected). Allow parents to configure the starting alert volume and escalated volume in Settings, restore the device's prior media volume on dismiss, and escalate in intensity if unacknowledged after a configurable grace period.
- **FR-5 (Manual Check-In Progression):** Provide a prominent **"Left the Room"** action (accessible from the alert/lock screen and main screen) that dismisses any active alert, restores media volume, advances to the next configured interval, and re-arms monitoring.
- **FR-6 (Automatic Sequence Reset):** Automatically reset the interval pointer back to index 0 for the next night (via scheduled reset time or configurable extended-quiet threshold).
- **FR-7 (Manual Override Controls):** Allow parents to manually arm/disarm, cancel an active timer, or manually step the current interval up/down.
- **FR-8 (Health & Setup Status):** Clearly surface when Notification Listener access, exact alarm permission, full-screen intent permission (Android 14+), DND "Media sounds" policy, or battery optimization exclusions are missing or revoked. Display a live warning in the app whenever the device's media volume or configured alert volume is `0`, and include a setup reminder to mute the official Nanit app's Cry Detection notification channel.

---

## Non-Functional Requirements

- **Reliability (Failure-Critical):** Must survive overnight Android Doze mode, screen lock, and OS process death without losing timer state or missing an alert.
- **Android Capabilities Needed:**
  - `NotificationListenerService` for intercepting official Nanit app notifications.
  - Foreground services for overnight armed state and active media-stream alert playback.
  - Exact alarm scheduling (`SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM`).
  - Media-stream audio routing (`USAGE_MEDIA` / `STREAM_MUSIC`) with volume snapshot/restore.
  - Full-screen intent (`USE_FULL_SCREEN_INTENT`) for lock-screen wake-up, with explicit onboarding/settings redirect on Android 14+.
- **Battery:** Reasonable overnight drain (8–12 hours, plugged in or on battery).
- **Privacy & Security:** All timer state and notification filtering stay strictly local on-device; no Nanit credentials stored or transmitted.
- **Default Stack Preference:** Native Android (Kotlin + Jetpack Compose) — final stack decision deferred to `plan`.

---

## Out of Scope (MVP)

- Unofficial Nanit API login/polling or live RTMP/WebRTC audio stream analysis.
- Built-in multi-night Ferber preset tables (parents manually update intervals for now).
- Multi-device / multi-parent real-time sync.
- Live video streaming or replacing the official Nanit app.
- Historical sleep analytics, charts, or cloud backup.
- Automatic "parent left the room" detection via Nanit motion/camera events.

---

## Acceptance Criteria

- [ ] Parent can configure a custom list of intervals (e.g., `3m, 5m, 10m`), settling-reset window (e.g., `60s`), and starting/escalated alert volumes, and those settings persist across app restarts.
- [ ] An intercepted Nanit cry notification starts the current interval countdown without playing an alert.
- [ ] If no further cry notifications arrive within the settling-reset window, the countdown resets to full duration and no alert fires.
- [ ] If cry notifications continue arriving before the settling-reset window elapses, the countdown reaches `0:00` and fires the media-stream alert.
- [ ] When the countdown reaches `0:00` while the phone is locked and in Do Not Disturb mode (with Media sounds allowed), the alert wakes the screen and plays audibly over `STREAM_MUSIC` at the configured starting volume until acknowledged.
- [ ] Leaving the alert unacknowledged past the escalation threshold audibly/haptically increases alert urgency to the escalated volume.
- [ ] Dismissing the alert or tapping **"Left the Room"** restores the user's prior media volume, advances to the next interval (clamping at the final interval), and re-arms monitoring.
- [ ] The app displays a clear warning whenever the device's media volume or configured alert volume is `0`, or when DND blocks Media sounds.
- [ ] Killing and restarting the app mid-countdown restores the active timer state accurately.
- [ ] The interval index resets to the first interval automatically on the next night.

---

## Complexity & Risk Assessment

**Overall Score: High**

Triggered risk factors:
1. **Complex code:** Dual-timer state machine (armed → crying/counting → settling/reset → alarming → escalated → awaiting check-in) interacting with asynchronous external notifications and process-death recovery.
2. **Performance-sensitive / OS-constrained:** Overnight foreground service, wake locks, Doze mode, and Android 14+ background/FSI restrictions.
3. **Failure-critical:** A missed alert leaves a baby crying indefinitely; a false alert wakes exhausted parents unnecessarily.

**Key Unknowns for `plan` to Investigate:**
- Exact package name, notification channel, title/text format, and re-notification cooldown of the official Nanit Android app's Cry Detection alerts.
- Whether Nanit's cooldown between consecutive cry notifications is shorter or longer than a 60s settling window.
- Ensuring `STREAM_MUSIC` volume restoration is reliable even if the alert service is killed unexpectedly.

---

## Adversarial Review Notes

### Blocking Findings (Resolved)
- **B-1 ("Stopped crying" signal absent in Nanit notifications):** *Resolved.* MVP uses an event-absence settling heuristic (Option A): if no new cry notification arrives within the configurable quiet window, the timer resets. Continuous audio analysis (Option B) is explicitly deferred to post-MVP due to RTMP/WebRTC and `AudioPlaybackCapture` complexity.
- **B-2 (Cry-detection source unspecified):** *Resolved.* MVP targets `NotificationListenerService` intercepting the official Nanit app's Cry Detection alerts, placed behind a clean signal interface for future extensibility.

### Non-Blocking Findings (Carried to `plan`)
- **NB-1 (Android 14+ `USE_FULL_SCREEN_INTENT`):** Check `canUseFullScreenIntent()` during onboarding and link to Settings, with a high-priority heads-up + media-stream fallback.
- **NB-2 (DND "Media sounds" & 0-volume safeguard):** Verify/warn during onboarding and on the Home screen if DND blocks Media sounds or if device/configured media volume is `0`.
- **NB-3 (Accidental Nanit notification sound):** Include an onboarding step instructing parents to silence the official Nanit app's Cry Detection channel.
