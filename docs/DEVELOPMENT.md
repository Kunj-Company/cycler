# Developing Cycler

## Build from source

Needs JDK 17 and the Android SDK (platform 36, build-tools 35/36).

```sh
./gradlew assembleDebug          # debug APK
./gradlew testDebugUnitTest      # unit tests and screenshot renders
```

Or open the folder in Android Studio and press Run.

Helpers in [`scripts/`](../scripts):

| Script | Does |
|---|---|
| `run-emulator.sh` | Starts the `cycler_api35` emulator and waits for it to boot |
| `install-debug.sh` | Builds, installs and opens the debug APK with location granted |
| `gps-ride.sh [min] [km/h]` | Feeds the emulator a moving GPS track, so a ride can be recorded |

### Stats server

The server that receives usage stats is a Cloudflare Worker with a D1 database, in
[`stats-server/`](../stats-server). Setup and deploy steps are in
[`stats-server/README.md`](../stats-server/README.md). Builds point at it through the Gradle
property `statsUrl`; leave it empty to build without stats.

### Tests and screenshots without a phone

`./gradlew testDebugUnitTest` checks the maths behind the numbers (distance, speed, GPS
jumps, off-route, stats, heights) and backup safety, and renders every screen, light and
dark, to `app/build/shots/` with made-up rides. The map is drawn as a sketch there; real
tiles only appear on a device. The screenshots in the README come from those renders and
from an emulator.

## Release builds

Release builds are shrunk with R8 and signed with an upload key kept outside the repo.
Without that key the project still builds; the release APK is just left unsigned.

One-time setup (the key and its password never go into Git):

1. Create the key, outside the repo:

   ```sh
   mkdir -p ~/keystores && chmod 700 ~/keystores
   keytool -genkeypair -v -keystore ~/keystores/cycler-upload.jks -storetype PKCS12 \
     -alias cycler -keyalg RSA -keysize 2048 -validity 10000
   ```

2. Copy `keystore.properties.example` to `keystore.properties` (git-ignored), fill in the
   path and password, then `chmod 600 keystore.properties`.
3. Back up `cycler-upload.jks` and its password somewhere safe, away from this computer.
   Losing either means no more updates under this signature: phones with Cycler
   installed would have to uninstall it, and lose their data, to take a new build.

Build and check:

```sh
./gradlew assembleRelease bundleRelease
$ANDROID_HOME/build-tools/36.0.0/apksigner verify --print-certs \
  app/build/outputs/apk/release/app-release.apk
```

- APK: `app/build/outputs/apk/release/app-release.apk` (for GitHub releases)
- Bundle: `app/build/outputs/bundle/release/app-release.aab` (for Google Play)
- Keep `app/build/outputs/mapping/release/mapping.txt` from each release, to decode
  crash stack traces from that version.

Updates install over the previous version, keeping its data, only when they are signed
with the same key and have a higher `versionCode`. A debug build cannot be installed over
a release build or the other way round. To move a phone from one to the other, back up in
the app, uninstall, install, and restore.

If Cycler goes on Google Play, enrol in Play App Signing and register this key as the
upload key.

## Project layout

| Path | What's there |
|---|---|
| `data/` | Models, geometry, JSON file storage, GPX, heights above sea level |
| `data/Export.kt` | FIT and TCX writers |
| `health/Health.kt` | Health Connect reads |
| `net/` | BRouter, Photon, weather and traffic signals |
| `share/` | Share cards, the flyover renderer and the MP4 encoder |
| `track/TrackingService.kt` | Foreground GPS recording, auto-pause, off-route alerts |
| `ui/` | Theme, components, screens and the map wrapper |
| `widget/` | The four home-screen widgets |
| `MainActivity.kt` | App shell and planning logic |

**Design:** neutral surfaces, hairline borders, ink-coloured buttons, one blue accent and
Inter type. Tokens live in `ui/Theme.kt`; shared pieces (buttons, segmented control, sheet,
metrics, charts) in `ui/Common.kt`.

**Versions:** numbered 0.1.N and tagged `v0.1.N`. Commits follow Conventional Commits, one
topic per commit. [CHANGELOG.md](../CHANGELOG.md) lists what each version added.
