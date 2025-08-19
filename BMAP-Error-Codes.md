# BMAP Error Codes

Complete reference for BMAP protocol error codes and troubleshooting.

## Error Response Format

When an error occurs, the device responds with:
- **Operator**: `4` (ERROR)
- **Payload**: Error code byte(s)

## Standard Error Codes

| Value | Name | Description | Common Causes |
|-------|------|-------------|---------------|
| 0 | `UNKNOWN` | Unknown error | Unexpected internal error |
| 1 | `LENGTH` | Invalid packet length | Packet too short/long, corrupted data |
| 2 | `CHKSUM` | Invalid checksum | Data corruption during transmission |
| 3 | `FBLOCK_NOT_SUPP` | Function block not supported | Device doesn't support requested function block |
| 4 | `FUNC_NOT_SUPP` | Function not supported | Function not available on this device |
| 5 | `OP_NOT_SUPP` | Operator not supported | Invalid operator for this function |
| 6 | `INVALID_DATA` | Invalid data values | Parameter values out of range or malformed |
| 7 | `DATA_UNAVAILABLE` | Requested data not available | Information not ready or not applicable |
| 8 | `RUNTIME` | Runtime failure | Temporary hardware or software issue |
| 9 | `TIMEOUT` | Timeout error | Operation timed out |
| 10 | `INVALID_STATE` | Invalid device state | Operation not allowed in current state |
| 11 | `DEVICE_NOT_FOUND` | Device not found | MAC address not in paired device list |
| 12 | `BUSY` | Device busy | Device busy with another operation |
| 13 | `NOCONN_TIMEOUT` | Connection timeout | Failed to connect within timeout period |
| 14 | `NOCONN_KEY` | Connection key error | Pairing key deleted from source device |
| 15 | `OTA_UPDATE` | OTA update in progress | Firmware update already running |
| 16 | `OTA_LOW_BATT` | OTA low battery | Battery too low for firmware update |
| 17 | `OTA_NO_CHARGER` | OTA no charger | Charger required for firmware update |
| 255 | `FBLOCK_SPECIFIC` | Function block specific | See function block documentation |

## Function Block Specific Errors

### Device Management Errors
- `DEVICE_NOT_FOUND` (11): MAC address not in paired list
- `BUSY` (12): Another pairing/connection operation in progress
- `NOCONN_TIMEOUT` (13): Bluetooth connection failed
- `NOCONN_KEY` (14): Pairing information corrupted or deleted

### Firmware Update Errors
- `OTA_UPDATE` (15): Another update already in progress
- `OTA_LOW_BATT` (16): Battery level below minimum (typically <20%)
- `OTA_NO_CHARGER` (17): Charger connection required for safety

### Settings Errors
- `INVALID_DATA` (6): Setting value out of valid range
- `INVALID_STATE` (10): Setting cannot be changed in current mode

### Audio Management Errors
- `DATA_UNAVAILABLE` (7): No audio source connected
- `INVALID_STATE` (10): Audio control not available in current mode

## Error Handling Best Practices

### 1. Check Error Response
```python
def parse_response(packet):
    if packet[2] & 0x0F == 4:  # ERROR operator
        error_code = packet[4] if len(packet) > 4 else 0
        return handle_error(error_code)
    return parse_success(packet)
```

### 2. Retry Logic
```python
def send_with_retry(packet, max_retries=3):
    for attempt in range(max_retries):
        response = send_packet(packet)
        error_code = get_error_code(response)
        
        if error_code == 0:  # Success
            return response
        elif error_code == 12:  # BUSY
            time.sleep(1)  # Wait and retry
            continue
        elif error_code in [13, 14]:  # Connection errors
            reconnect()
            continue
        else:
            raise BmapError(error_code)
```

### 3. State Management
```python
def check_device_state(function_block, function):
    # Check if device supports the function
    supported = query_supported_functions()
    if (function_block, function) not in supported:
        raise UnsupportedFunction(function_block, function)
    
    # Check device state
    if function_block == 4 and function == 1:  # Connect
        if is_already_connected():
            raise InvalidState("Already connected")
```

## Common Error Scenarios

### Connection Issues
```
Error Code 13 (NOCONN_TIMEOUT):
- Device out of range
- Bluetooth interference
- Device in pairing mode with another device
- Battery critically low

Error Code 14 (NOCONN_KEY):
- Device unpaired from source
- Pairing database corrupted
- Need to re-pair devices
```

### Device Management Issues
```
Error Code 11 (DEVICE_NOT_FOUND):
- MAC address typo
- Device never paired
- Device list cleared
- Wrong MAC address format

Error Code 12 (BUSY):
- Another app controlling device
- Device switching between connections
- Internal operations in progress
```

### Settings Issues
```
Error Code 6 (INVALID_DATA):
- Volume level > 100
- Invalid language code
- Unsupported ANR mode
- Boolean value not 0/1

Error Code 10 (INVALID_STATE):
- Trying to set call settings while on call
- Changing audio settings with no source
- Modifying locked settings
```

## Debugging Tips

### 1. Log All Transactions
```python
def log_bmap_transaction(request, response):
    logger.debug(f"TX: {request.hex()}")
    logger.debug(f"RX: {response.hex()}")
    if is_error(response):
        error_code = get_error_code(response)
        logger.error(f"BMAP Error {error_code}: {ERROR_NAMES[error_code]}")
```

### 2. Validate Before Sending
```python
def validate_packet(packet):
    if len(packet) < 4:
        raise ValueError("Packet too short")
    
    expected_length = packet[3] + 4
    if len(packet) != expected_length:
        raise ValueError(f"Length mismatch: expected {expected_length}, got {len(packet)}")
```

### 3. Monitor Device State
```python
def monitor_device_state():
    # Subscribe to status notifications
    subscribe_notification(2, 2)  # Battery level
    subscribe_notification(4, 0)  # Device management events
    
    while True:
        notification = receive_notification()
        update_device_state(notification)
```

## Error Recovery Strategies

| Error Code | Recovery Strategy |
|------------|-------------------|
| 1-2 | Retransmit packet |
| 3-5 | Check device capabilities, update request |
| 6 | Validate parameters, use default values |
| 7 | Wait for data availability, query status |
| 8 | Retry after delay |
| 9 | Increase timeout, check connection |
| 10 | Query device state, wait for state change |
| 11 | Re-pair device or update device list |
| 12 | Wait and retry, queue operations |
| 13-14 | Reconnect, check pairing |
| 15-17 | Wait for completion or fix preconditions |

## Related Pages

- [BMAP Protocol](BMAP-Protocol) - Main protocol overview
- [Device Management](BMAP-Device-Management) - Connection error handling
- [Complete Reference](BMAP-Complete-Reference) - Full protocol specification