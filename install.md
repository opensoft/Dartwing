# Dartwing Installation & Build Guide

## Prerequisites

- **Git and Bash** for cloning and running the setup script
- **Flutter SDK** 3.35.7 (Dart 3.9.2)
- **Docker** (for devcontainer workflow)
- **JDK 17 or 21** and **Android SDK Platform 36** for Android builds
- **Xcode** for iOS builds
- **VS Code** with Dart and Flutter extensions (recommended)

## Repository Structure

Dartwing is a multi-repo project managed by an orchestrator:

```
Dartwing/                          # Orchestrator (this repo)
├── app/                           # Flutter mobile app   (dartwing-app)
├── flutter/                       # Shared Flutter lib   (dartwing-flutter)
├── gateway/                       # .NET backend         (dartwing-gateway)
├── frappe/                        # Frappe integration    (dartwing-frappe)
└── scripts/
```

The app expects a pinned Flutter library submodule at `app/lib/dart_wing/`.

---

## Quick Start

### 1. Clone the orchestrator

```bash
git clone https://github.com/opensoft/Dartwing.git Dartwing
cd Dartwing
```

### 2. Run the setup script

This clones all four public component repos:

```bash
bash scripts/setup-dartwing-project.sh --skip-update-project
```

Options:
```bash
# Use a specific branch across all repos
bash scripts/setup-dartwing-project.sh --branch di-based-framework

# Show all options
bash scripts/setup-dartwing-project.sh --help
```

### 3. Initialize the Flutter library for app builds

The app pins the public [dartwing-flutter repository](https://github.com/opensoft/dartwing-flutter)
at `app/lib/dart_wing/`. Initialize it from the Dartwing root. The sync also
updates the URL in older checkouts.

```bash
git -C app submodule sync -- lib/dart_wing
git -C app submodule update --init -- lib/dart_wing
```

---

## Building the App

### Build a debug APK (Android)

```bash
cd app
flutter pub get --enforce-lockfile
flutter build apk --debug --no-pub
```

### Analyze for errors

```bash
flutter analyze
```

### Run on a connected device or emulator

```bash
flutter run
```

### Build release APK (Android)

Set up the Android release keystore before running this command.

```bash
flutter build apk --release
```

### Build release IPA (iOS)

```bash
flutter build ios
```

### Generate JSON serialization code

After modifying any model with `@JsonSerializable`:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

---

## Working with the Flutter Library

The library checked out under `app/lib/dart_wing/` is compiled as part of the
app. Dependencies are declared in `app/pubspec.yaml`.

You only ever run `flutter pub get`, `flutter analyze`, `flutter run`, and `flutter build` from the `app/` directory.

### Key directories

| Directory | Purpose |
|-----------|---------|
| `app/lib/dart_wing/core/` | App state, auth, DI, logging, data models |
| `app/lib/dart_wing/network/` | REST client, API implementations, PaperTrail |
| `app/lib/dart_wing/gui/` | Shared widgets, pages, theming, routing |
| `app/lib/dart_wing/localization/` | i18n (en.json, de.json) |

### Making library changes

1. Make library changes in its own repository checkout.
2. Update the app's submodule pin to the intended library commit.
3. Run `flutter analyze` and `flutter run` from `app/` to verify.

### DI Architecture

The library uses **GetIt** for dependency injection. Key registration happens in:

- `flutter/core/di/service_locator.dart` — `DartwingServiceLocator.init()` registers defaults
- `app/lib/main.dart` — App registers `IAuthService` before calling `DartwingServiceLocator.init()`

Registered services:

| Interface | Default Implementation |
|-----------|----------------------|
| `IAuthService` | `KeycloakAuthService` (registered by app) |
| `ILogger` | `PaperTrailLogger` |
| `IDartWingApi` | `DartWingApi` |
| `IHealthcareApi` | `HealthcareApi` |
| `IUsersApi` | `UsersApi` |
| `IScreenRegistry` | `DefaultScreenRegistry` |
| `AppState` | `AppState` |
| `NetworkService` | `NetworkService` |

---

## Devcontainer Workflow

The app checkout and the Flutter library's `develop` branch have
`.devcontainer/` configurations for containerized development.

### App devcontainer

```bash
cd app
# Open in VS Code — it will prompt to reopen in container
code .
```

- **Base image:** Ubuntu 24.04 with Flutter 3.24.0 and OpenJDK 17
- **Ports:** 8080 (hot reload), 9100 (DevTools)
- **Resources:** 4GB RAM, 2 CPUs (configurable in `.devcontainer/.env`)

### Flutter lib devcontainer

```bash
cd flutter
git switch develop
code .
```

- **Base image:** `flutter-bench` (pre-built Opensoft image)
- **Ports:** 3000 (web dev server), 8080, 5037 (ADB)

### Configuration

Copy and customize `.env` in each `.devcontainer/` directory:

```bash
cp app/.devcontainer/.env.example app/.devcontainer/.env
```

Key settings:

| Variable | Default | Purpose |
|----------|---------|---------|
| `USER_NAME` | brett | Container username (match host) |
| `USER_UID` / `USER_GID` | 1000 | File permission alignment |
| `FLUTTER_VERSION` | 3.24.0 | Flutter SDK version |
| `CONTAINER_MEMORY` | 4g | RAM limit |
| `CONTAINER_CPUS` | 2 | CPU cores |
| `NETWORK_NAME` | dartnet | Shared Docker network |

### Shared Docker network

All Dartwing containers communicate over the `dartnet` network. Create it if it doesn't exist:

```bash
docker network create dartnet
```

---

## Testing

### Unit tests

```bash
cd app
flutter test
```

### Integration tests

```bash
cd app
flutter test integration_test/
```

### Devcontainer validation

```bash
bash scripts/test-devcontainers.sh
```

---

## Environment Configuration

The app loads environment variables from `app/.env`. The Keycloak auth config is defined in `app/lib/main.dart`:

```dart
const keycloakAuthConfig = AuthConfig(
  issuer: 'https://qa.keycloak.tech-corps.com/realms/DartWing',
  clientId: 'dartwingmobile',
  redirectUri: 'com.opensoft.dartwing://login-callback',
  postLogoutRedirectUri: 'com.opensoft.dartwing://login-callback',
  scopes: ['openid', 'profile', 'email', 'offline_access'],
);
```

QA mode is enabled automatically in debug builds:

```dart
GetIt.I<NetworkService>().qaModeEnabled = !bool.fromEnvironment('dart.vm.product');
```

| Mode | DartWing Gateway | Frappe |
|------|-----------------|--------|
| QA | `qa.gateway.dartwing.opensoft.one` | `qa.frappe.dartwing.opensoft.one` |
| Production | `gateway.dartwing.opensoft.one` | `frappe.dartwing.opensoft.one` |

---

## Troubleshooting

**`app/lib/dart_wing/` is empty**
Run the submodule sync and update commands in the quickstart above.

**`flutter analyze` shows import errors for `dart_wing/...`**
Check that the pinned library is present in `app/lib/dart_wing/`.

**Keycloak login fails**
Verify the redirect URI scheme `com.opensoft.dartwing` is registered in your Android/iOS configuration and matches the Keycloak client settings.

**Docker network errors**
Run `docker network create dartnet` to create the shared network before starting containers.
