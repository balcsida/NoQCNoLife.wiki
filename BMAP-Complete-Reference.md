# BMAP Complete Protocol Reference

This page contains the complete technical reference for the Bose Media Access Protocol (BMAP).

## Packet Structure

### Header Format (4 bytes)
```
Byte 0: Function Block (0-255)
Byte 1: Function (0-255)
Byte 2: [DeviceId(2bits)][Port(2bits)][Operator(4bits)]
Byte 3: Data Length (0-255)
```

### Operator Values
| Value | Name | Description |
|-------|------|-------------|
| 0 | SET | Set a value |
| 1 | GET | Get a value |
| 2 | SET_GET | Set and get a value |
| 3 | STATUS | Status response |
| 4 | ERROR | Error response |
| 5 | START | Start an operation |
| 6 | RESULT | Result response |
| 7 | PROCESSING | Processing response |

## Complete Function Blocks

### Function Block 0: PRODUCT_INFO
Product identification and version information.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | BMAP_VERSION | Protocol version information |
| 2 | ALL_FUNCTION_BLOCKS | Get all supported function blocks |
| 3 | PRODUCT_ID_VARIANT | Product ID and variant |
| 4 | GET_ALL_FUNCTIONS | Get all available functions |
| 5 | FIRMWARE_VERSION | Device firmware version |
| 6 | MAC_ADDRESS | Device MAC address |
| 7 | SERIAL_NUMBER | Device serial number |
| 10 | HARDWARE_REVISION | Hardware revision information |
| 11 | COMPONENT_DEVICES | Connected component devices |

### Function Block 1: SETTINGS
Device settings and configuration.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | GET_ALL | Get all settings |
| 2 | PRODUCT_NAME | Device product name |
| 3 | VOICE_PROMPTS | Voice prompt settings |
| 4 | STANDBY_TIMER | Auto-standby timer settings |
| 5 | CNC | Call and music control settings |
| 6 | ANR | Active noise reduction settings |
| 7 | BASS_CONTROL | Bass level control |
| 8 | ALERTS | Audio alert settings |
| 9 | BUTTONS | Button configuration |
| 10 | MULTIPOINT | Multi-device connection settings |
| 11 | SIDETONE | Sidetone (microphone feedback) settings |
| 21 | IMU_VOLUME_CONTROL | Motion-based volume control |

### Function Block 2: STATUS
Device status monitoring.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | GET_ALL_FUNCTIONS | Get all status functions |
| 2 | BATTERY_LEVEL | Current battery level |
| 3 | AUX_CABLE_DETECTION | AUX cable connection status |
| 4 | MIC_LEVEL | Microphone level (not implemented) |
| 5 | CHARGER_DETECT | Charger connection status |

### Function Block 3: FIRMWARE_UPDATE
Over-the-air firmware update functionality.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | STATE | Current firmware update state |
| 2 | INIT | Initialize firmware update process |
| 3 | DATA_TRANSFER | Transfer firmware data chunks |
| 4 | SYNCHRONIZE | Synchronize firmware update |
| 5 | VALIDATE | Validate firmware integrity |
| 6 | RUN | Execute firmware update |
| 7 | RESET | Reset device after update |

### Function Block 4: DEVICE_MANAGEMENT
Bluetooth device pairing and connection management.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | CONNECT | Connect to a device |
| 2 | DISCONNECT | Disconnect from a device |
| 3 | REMOVE_DEVICE | Remove device from pairing list |
| 4 | LIST_DEVICES | Get list of paired devices |
| 5 | INFO | Get device information |
| 6 | EXTENDED_INFO | Get extended device information |
| 7 | CLEAR_DEVICE_LIST | Clear all paired devices |
| 8 | PAIRING_MODE | Enter/exit pairing mode |
| 9 | LOCAL_MAC_ADDRESS | Get local device MAC address |
| 10 | PREPARE_P2P | Prepare peer-to-peer connection |
| 11 | P2P_MODE | Peer-to-peer mode control |
| 12 | ROUTING | Device routing control |

### Function Block 5: AUDIO_MANAGEMENT
Audio playback control and information.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | SOURCE | Audio source management |
| 2 | GET_ALL | Get all audio management functions |
| 3 | CONTROL | Audio control (play/pause/next/previous) |
| 4 | STATUS | Audio playback status |
| 5 | VOLUME | Volume control |
| 6 | NOW_PLAYING | Current track information |

### Function Block 7: CONTROL
Device control functions.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | GET_ALL | Get all control functions |
| 2 | CHIRP | Device location chirp/beep |

### Function Block 9: NOTIFICATION
Event notification subscription management.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | RESET | Reset all notifications |
| 2 | BY_FBLOCK | Subscribe to function block notifications |
| 3 | BY_FUNCTION | Subscribe to specific function notifications |
| 4 | PERIODIC | Periodic notification settings |

### Function Block 12: HEARING_ASSISTANCE
Hearing aid functionality for supported devices.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | WDRC_BRIEF_UPDATE | Wide Dynamic Range Compression update |
| 2 | WDRC_INDIVIDUAL_UPDATES | Individual WDRC updates |
| 3 | DIRECTIONALITY | Microphone directionality control |
| 4 | DIRECTIONALITY_SETTINGS | Available directionality settings |
| 5 | NR_CONTROL | Noise reduction control |
| 6 | NR_SETTINGS | Noise reduction settings |
| 7 | MAPPED_SETTINGS_STANDARD_MODE | Standard mode settings |
| 8 | WDRC_BAND_DEFS | WDRC band definitions |
| 9 | EQ_BAND_DEFS | Equalizer band definitions |
| 10 | SUB_PROCESSOR_VERSION | Sub-processor version |
| 11 | MUTING | Audio muting control |
| 12 | BOOST_EQ | Boost equalizer settings |
| 13 | LIMITS | Audio processing limits |
| 14 | SUB_PROCESSOR_STATUS | Sub-processor status |
| 15 | MAPPED_SETTINGS_MODE | Mapped settings mode |
| 16 | MAPPED_SETTING_OFFSET_CONTROL_MODE | Setting offset control |
| 17 | GLOBAL_MUTE | Global mute control |
| 18 | ALGORITHM_CONTROL | Hearing algorithm control |
| 19 | LIVE_METRICS | Live hearing metrics |
| 20 | DOFF_AUTO_OFF_TIME | Auto-off time when removed |

### Function Block 13: DATA_COLLECTION
Data collection and analytics.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | GET_ALL | Get all data collection functions |
| 2 | RECORDS | Data collection records |
| 3 | PAUSE | Pause data collection |
| 4 | CLEAR | Clear collected data |
| 5 | UID | Unique identifier for data collection |
| 6 | ENABLE | Enable/disable data collection |

### Function Block 14: HEART_RATE
Heart rate monitoring for fitness-enabled devices.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | GET_ALL | Get all heart rate functions |
| 2 | HEART_RATE | Current heart rate measurement |
| 3 | HEART_RATE_STATS | Heart rate statistics |
| 4 | SPEED_AND_DISTANCE | Speed and distance measurements |
| 5 | STEP_RATE_STATS | Step rate statistics |
| 6 | CALORIES | Calorie burn information |
| 7 | VO2 | VO2 max measurements |
| 8 | USER_INFO | User information for calculations |
| 9 | WORKOUT_INFO | Workout session information |
| 10 | HR_READING_RELIABILITY | Heart rate reading reliability |
| 11 | OPTICAL_SENSOR_STATUS | Optical sensor status |
| 12 | POST_STATUS | Power-on self-test status |
| 13 | CALIBRATION_INFO | Sensor calibration information |
| 14 | FIRMWARE_VERSION | Heart rate module firmware version |
| 15 | HARDWARE_INFO | Heart rate hardware information |

### Function Block 16: VPA (Voice Personal Assistant)
Voice assistant integration.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | GET_ALL | Get all VPA functions |
| 2 | SUPPORTED_VPAS | List supported voice assistants |

### Function Block 21: AUGMENTED_REALITY
Augmented reality features for supported devices.

| Function | Value | Name | Description |
|----------|-------|------|-------------|
| 0 | FUNCTION_BLOCK_INFO | Get function block information |
| 1 | GET_ALL | Get all AR functions |
| 2 | AR_STREAMING_STATUS | AR streaming status |

## Reserved Function Blocks

The following function block IDs are reserved or not implemented:
- **Function Block 6**: CALL_MANAGEMENT (reserved)
- **Function Block 8**: DEBUG (reserved)
- **Function Block 10**: RESERVED_BOSEBUILD_1
- **Function Block 11**: RESERVED_BOSEBUILD_2
- **Function Block 15**: (Gap in sequence)