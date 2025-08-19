# BMAP Device Management (Function Block 4)

Device Management handles Bluetooth pairing, connection control, and device list management for Bose products.

## Functions

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | `FUNCTION_BLOCK_INFO` | Get function block information |
| 1 | `CONNECT` | Connect to a device |
| 2 | `DISCONNECT` | Disconnect from a device |
| 3 | `REMOVE_DEVICE` | Remove device from pairing list |
| 4 | `LIST_DEVICES` | Get list of paired devices |
| 5 | `INFO` | Get device information |
| 6 | `EXTENDED_INFO` | Get extended device information |
| 7 | `CLEAR_DEVICE_LIST` | Clear all paired devices |
| 8 | `PAIRING_MODE` | Enter/exit pairing mode |
| 9 | `LOCAL_MAC_ADDRESS` | Get local device MAC address |
| 10 | `PREPARE_P2P` | Prepare peer-to-peer connection |
| 11 | `P2P_MODE` | Peer-to-peer mode control |
| 12 | `ROUTING` | Device routing control |

## Message Examples

### Get List of Connected Devices

**Request:**
```hex
04 04 10 00
```
- Function Block: `04` (Device Management)
- Function: `04` (List Devices)
- Operator: `1` (GET) in bits 0-3 of byte 2
- Data Length: `00`

**Response Structure:**
```
04 04 30 [length] [device_count] [device_data...]
```

### Connect to Device

**Request:**
```hex
04 01 50 07 00 [mac_addr_6_bytes]
```
- Function Block: `04` (Device Management)
- Function: `01` (Connect)
- Operator: `5` (START) in bits 0-3 of byte 2
- Data Length: `07`
- Payload: `00` (flags) + 6-byte MAC address

### Disconnect Device

**Request:**
```hex
04 02 50 06 [mac_addr_6_bytes]
```
- Function Block: `04` (Device Management)
- Function: `02` (Disconnect)
- Operator: `5` (START)
- Data Length: `06`
- Payload: 6-byte MAC address

### Get Device Information

**Request:**
```hex
04 05 10 06 [mac_addr_6_bytes]
```
- Function Block: `04` (Device Management)
- Function: `05` (Info)
- Operator: `1` (GET)
- Data Length: `06`
- Payload: 6-byte MAC address

### Remove Device from Pairing

**Request:**
```hex
04 03 50 06 [mac_addr_6_bytes]
```
- Function Block: `04` (Device Management)
- Function: `03` (Remove Device)
- Operator: `5` (START)
- Data Length: `06`
- Payload: 6-byte MAC address

### Clear All Paired Devices

**Request:**
```hex
04 07 50 00
```
- Function Block: `04` (Device Management)
- Function: `07` (Clear Device List)
- Operator: `5` (START)
- Data Length: `00`

### Enter Pairing Mode

**Request:**
```hex
04 08 50 01 01
```
- Function Block: `04` (Device Management)
- Function: `08` (Pairing Mode)
- Operator: `5` (START)
- Data Length: `01`
- Payload: `01` (enable) or `00` (disable)

## Important Notes

1. **MAC Address Format**: Always 6 bytes in network byte order
2. **Device Types**: Connect function supports different device types via flags
3. **Error Handling**: Check for operator `4` (ERROR) in responses
4. **Notifications**: Subscribe to device management notifications to receive connection events

## Error Codes

Common errors for Device Management:
- `11` (`DEVICE_NOT_FOUND`) - MAC address not in paired device list
- `12` (`BUSY`) - Device is busy with another operation
- `13` (`NOCONN_TIMEOUT`) - Connection attempt timed out
- `14` (`NOCONN_KEY`) - Pairing information deleted from source device

## Related Functions

- [Product Info](BMAP-Product-Info) - Get device details after connection
- [Status](BMAP-Status) - Monitor connection and battery status
- [Notification](BMAP-Notification) - Subscribe to connection events