# Release Checklist

## Preparation

- Update CHANGELOG.md.
- Verify README and docs reflect current behavior.
- Confirm version values in Info.plist.

## Quality Gates

- Run project generation:

```bash
xcodegen generate
```

- Run simulator build:

```bash
xcodebuild \
  -project ESP32-DFU.xcodeproj \
  -scheme ESP32-DFU \
  -sdk iphonesimulator \
  -destination 'platform=iOS Simulator,name=iPhone 15' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

- Run real-device smoke tests:
  - Happy path DFU
  - Cancel during transfer
  - Disconnect and retry

## Release Steps

1. Merge release PR into main.
2. Tag release with semantic version.
3. Publish GitHub release notes from changelog.
4. Update wiki pages if operational behavior changed.

## Post-Release

- Monitor issues for regressions.
- Triage incoming bug reports.
- Plan patch release if critical issues are found.
