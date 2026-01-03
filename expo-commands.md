# Expo CLI & EAS Commands (Latest)

> Quick reference for creating Expo apps, running locally, building with EAS, submitting to stores, and managing credentials.

---

## 1) Install & Verify

### Install Expo CLI (recommended via npx)
```bash
npx expo --version
```

### Install EAS CLI (global)
```bash
npm install -g eas-cli
```

### Verify EAS CLI
```bash
eas --version
```

---

## 2) Create a New Expo Project

### Create a new Expo app (interactive)
```bash
npx create-expo-app@latest MyApp
```

### Create from a specific template (examples)
```bash
npx create-expo-app@latest MyApp --template blank
npx create-expo-app@latest MyApp --template tabs
```

### Show all options
```bash
npx create-expo-app@latest --help
```

---

## 3) Start Development Server

### Start (interactive, choose platform)
```bash
npx expo start
```

### Start with cache cleared
```bash
npx expo start --clear
```

### Start for a specific platform
```bash
npx expo start --android
npx expo start --ios
npx expo start --web
```

### Use tunnel / LAN / local
```bash
npx expo start --tunnel
npx expo start --lan
npx expo start --localhost
```

### Change port
```bash
npx expo start --port 8082
```

### Show help
```bash
npx expo start --help
```

---

## 4) Run on Device/Emulator (Local Builds)

### Run Android (local)
```bash
npx expo run:android
```

### Run iOS (macOS only, local)
```bash
npx expo run:ios
```

### Show help
```bash
npx expo run:android --help
npx expo run:ios --help
```

---

## 5) Prebuild (Generate Native Projects)

### Generate / update android & ios folders
```bash
npx expo prebuild
```

### Clean prebuild (regenerate from scratch)
```bash
npx expo prebuild --clean
```

### Platform-specific prebuild
```bash
npx expo prebuild --platform android
npx expo prebuild --platform ios
```

### Help
```bash
npx expo prebuild --help
```

---

## 6) Install Packages (Expo-aware)

### Install a package with Expo compatibility checks
```bash
npx expo install <package>
```

Examples:
```bash
npx expo install expo-camera
npx expo install expo-location
```

### Install React Native packages with versions aligned
```bash
npx expo install react-native-gesture-handler react-native-reanimated
```

### Help
```bash
npx expo install --help
```

---

## 7) Doctor / Diagnostics

### Validate project setup
```bash
npx expo-doctor
```
Alias (same command):
```bash
npx expo doctor
```

### Show environment info
```bash
npx expo --help
```

---

## 8) Update Dependencies (npm-check-updates)

### Install npm-check-updates
```bash
npm install -g npm-check-updates
```

### Update package.json to latest versions
```bash
ncu -u
```

### Install updated dependencies
```bash
npm install
```

---

## 9) EAS Setup

### Login
```bash
eas login
```

### Logout
```bash
eas logout
```

### Initialize EAS in the project
```bash
eas build:configure
```

### Check who is logged in
```bash
eas whoami
```

---

## 10) EAS Build (Cloud)

### Build Android (default profile)
```bash
eas build -p android
```

### Build iOS (default profile)
```bash
eas build -p ios
```

### Build with a specific profile
```bash
eas build --platform android --profile preview
eas build --platform ios --profile production
```

### Non-interactive build
```bash
eas build -p android --non-interactive
```

### Clear build cache
```bash
eas build -p android --clear-cache
```

### Show help
```bash
eas build --help
```

---

## 11) Example eas.json Profiles

### Android APK preview profile (example)
```json
{
  "cli": { "version": ">= 5.9.2" },
  "build": {
    "preview": {
      "android": { "buildType": "apk" }
    },
    "production": {}
  },
  "submit": { "production": {} }
}
```

### iOS preview/production profiles (example)
```json
{
  "cli": { "version": ">= 5.9.2" },
  "build": {
    "preview": { "ios": {} },
    "production": { "ios": {} }
  },
  "submit": { "production": {} }
}
```

Common build fields you may use in profiles:
- `android.buildType`: `apk` or `app-bundle`
- `android.gradleCommand`: custom gradle command (advanced)
- `developmentClient`: `true` to build a dev client
- `distribution`: `internal` for internal distribution

---

## 12) EAS Submit (Stores)

### Submit latest build (Android)
```bash
eas submit -p android
```

### Submit latest build (iOS)
```bash
eas submit -p ios
eas submit --platform ios
```

### Submit with a specific profile
```bash
eas submit -p android --profile production
eas submit -p ios --profile production
```

### Help
```bash
eas submit --help
```

---

## 13) TestFlight CLI (Apple)

> Apple’s TestFlight CLI now ships via npm. Invoke with npx to avoid global installs.

### Show help / verify install
```bash
npx testflight --help
```

### Upload an iOS build to TestFlight (App Store Connect)
```bash
npx testflight upload --app-id <bundle-id> --file path/to/app.ipa
```

### Invite testers (example)
```bash
npx testflight add-tester --email user@example.com --group "Internal Testers"
```

---

## 14) Credentials (Certificates / Keystores)

### Manage credentials
```bash
eas credentials
```

### Android credentials
```bash
eas credentials -p android
```

### iOS credentials
```bash
eas credentials -p ios
```

### Help
```bash
eas credentials --help
```

---

## 15) Updates (EAS Update)

### Configure updates (if not already)
```bash
eas update:configure
```

### Publish an update
```bash
eas update --branch production --message "Bug fixes"
```

### List branches
```bash
eas branch:list
```

### Help
```bash
eas update --help
eas branch --help
```

---

## 16) PowerShell & Git Safe Directory (Windows)

### Allow scripts in current session (temporary)
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### Restore default policy for current session
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Default
```

### Mark a folder as safe for Git (example)
```bash
git config --global --add safe.directory "D:/courses"
```