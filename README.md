# Team Tupina Mobile App

Flutter app for the Team Tupina training ecosystem, based on the official wger mobile app.

This app connects to the customized Team Tupina wger backend and provides workout, nutrition, body weight, gallery and progress tracking features.

## Local Development

From the project root:

```powershell
.\scripts\mobile\check-mobile-env.ps1
.\scripts\mobile\run-android-local.ps1
```

For Android Emulator, the default backend URL is:

```text
http://10.0.2.2:8002
```

For a physical Android device on the same Wi-Fi, set:

```powershell
$env:TEAM_TUPINA_SERVER_URL = 'http://YOUR_LOCAL_IP:8002'
.\scripts\mobile\run-android-local.ps1
```

## Production Build

Android:

```powershell
.\scripts\mobile\build-android-release.ps1 -ServerUrl https://app.teamtupina.com.br
```

iOS must be built on macOS:

```bash
flutter build ipa --release \
  --dart-define=TEAM_TUPINA_SERVER_URL=https://app.teamtupina.com.br \
  --dart-define=TEAM_TUPINA_REQUIRE_POWERSYNC=true
```

## PowerSync

Production builds should use:

```text
TEAM_TUPINA_REQUIRE_POWERSYNC=true
```

Local API-only testing can use:

```text
TEAM_TUPINA_REQUIRE_POWERSYNC=false
```

## Upstream Credit

This app is based on the wger Flutter app and keeps the upstream AGPL 3+ license and app store exception. Internal Dart package imports remain `package:wger/...` to avoid a broad package rename.
