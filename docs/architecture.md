# Architecture

## Overview

The app is a SwiftUI client that performs BLE firmware updates for ESP32 devices using Nordic Legacy DFU characteristics.

Main flow:

1. Scan and select target device.
2. Select firmware binary file.
3. Execute staged DFU transfer.
4. Validate and activate firmware on target.

## Main Modules

### App Layer

- ESP32_DFUApp.swift initializes the app and injects DFUSessionManager as a shared environment object.
- Localization.swift provides in-app localization table and string resolver.

### Models

- BLEDevice: value type used by scanner and UI.
- DFUStage: state enum powering stage timeline and status text.

### Services

- BLEScanner: dedicated scan service with timeout and countdown.
- DFUSessionManager: central DFU orchestration, BLE connection, characteristic discovery, command/response handling, and transfer logic.

### Views

- ContentView: primary screen and top-level user actions.
- DevicePickerView: scanned device list and selection UI.
- SettingsView: runtime DFU and behavior settings.
- StageTimelineView: visualized DFU stage progress.

## Runtime State

Key runtime state is held in DFUSessionManager:

- selected device and firmware file
- current stage and progress
- scanner and bluetooth availability
- configurable settings (PRN, MTU, scan duration, reconnect, keep awake)

## BLE and DFU Design Notes

- DFU commands are written to Control Point with response.
- Firmware payload is sent via Packet characteristic.
- Control notifications are used for DFU responses.
- Packet receipt notifications are ignored in current logic for progress source, because progress is computed from sent bytes.

## Reliability Strategies

- Timeout wrapper around awaited responses.
- Auto reconnect retry loop with max attempt guard.
- Explicit continuation cleanup on cancellation/disconnect.
- CoreBluetooth restoration identifier configured.

## Limitations

- No cryptographic firmware signing verification in app layer.
- No automated test suite yet for DFU service behavior.
- Real BLE validation still requires physical hardware.
