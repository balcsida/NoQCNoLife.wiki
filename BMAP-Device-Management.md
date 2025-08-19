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

### Get List of Paired Devices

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
04 04 60 [length] [device_count] [6_byte_mac_addr_1] [6_byte_mac_addr_2] ...
```

**Important**: LIST_DEVICES returns all **paired** devices, not just connected ones. The response contains:
- Byte 0-3: Standard BMAP header
- Byte 4: Number of paired devices
- Bytes 5+: 6-byte MAC addresses of each paired device

To determine which devices are actually **connected**, you must call INFO (Function 5) for each MAC address returned by LIST_DEVICES.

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

### Get Device Information (Including Connection Status)

**Request:**
```hex
04 05 10 06 [mac_addr_6_bytes]
```
- Function Block: `04` (Device Management)
- Function: `05` (Info)
- Operator: `1` (GET)
- Data Length: `06`
- Payload: 6-byte MAC address

**Response Structure:**
```hex
04 05 60 [length] [mac_addr_6_bytes] [flags] [optional_product_info] [device_name...]
```

**Flags byte (byte 10) bit breakdown:**
- Bit 0: `1` if device is **connected**, `0` if paired but not connected
- Bit 1: `1` if this is the local device (the Bose headset itself)
- Bit 2: `1` if this is a Bose product (enables product info)
- Bit 7: Product type (for Bose products only)

**Connection Status Detection:**
To check if a device is connected: `(flags_byte & 0x01) == 1`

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

## Getting Connected vs Paired Devices

### Complete Workflow to Get Connected Devices

The BMAP protocol distinguishes between **paired** and **connected** devices:

1. **LIST_DEVICES** (Function 4) returns all **paired** devices (MAC addresses only)
2. **INFO** (Function 5) for each MAC provides connection status and details

**Step-by-Step Process:**
```
1. Send: 04 04 10 00                    (LIST_DEVICES)
2. Receive: 04 04 60 0D 02 [mac1] [mac2] (2 paired devices)
3. Send: 04 05 10 06 [mac1]              (INFO for device 1)
4. Receive: 04 05 60 [len] [mac1] [flags1] [name1...]
5. Send: 04 05 10 06 [mac2]              (INFO for device 2) 
6. Receive: 04 05 60 [len] [mac2] [flags2] [name2...]
7. Check flags1 & 0x01 and flags2 & 0x01 for connection status
```

### Example: Finding Connected Devices
```python
def get_connected_devices():
    # Step 1: Get all paired devices
    paired_devices = send_list_devices()
    connected_devices = []
    
    # Step 2: Check each device's connection status
    for mac_address in paired_devices:
        device_info = send_device_info(mac_address)
        if device_info.flags & 0x01:  # Bit 0 = connected
            connected_devices.append({
                'mac': mac_address,
                'name': device_info.name,
                'connected': True,
                'is_bose_product': bool(device_info.flags & 0x04)
            })
    
    return connected_devices
```

## Important Notes

1. **MAC Address Format**: Always 6 bytes in network byte order
2. **Device Types**: Connect function supports different device types via flags
3. **Error Handling**: Check for operator `4` (ERROR) in responses
4. **Notifications**: Subscribe to device management notifications to receive connection events
5. **Paired vs Connected**: LIST_DEVICES shows paired devices; use INFO to check actual connection status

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