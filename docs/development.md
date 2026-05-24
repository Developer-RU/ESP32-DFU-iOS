# Development Guide

## Prerequisites

- Xcode 15+
- iOS 16 SDK
- XcodeGen
- Optional: physical iPhone for BLE testing

## Generate Project

```bash
xcodegen generate
```

## Build from CLI

```bash
xcodebuild \
  -project ESP32-DFU.xcodeproj \
  -scheme ESP32-DFU \
  -sdk iphonesimulator \
  -destination 'platform=iOS Simulator,name=iPhone 15' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

## Run from Xcode

1. Open ESP32-DFU.xcodeproj.
2. Choose a target device.
3. Configure signing if needed.
4. Build and run.

## Localization

Localization strings are maintained in Localization.swift.

When adding a new UI string:

1. Add key in the English map.
2. Add translated values for supported locales.
3. Use L("key") or L("key", args...) in UI and services.

## BLE Development Notes

- BLE is not available in iOS Simulator.
- Validate DFU behavior on real hardware.
- Keep logs timestamped when debugging reconnect and timeout behavior.

## Recommended Pre-PR Checks

- Regenerate project with xcodegen generate if project.yml changed.
- Build simulator target with xcodebuild.
- Perform at least one real-device happy-path DFU run when DFU logic changed.
- Update docs and changelog when behavior changed.
