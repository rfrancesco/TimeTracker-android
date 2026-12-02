# Tracker for Android

The [Time Tracker web app](https://github.com/rfrancesco/TimeTracker) packaged for
Android with Capacitor 8. The web app is **bundled inside the APK** (git submodule
`web/`, built with `npm run build:app`), so the app needs no network at all; a web
change reaches the phone with a new APK. It adds one thing a PWA can't do: a **running-timer notification** that Android 16+ promotes
to a **Live Update** (status-bar chip with the elapsed time).

- Per area: a live update (area icon at the far left of the status bar, top of the
  lock screen) or a plain notification (Settings → Android app → Live updates), and
  whether the running time ticks (Settings → Appearance → Running time: Off · App only
  · On). Tapping the notification opens the Timer.
- Data stays in the web app's storage on the phone. The wrapper only mirrors the timer.

Permissions: notifications and promoted notifications. No Internet.

The branch **`remote`** keeps the earlier thin wrapper that loads the web app from
GitHub Pages instead (web updates without reinstalling; needs Internet).

## Builds

Every push builds an APK (Actions → the run → Artifacts). On `main`, a signed
build is also published as a release `v1.0.<run>`. Point
[Obtainium](https://github.com/ImranR98/Obtainium) at this repo to get updates.

### Signing key (one-time)

Android only installs an update if it's signed with the same key as the installed
app. Create a key once, keep a copy somewhere safe, and add it as repository
secrets (Settings → Secrets and variables → Actions):

```bash
keytool -genkeypair -keystore timetracker.jks -alias timetracker -keyalg RSA -keysize 4096 -validity 36500
base64 -w0 timetracker.jks   # → secret KEYSTORE_BASE64
```

Secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`timetracker`),
`KEY_PASSWORD`. Without them, CI builds a debug-signed APK whose key changes
on every run, so it can't be installed over a previous build, and no release is published.

## Updating the web app

```bash
npm run update-web    # moves web/ to the latest TimeTracker main
git commit -am "Web app: <what changed>" && git push   # CI builds the new APK
```

## Local build

Needs JDK 21, the Android SDK (platform 36) and Node 22.

```bash
git submodule update --init
npm ci
npm run build:debug   # builds web/ into www/, syncs, → android/app/build/outputs/apk/debug/app-debug.apk
```

## Moving data

The app's storage is separate from Chrome's, and the bundled app's from the old
wrapper's (`remote`, a different address), so moving between them means a backup. In the
PWA: Settings → Export backup; in the app: Settings → Restore backup.
