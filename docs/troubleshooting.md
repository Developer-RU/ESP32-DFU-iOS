# Troubleshooting

## Device Not Found

Symptoms:

- No ESP32 entries in device picker.

Checks:

- Bluetooth is enabled on iPhone.
- ESP32 advertises the DFU service UUID.
- Scan duration is sufficient in settings.
- Device is within BLE range.

## Connection Fails

Symptoms:

- DFU stops at connecting stage.

Checks:

- Device is not connected to another BLE central.
- ESP32 is in DFU-ready mode.
- Try power cycle on ESP32.

## Firmware File Cannot Be Opened

Symptoms:

- App reports unable to open firmware file.

Checks:

- File still exists at selected location.
- iCloud file has completed download.
- File is not zero bytes or corrupted.

## DFU Fails During Upload

Symptoms:

- Progress starts then fails.

Checks:

- Reduce MTU preference.
- Set PRN to a conservative value.
- Keep phone close to target.
- Confirm firmware image matches expected target board.

## Validation Fails

Symptoms:

- Validate stage fails after upload.

Checks:

- Rebuild firmware binary from clean state.
- Verify file transfer integrity and final size.
- Confirm target firmware validation logic matches app metadata format.

## Reconnect Loop Ends in Failure

Symptoms:

- Retry message appears, then final failure.

Checks:

- Target remains powered and advertising.
- BLE link quality is stable.
- Disable and re-enable auto reconnect for testing baseline behavior.

## App Appears Frozen

Checks:

- Confirm operation is not waiting for BLE timeout.
- Cancel DFU and restart flow.
- Review logs to identify last completed stage.
