# Vivo X300 / Android 16 Reliability Design

## Goal

Adapt Android-Touch-Helper for a Vivo X300 running OriginOS 6 on Android 16 without adding network access, Shizuku, or root requirements. The app may receive a one-time ADB grant of `android.permission.WRITE_SECURE_SETTINGS` so it can repair its own accessibility-service state.

## Acceptance Criteria

1. The source is maintained in `zinego/Android-Touch-Helper` with upstream attribution and the existing license preserved.
2. The built APK does not request `android.permission.INTERNET`.
3. The app compiles and targets Android 16 / API 36.
4. Ad skipping works on the connected Vivo X300 using the existing keyword, widget, and position mechanisms.
5. Pressing Home, switching apps, locking the screen, and unlocking the screen do not stop the accessibility service.
6. Removing the app's recent-task card causes the service to recover within 15 seconds without manually toggling accessibility.
7. After a phone reboot, recovery completes automatically after the first user unlock.
8. Recovery uses a one-time ADB grant of `WRITE_SECURE_SETTINGS`; it does not require Shizuku or root.
9. The repository produces an installable APK and documents installation, ADB authorization, recovery behavior, and permission revocation.
10. Completion requires real-device ADB evidence from the Vivo X300, not only build or unit-test results.

## Current Evidence

The connected device is a Vivo V2509A running Android 16 / API 36 and OriginOS build `PD2509_A_16.0.28.36.W10.V000L1`. Controlled testing with GKD showed that pressing Home preserves the process and bound accessibility service, while removing its recent-task card immediately records an application exit with `reason=LOW_MEMORY` and `description=single-cleaner`. The accessibility service then moves to the crashed set and `accessibility_enabled` changes from `1` to `0` even though the component remains in `enabled_accessibility_services`.

The upstream Android-Touch-Helper targets API 35, runs its UI and accessibility service in the default process, has no foreground recovery service, and has no privileged accessibility-state repair path.

## Architecture

### Process separation

The activity remains in the default application process. The accessibility service and recovery guardian run in a dedicated `:service` process so removing the UI task does not inherently remove the service runtime.

### Accessibility service

`TouchHelperService` remains the only component that inspects accessibility nodes and performs gestures. Existing ad-detection behavior stays in scope; unrelated rule-engine redesign is out of scope.

The service publishes explicit connected, disconnected, interrupted, and destroyed state to the recovery coordinator. Cleanup must unregister receivers and stop executors so repeated OriginOS restarts do not leak resources.

### Guardian foreground service

A new `GuardianService` starts while protection is enabled and displays a low-importance ongoing notification. It uses `START_STICKY`, monitors accessibility binding state, and invokes recovery only when the state is inconsistent. It must not perform network operations or collect telemetry.

`onTaskRemoved` records the event and requests an immediate recovery check. Process separation and system service restart are the primary recovery mechanisms; task removal callbacks are treated as a signal, not as the sole guarantee.

### Recovery coordinator

A single `RecoveryCoordinator` owns accessibility-state inspection and repair. It distinguishes:

- disabled by the user;
- enabled and bound;
- component listed but global accessibility disabled;
- enabled but disconnected or crashed;
- missing `WRITE_SECURE_SETTINGS` authorization.

Recovery never overrides an explicit user disable action. A missing app component is treated as an explicit disable and is never restored automatically. For the observed Vivo `single-cleaner` failure—this app's component remains listed while the global accessibility flag changes to `0`—the coordinator uses `WRITE_SECURE_SETTINGS` only to set the global flag back to `1` and request a fresh system bind. It never writes the enabled-component list, so other accessibility services are preserved by construction. Writes are idempotent and followed by state verification.

### Recovery triggers

Recovery checks run after:

- application/service process creation;
- foreground guardian restart;
- recent-task removal;
- boot completion and first user unlock;
- application replacement/update;
- screen unlock;
- a bounded periodic health check while protection is enabled.

Repeated failures use bounded backoff and surface a diagnostic state instead of spinning indefinitely.

## Android 16 Compatibility

- Move `compileSdk` and `targetSdk` to API 36.
- Upgrade the Android Gradle Plugin, Gradle wrapper, and AndroidX dependencies only as required for API 36 and JDK 17 compatibility.
- Declare the foreground-service permission and an appropriate Android 16 foreground-service type/subtype.
- Use explicit receiver export rules and context receiver flags required by modern Android versions.
- Add boot and package-replacement receivers with the minimum required permissions.
- Remove obsolete storage permissions if the current implementation does not require them on supported Android versions.
- Do not add `INTERNET`, analytics SDKs, remote update checks, or remote rule downloads.

## Permission and Safety Model

The application requests no network permission. Accessibility remains necessary for screen inspection and simulated taps. `WRITE_SECURE_SETTINGS` is declared but cannot be granted by the app; setup documentation provides the exact ADB grant and revoke commands.

The UI clearly reports whether the privileged permission is granted and whether automatic recovery is operational. Secure-setting repair preserves the complete existing accessibility-service list so it cannot disable TalkBack or another user-enabled service.

## Testing

### Automated checks

- Unit tests for accessibility-setting parsing, preservation, repair decisions, and backoff.
- Lifecycle tests for explicit user disable versus unexpected disconnect.
- Manifest tests that fail if `android.permission.INTERNET` appears.
- Debug and release builds on JDK 17 / API 36.
- Static inspection of the final APK permissions and declared components.

### Vivo X300 acceptance

Install a test build by ADB, grant `WRITE_SECURE_SETTINGS`, enable protection once, and collect timestamped evidence for:

1. initial service binding and a representative skip action;
2. 60 seconds after pressing Home;
3. lock and unlock;
4. removal of the recent-task card, checked repeatedly for 15 seconds;
5. reboot and first unlock;
6. permission revocation and graceful degraded behavior.

For every scenario, record the process ID, foreground-service state, `accessibility_enabled`, enabled component list, bound/crashed service sets, and relevant process-exit information.

## Delivery

- Push implementation to `zinego/Android-Touch-Helper` on a feature branch.
- Provide a reviewed commit history and an installable APK.
- Document installation and ADB setup in both English and Chinese README content.
- Report any OriginOS behavior that cannot be overcome without Shizuku or root with exact ADB evidence; do not claim completion unless all acceptance criteria pass or the user explicitly revises them.
