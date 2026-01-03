# React Native CLI Commands (Latest)

> Quick reference for creating, running, building, and maintaining React Native apps using **React Native Community CLI** and native tooling.

---

## 1) Requirements & Environment

### Check Node / npm
```bash
node -v
npm -v
```

### Install / update React Native Community CLI (recommended via npx)
```bash
npx @react-native-community/cli --version
```

### Install Android Studio / SDK (Android)
- Android Studio + SDK Platforms + Build Tools
- Set `ANDROID_HOME` and add `platform-tools` to PATH

### Install Xcode (iOS, macOS only)
- Xcode + Command Line Tools
```bash
xcode-select --install
```

---

## 2) Create a New Project (Empty / Clean)

### Create a new app (latest template)
```bash
npx @react-native-community/cli@latest init MyApp
```

### Create with a specific React Native version
```bash
npx @react-native-community/cli@latest init MyApp --version 0.83.0
```

### Common init options
```bash
npx @react-native-community/cli@latest init MyApp --help
```

Typical options you may use:
- `--version <x.y.z>`: choose RN version
- `--template <name>`: use a template
- `--npm`: force npm
- `--yarn`: force yarn
- `--install-pods`: run CocoaPods install (iOS)
- `--skip-install`: create project without installing packages

---

## 3) Start Metro (Bundler)

### Start Metro
```bash
npx react-native start
```

### Start Metro on a custom port
```bash
npx react-native start --port 8088
```

### Reset Metro cache
```bash
npx react-native start --reset-cache
```

### Show all options
```bash
npx react-native start --help
```

---

## 4) Run on Devices / Emulators

### Android (debug)
```bash
npx react-native run-android
```

Common options:
- `--deviceId <id>`: target a specific device
- `--variant <variant>`: choose Gradle variant (e.g. `debug`)
- `--appId <applicationId>`: override app id
- `--port <port>`: Metro port

```bash
npx react-native run-android --help
```

### iOS (debug, macOS only)
```bash
npx react-native run-ios
```

Common options:
- `--simulator "<name>"`: choose simulator
- `--device "<name>"`: run on a physical device
- `--scheme <scheme>`: choose scheme
- `--configuration Debug|Release`

```bash
npx react-native run-ios --help
```

---

## 5) Build Release (Android)

### Build APK (Release)
```bash
cd android
./gradlew assembleRelease
```

APK output:
```text
android/app/build/outputs/apk/release/app-release.apk
```

### Build AAB (Release)
```bash
cd android
./gradlew bundleRelease
```

AAB output:
```text
android/app/build/outputs/bundle/release/app-release.aab
```

### Clean build artifacts
```bash
cd android
./gradlew clean
cd ..
```

### List available Gradle tasks
```bash
cd android
./gradlew tasks
```

---

## 6) Build Release (iOS)

> Release builds for iOS are typically produced via Xcode or `xcodebuild`.

### Install CocoaPods
```bash
cd ios
pod install
cd ..
```

### Build using Xcode (recommended)
- Open `ios/MyApp.xcworkspace` in Xcode
- Select device / generic device
- Product → Build / Archive

### Build using xcodebuild (example)
```bash
xcodebuild -workspace ios/MyApp.xcworkspace -scheme MyApp -configuration Release
```

---

## 7) Android Devices & Debugging Tools

### List connected Android devices
```bash
adb devices
```

### Reverse Metro port (useful for physical devices)
```bash
adb reverse tcp:8081 tcp:8081
```

### Open Android logcat
```bash
adb logcat
```

---

## 8) Common Project Maintenance

### Install dependencies
```bash
npm install
```

### Reinstall clean (common troubleshooting)
```bash
rm -rf node_modules
npm install
```

### Watchman reset (macOS)
```bash
watchman watch-del-all
```

### Clear Metro / build caches (common approach)
```bash
npx react-native start --reset-cache
cd android && ./gradlew clean && cd ..
```

---

## 9) TypeScript → JavaScript Cleanup (Project-Level)

### Remove TypeScript deps from package.json (example)
Remove entries like:
- `typescript`
- `@types/*`

### Remove TypeScript config and TS entry file
```bash
rm tsconfig.json
rm App.tsx
```

Ensure you have:
```text
App.js
```

### Reinstall dependencies
```bash
npm install
```

---

## 10) Help / Version

### CLI help
```bash
npx react-native --help
```

### Command help
```bash
npx react-native run-android --help
npx react-native run-ios --help
npx react-native start --help
```

### Versions
```bash
npx react-native --version
node -v
npm -v
```