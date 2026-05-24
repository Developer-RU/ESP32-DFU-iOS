# DFU Protocol Notes

## Transport

- BLE GATT
- Profile style: Nordic Legacy DFU-compatible

## UUIDs

- DFU Service: 00001530-1212-EFDE-1523-785FEABCD123
- Control Point: 00001531-1212-EFDE-1523-785FEABCD123
- Packet: 00001532-1212-EFDE-1523-785FEABCD123

## Key Opcodes

- 0x01 Start DFU
- 0x02 Init Packet
- 0x03 Receive Firmware
- 0x04 Validate
- 0x05 Activate and Reset
- 0x08 Packet Receipt Notification Request
- 0x10 Response Code
- 0x11 Packet Receipt Notification

## App Sequence

1. Discover service and characteristics.
2. Enable notifications for Control Point.
3. Send PRN configuration.
4. Send Start DFU command with image type and sizes.
5. Send init packet start (0x02, 0x00).
6. Send init payload with metadata.
7. Send init packet complete (0x02, 0x01).
8. Send Receive Firmware command.
9. Stream firmware data in chunks.
10. Send Validate command.
11. Send Activate and Reset command.

## Init Packet Payload

Current implementation includes:

- device type
- device revision
- application version
- softdevice requirement list
- firmware size
- CRC32

## Chunking Behavior

Chunk size is derived from preferred MTU setting:

- chunkSize = clamp(preferredMTU - 3, 20, 180)

This ensures practical payload boundaries even if negotiated MTU differs.

## Error Handling

- Response timeout is enforced for command round-trips.
- Non-success DFU responses are treated as bad response failures.
- Disconnect while running can trigger auto reconnect retries.
