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
04 04 60 [length] [reserved_byte] [6_byte_mac_addr_1] [6_byte_mac_addr_2] ...
```

**Important**: LIST_DEVICES returns all **paired** devices, not just connected ones. The response contains:
- Byte 0-3: Standard BMAP header
- Byte 4: Reserved/padding byte (discarded by parser - NOT a device count)
- Bytes 5+: 6-byte MAC addresses of each paired device

**Actual Device Count**: The number of devices is calculated from the payload length:
```
device_count = (payload_length - 1) / 6
```

**Note**: The Bose Connect app parser discards the first payload byte and determines device count by dividing the remaining bytes by 6 (MAC address length)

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

### Enter/Exit Pairing Mode

**Enable Pairing Mode Request:**
```hex
04 08 05 01 01
```
- Function Block: `04` (Device Management)
- Function: `08` (Pairing Mode)
- Byte 2: `05` (Device ID=0, Port=0, Operator=START[5])
- Data Length: `01`
- Payload: `01` (enable pairing)

**Disable Pairing Mode Request:**
```hex
04 08 05 01 00
```
- Function Block: `04` (Device Management)
- Function: `08` (Pairing Mode)
- Byte 2: `05` (Device ID=0, Port=0, Operator=START[5])
- Data Length: `01`
- Payload: `00` (disable pairing)

**Get Pairing Mode Status:**
```hex
04 08 01 00
```
- Function Block: `04` (Device Management)
- Function: `08` (Pairing Mode)
- Byte 2: `01` (Device ID=0, Port=0, Operator=GET[1])
- Data Length: `00`

**Response Structure:**
```hex
04 08 06 01 [status]
```
- Function Block: `04` (Device Management)
- Function: `08` (Pairing Mode)
- Byte 2: `06` (Operator=RESULT[6])
- Data Length: `01`
- Status: `01` (pairing enabled) or `00` (pairing disabled)

**Note:** The byte 2 encoding is: `(DeviceID << 6) | (Port << 4) | Operator`
- For START operator (value 5): Use `0x05` for Device ID=0, Port=0
- Previous documentation incorrectly showed `0x50` which would be SET operator

## Getting Connected vs Paired Devices

### Complete Workflow to Get Connected Devices

The BMAP protocol distinguishes between **paired** and **connected** devices:

1. **LIST_DEVICES** (Function 4) returns all **paired** devices (MAC addresses only)
2. **INFO** (Function 5) for each MAC provides connection status and details

**Step-by-Step Process:**
```
1. Send: 04 04 10 00                       (LIST_DEVICES)
2. Receive: 04 04 60 0D 01 [mac1] [mac2]   (0x01 is reserved, 2 MACs follow)
3. Calculate: (13 - 1) / 6 = 2 devices     (from payload length)
4. Send: 04 05 10 06 [mac1]                (INFO for device 1)
5. Receive: 04 05 60 [len] [mac1] [flags1] [name1...]
6. Send: 04 05 10 06 [mac2]                (INFO for device 2) 
7. Receive: 04 05 60 [len] [mac2] [flags2] [name2...]
8. Check flags1 & 0x01 and flags2 & 0x01 for connection status
```

### Example: Finding Connected Devices
```python
def parse_list_devices_response(payload):
    """Parse LIST_DEVICES response payload"""
    # First byte is reserved/padding - discard it
    reserved_byte = payload[0]  # This byte is ignored
    
    # Calculate actual device count from payload length
    device_count = (len(payload) - 1) // 6
    
    # Extract MAC addresses starting from byte 1
    paired_devices = []
    for i in range(device_count):
        start = 1 + (i * 6)
        end = start + 6
        mac_address = payload[start:end]
        paired_devices.append(mac_address)
    
    return paired_devices

def get_connected_devices():
    # Step 1: Get all paired devices
    response = send_list_devices()
    paired_devices = parse_list_devices_response(response.payload)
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