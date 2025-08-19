# Bose BMAP Protocol

The Bose Media Access Protocol (BMAP) is the proprietary communication protocol used by Bose devices for advanced control and configuration over Bluetooth RFCOMM.

## Quick Start

- **Transport**: RFCOMM over Bluetooth
- **UUID**: `00001101-0000-1000-8000-00805F9B34FB` (Serial Port Profile)
- **Supported Devices**: QuietComfort 35/35 II, SoundSport, Revolve, and many more
- **Packet Format**: 4-byte header + variable payload

## Protocol Overview

BMAP uses a structured packet format with function blocks for different device capabilities:

```
[Function Block][Function][DeviceId|Port|Operator][Data Length][Payload...]
```

## Core Function Blocks

| ID | Name | Description |
|----|------|-------------|
| 0 | [Product Info](BMAP-Product-Info) | Device identification and versions |
| 1 | [Settings](BMAP-Settings) | Device configuration and preferences |
| 2 | [Status](BMAP-Status) | Battery, charging, connection status |
| 3 | [Firmware Update](BMAP-Firmware-Update) | Over-the-air updates |
| 4 | [Device Management](BMAP-Device-Management) | Pairing and connection control |
| 5 | [Audio Management](BMAP-Audio-Management) | Playback control and audio info |
| 7 | [Control](BMAP-Control) | Device location and chirp |
| 9 | [Notification](BMAP-Notification) | Event subscriptions |
| 12 | [Hearing Assistance](BMAP-Hearing-Assistance) | Hearing aid functionality |
| 13 | [Data Collection](BMAP-Data-Collection) | Analytics and usage data |
| 14 | [Heart Rate](BMAP-Heart-Rate) | Fitness monitoring |
| 16 | [Voice Assistant](BMAP-Voice-Assistant) | VPA integration |
| 21 | [Augmented Reality](BMAP-Augmented-Reality) | AR features |

## QuietComfort 35 II Specifics

- **Product Code**: `BAYWOLF`
- **Product ID**: `16416`
- **BLE Value**: `9`
- **Supported Features**: All core function blocks (0-5, 7, 9)

## Example Messages

### Get Paired Device List
```hex
04 04 10 00
```
- Function Block 4 (Device Management)
- Function 4 (List Devices)
- Operator 1 (GET)
- No payload
- **Returns**: MAC addresses of all **paired** devices (not just connected ones)

### Check Device Connection Status  
```hex
04 05 10 06 [mac_address_6_bytes]
```
- Function Block 4 (Device Management)
- Function 5 (Info)
- Operator 1 (GET)
- Payload: 6-byte MAC address
- **Returns**: Device info with connection status in flags byte (bit 0 = connected)

### Get Battery Level
```hex
02 02 10 00
```
- Function Block 2 (Status)
- Function 2 (Battery Level)
- Operator 1 (GET)
- No payload

## Implementation Resources

- [Complete Protocol Reference](BMAP-Complete-Reference)
- [Error Codes](BMAP-Error-Codes)
- [Supported Devices](BMAP-Supported-Devices)
- [Code Examples](BMAP-Code-Examples)

## Reverse Engineering Source

This protocol documentation was reverse engineered from:
- **Bose Connect App**: v25.2-215 (APK)
- **Analysis Tools**: jadx, apktool
- **Analysis Date**: August 2024

## Related Pages

- [Device Management Functions](BMAP-Device-Management)
- [Audio Control Functions](BMAP-Audio-Management)
- [Settings Configuration](BMAP-Settings)