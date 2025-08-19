Welcome to the NoQCNoLife wiki!

## Bose BMAP Protocol Documentation

Complete reverse-engineered documentation for the Bose Media Access Protocol (BMAP), extracted from the official Bose Connect app.

### 🚀 Quick Start
- **[BMAP Protocol Overview](BMAP-Protocol)** - Main protocol documentation and quick start guide
- **[Device Management](BMAP-Device-Management)** - Connect, disconnect, and manage paired devices  
- **[Code Examples](BMAP-Code-Examples)** - Ready-to-use implementation examples in Java, Python, and C++

### 📚 Reference Documentation  
- **[Complete Protocol Reference](BMAP-Complete-Reference)** - All function blocks and functions
- **[Supported Devices](BMAP-Supported-Devices)** - Complete device compatibility list
- **[Error Codes](BMAP-Error-Codes)** - Error handling and troubleshooting

### 🎯 QuietComfort 35 II Specifics
- **Device Code**: BAYWOLF
- **Product ID**: 16416
- **RFCOMM UUID**: `00001101-0000-1000-8000-00805F9B34FB`
- **Supported Functions**: Device Management, Audio Control, Status Monitoring, Settings

### 📡 Protocol Highlights
- **Transport**: Bluetooth RFCOMM (Serial Port Profile)
- **Packet Format**: 4-byte header + variable payload
- **Function Blocks**: 13 major categories (Product Info, Settings, Status, etc.)
- **Device Control**: Get/set device lists, connect/disconnect, battery status
- **Advanced Features**: Firmware updates, hearing assistance, heart rate monitoring

---
*Documentation reverse-engineered from Bose Connect app v25.2-215 • August 2024*
