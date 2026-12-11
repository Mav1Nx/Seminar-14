# PermissionsLab (uz.ttpu.permissionslab)

Seminar 14 hands-on tasks. Kotlin + Jetpack Compose. No extra permission library: the Activity Result API only.
Theory answers (Part A): `Permissions_Theory_Answers.docx`.

## How it was tested - read this first
There was **no emulator or phone** available (the PC has no hardware acceleration for the Android emulator).
So the app was **built** (`assembleDebug`) but **never run on a real device**. Every task is checked by **Robolectric**
tests on the JVM (13 tests, all pass). Robolectric runs the real Android framework code, and I simulate what the user does
(taps Deny, goes to Settings, comes back). Screenshots in `screenshots/` are real renders of the Compose screens made
by the tests, **not** photos of an emulator. The Android system dialogs and system Settings screens cannot be rendered this way,
so there is no screenshot of them: the tests check the intent that opens Settings instead.

API levels tested: **API 35** (default, `robolectric.properties`), **API 32 and API 34** (Task 6 only). `minSdk` is 24.

```
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest
```

## Tasks and commits
| Task | What | Code | Test |
|---|---|---|---|
| 1 | Kotlin model: denial states | `playground/PermissionModel.kt` | `Task1ModelTest` |
| 2 | Normal permissions, network state | `ui/NetworkScreen.kt`, manifest | `Task2NetworkTest` |
| 3 | Camera: 3 states + Settings after 2 denials | `ui/CameraScreen.kt` | `Task3CameraTest` |
| 4 | Special permission: overlay switch | `ui/OverlayScreen.kt` | `Task4OverlayTest` |
| 5 | One-time location | `ui/LocationScreen.kt` | `Task5LocationTest` |
| 6 | Bonus: POST_NOTIFICATIONS | `ui/NotificationScreen.kt` | `Task6NotificationTest` |

## Task 1 - output (same idea as slide 13)
```
start: granted=false rationale=false dialogShows=true
request 1 (deny):  dialog shown, DENY -> granted=false rationale=true dialogShows=true
request 2 (deny):  dialog shown, DENY -> granted=false rationale=false dialogShows=false
request 3 (ask):   no dialog, denied immediately -> granted=false rationale=false dialogShows=false
request 4 (allow): no dialog, denied immediately -> granted=false rationale=false dialogShows=false
```
`rationale` is true only after exactly one denial. After two denials the dialog never shows again, even when the user would allow.
Slide 13 prints the same first lines (`DENY -> rationale=true`, then `DENY -> rationale=false`, then "no dialog, denied immediately").

## Task 2 - normal permissions
INTERNET and ACCESS_NETWORK_STATE are in the manifest. The screen shows "Online" / "Offline" from `ConnectivityManager`.
No dialog, because a normal permission is granted at install time. The test simulates "no active network" and `isOnline()` becomes false.
**Not verified:** toggling real airplane mode, and removing the INTERNET line to see a `SecurityException` (Robolectric does not
enforce manifest permissions for network calls). These two checks need a real device.

## Task 3 - camera
Activity Result API (`RequestPermission`). States: granted / rationale / not granted / **denied twice -> "Open Settings"**.
The test goes: Request -> Deny -> Grant Permission -> Deny -> "Open Settings" button -> intent
`android.settings.APPLICATION_DETAILS_SETTINGS` with `package:uz.ttpu.permissionslab` -> permission granted in Settings -> back (ON_RESUME) -> "Camera permission granted!".
Screenshots: `task3_1_not_granted`, `task3_2_rationale`, `task3_3_open_settings_button`, `task3_4_granted`, plus `task3_state_*`.

## Task 4 - overlay
`SYSTEM_ALERT_WINDOW` in the manifest. Tapping the Switch opens `ACTION_MANAGE_OVERLAY_PERMISSION` for our package.
`LifecycleEventEffect(ON_RESUME)` re-reads `Settings.canDrawOverlays`, so the Switch turns on (or off) by itself after the user returns.
Screenshots: `task4_1_off`, `task4_2_on_after_return`, `task4_3_off_after_return`.

## Task 5 - one-time location (observation)
The screen requests `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` with `RequestMultiplePermissions`, reads the `Map<String, Boolean>`
and shows "precise", "approximate" or "none". The permission is read again on every ON_RESUME, not only once at start.
In the test I grant the permissions (like "Only this time"), the UI shows "precise"; then the app goes to the background, the permission is
taken away, and the user comes back: the UI shows **"none"** because it re-checked on resume. If it had been read once in `onCreate`, it would still show "precise" and
the next location call would fail. I simulated the system taking the permission away; I did **not** see the real "Only this time" dialog on a device.
Screenshots: `task5_1_none`, `task5_2_precise`, `task5_3_gone_after_return`, `task5_4_approximate`.

## Task 6 - notifications, API 32 vs API 34
| | API 32 | API 34 |
|---|---|---|
| permission request | none (skipped by the `SDK_INT >= 33` check) | `POST_NOTIFICATIONS` is requested first |
| notification sent | at once when the button is tapped (1 notification) | only after the user taps Allow (0 before, 1 after) |

## Submission checklist
* Commits: one per task (see `git log`).
* Screenshots: `screenshots/`.
* This README: API levels and the Task 5 observation.
* Git remote / GitHub link: **not created** (no remote was set up; push it yourself).
