# Time Tracker Android wrapper: notes for Claude

Capacitor 8 app for the web app in rfrancesco/TimeTracker (its CLAUDE.md has the data
invariants). `main` **bundles** it: submodule `web/` → `npm run web` (its `build:app`:
no service worker) → `www/` (git-ignored) → `cap sync`. No `server.url`, no INTERNET
(`tools:node="remove"` in the manifest). Web changes need a submodule bump
(`npm run update-web`) and a new APK. Branch `remote` = the old wrapper that loads
GitHub Pages (with the load-error retry and offline page). Owner's phone: Pixel 6a,
Android 17.

## Native code (android/app/src/main/java/io/github/rfrancesco/timetracker)
- `TimeTrackerPlugin`: plugin "TimeTracker": `showTimer({start,title,color,onColor,icon,promote,showTime})`,
  `hideTimer()`, `peekPendingStop()` + `clearPendingStop({start})` (old: `takePendingStop()`),
  `shareFile({name,text})`, `status()`, `openNotificationSettings()`, `haptic({kind})`, events `stop`
  (older versions) and `openTimer` (notification tapped while the app is open).
  Web side: `src/native.ts` in the web repo (a no-op in browsers; older wrappers
  must keep working, so methods are only added, never changed).
- `TimerNotification`: ongoing, no actions, tap opens the Timer. `promote` (the
  area's live update setting): `setRequestPromotedOngoing` → chip at the far left, top
  of the lock screen (may hide other icons); false → plain notification (ranks after
  messaging apps). `showTime` (running time On): system chronometer; false: no
  chronometer/"when", so an icon-only chip. Chip and notification share that clock.
  Public on the lock screen. Promoted notifications must not be colorized. Channel
  `running_timer` (DEFAULT importance, no sound/vibration: LOW counts as silent).
- Pending stop (peek/clear/take): only older versions recorded one (Stop action);
  kept so the plugin API never changes.
- Haptics: `haptic({kind: tick|long|confirm})` → `performHapticFeedback` (no VIBRATE
  permission). The WebView's own haptic feedback is disabled (its long-press buzz came
  on Android's schedule, not the web app's), so the web app's gestures decide.
- `status()` reports `longPressTimeout` (ViewConfiguration) for the web app's holds;
  `lastLoadError` only ever came from the `remote` wrapper (optional field, absent here).
- `MainActivity`: back = WebView goBack (the web app's history guards close dialogs);
  `onNewIntent` with the open-Timer extra → `openTimer` event.

## Principles
- Minimal permissions: POST_NOTIFICATIONS, POST_PROMOTED_NOTIFICATIONS (no INTERNET).
  No foreground service, no boot receiver.
- No suggestions/automation until the owner decides.

## Build
- CI: `.github/workflows/build.yml` (checks out the submodule, `npm run web`, every push →
  APK artifact; main + signing secrets → release for Obtainium). versionCode = run number.
  No signing secrets yet: debug-signed, so each new APK = export → uninstall → install →
  restore (the owner accepts this for now).
- Locally: `npm run build:debug`. In Claude's cloud sandbox the Gradle wrapper
  download is blocked; use a system Gradle 8.14 and `local.properties` with sdk.dir.
- Things only testable on the phone: the chip, lock-screen auth, share sheet,
  permission prompt, the bundled app starting with no network. Say so explicitly.
