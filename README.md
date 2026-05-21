# expo-lockdownd-repro

Minimal reproduction for an Expo CLI physical iOS device install crash.

This project was generated from a blank Expo template:

```sh
npx create-expo-app@latest expo-lockdownd-repro --template blank
```

No app-specific code was added.

## Reproduction

Connect a physical iOS device over USB, then run:

```sh
npx expo run:ios --device <UDID> --no-bundler
```

The native iOS build succeeds, then installation to the physical device fails:

```text
TypeError: Cannot convert object to primitive value
    at LockdowndClient.startSession (.../node_modules/@expo/cli/build/src/run/ios/appleDevice/client/LockdowndClient.js:115:32)
    at LockdowndClient.doHandshake (.../node_modules/@expo/cli/build/src/run/ios/appleDevice/client/LockdowndClient.js:182:20)
    at ClientManager.create (.../node_modules/@expo/cli/build/src/run/ios/appleDevice/ClientManager.js:94:30)
```

## Tested Environment

```text
macOS: 26.4.1 (25E253)
Xcode: 26.5 (17F42)
Node: 24.13.0
npm: 11.6.2
expo: 56.0.3
@expo/cli: 56.1.10
react-native: 0.85.3
Device: physical iPhone, iOS 26.5
```
