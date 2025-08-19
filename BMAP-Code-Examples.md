# BMAP Code Examples

Practical implementation examples for the Bose BMAP protocol.

## Java/Android Implementation

### Basic RFCOMM Connection

```java
import android.bluetooth.BluetoothAdapter;
import android.bluetooth.BluetoothDevice;
import android.bluetooth.BluetoothSocket;
import java.util.UUID;

public class BmapConnection {
    private static final UUID SPP_UUID = UUID.fromString("00001101-0000-1000-8000-00805F9B34FB");
    private BluetoothSocket socket;
    private InputStream inputStream;
    private OutputStream outputStream;
    
    public boolean connect(String deviceAddress) {
        try {
            BluetoothAdapter adapter = BluetoothAdapter.getDefaultAdapter();
            BluetoothDevice device = adapter.getRemoteDevice(deviceAddress);
            
            socket = device.createRfcommSocketToServiceRecord(SPP_UUID);
            socket.connect();
            
            inputStream = socket.getInputStream();
            outputStream = socket.getOutputStream();
            
            return true;
        } catch (IOException e) {
            return false;
        }
    }
    
    public void disconnect() {
        try {
            if (socket != null) socket.close();
        } catch (IOException e) {
            // Handle error
        }
    }
}
```

### BMAP Packet Class

```java
public class BmapPacket {
    private int functionBlock;
    private int function;
    private int deviceId;
    private int port;
    private int operator;
    private byte[] payload;
    
    public BmapPacket(int functionBlock, int function, int operator, byte[] payload) {
        this.functionBlock = functionBlock;
        this.function = function;
        this.operator = operator;
        this.payload = payload != null ? payload : new byte[0];
        this.deviceId = 0;
        this.port = 0;
    }
    
    public byte[] toBytes() {
        byte[] packet = new byte[4 + payload.length];
        packet[0] = (byte) functionBlock;
        packet[1] = (byte) function;
        packet[2] = (byte) ((deviceId << 6) | (port << 4) | operator);
        packet[3] = (byte) payload.length;
        
        if (payload.length > 0) {
            System.arraycopy(payload, 0, packet, 4, payload.length);
        }
        
        return packet;
    }
    
    public static BmapPacket fromBytes(byte[] data) {
        if (data.length < 4) return null;
        
        int functionBlock = data[0] & 0xFF;
        int function = data[1] & 0xFF;
        int deviceId = (data[2] >> 6) & 0x03;
        int port = (data[2] >> 4) & 0x03;
        int operator = data[2] & 0x0F;
        int payloadLength = data[3] & 0xFF;
        
        byte[] payload = new byte[payloadLength];
        if (payloadLength > 0 && data.length >= 4 + payloadLength) {
            System.arraycopy(data, 4, payload, 0, payloadLength);
        }
        
        BmapPacket packet = new BmapPacket(functionBlock, function, operator, payload);
        packet.deviceId = deviceId;
        packet.port = port;
        return packet;
    }
    
    public boolean isError() {
        return operator == 4;
    }
    
    public int getErrorCode() {
        return isError() && payload.length > 0 ? payload[0] & 0xFF : -1;
    }
}
```

### Device Management Operations

```java
public class BmapDeviceManager {
    private BmapConnection connection;
    
    // Get list of paired devices (not connected devices!)
    public BmapPacket getPairedDeviceList() {
        BmapPacket request = new BmapPacket(4, 4, 1, null); // GET LIST_DEVICES
        return sendPacket(request);
    }
    
    // Connect to device
    public BmapPacket connectDevice(String macAddress) {
        byte[] payload = new byte[7];
        payload[0] = 0x00; // Flags
        
        // Convert MAC address string to bytes
        String[] macParts = macAddress.split(":");
        for (int i = 0; i < 6; i++) {
            payload[i + 1] = (byte) Integer.parseInt(macParts[i], 16);
        }
        
        BmapPacket request = new BmapPacket(4, 1, 5, payload); // START CONNECT
        return sendPacket(request);
    }
    
    // Disconnect device
    public BmapPacket disconnectDevice(String macAddress) {
        byte[] payload = macAddressToBytes(macAddress);
        BmapPacket request = new BmapPacket(4, 2, 5, payload); // START DISCONNECT
        return sendPacket(request);
    }
    
    // Get device info
    public BmapPacket getDeviceInfo(String macAddress) {
        byte[] payload = macAddressToBytes(macAddress);
        BmapPacket request = new BmapPacket(4, 5, 1, payload); // GET INFO
        return sendPacket(request);
    }
    
    // Get list of actually connected devices (full workflow)
    public List<ConnectedDevice> getConnectedDevices() {
        List<ConnectedDevice> connectedDevices = new ArrayList<>();
        
        // Step 1: Get all paired devices
        BmapPacket pairedResponse = getPairedDeviceList();
        if (pairedResponse == null || pairedResponse.isError()) {
            return connectedDevices;
        }
        
        // Parse paired device MAC addresses
        byte[] payload = pairedResponse.getPayload();
        if (payload.length < 1) return connectedDevices;
        
        int deviceCount = payload[0] & 0xFF;
        for (int i = 0; i < deviceCount; i++) {
            int offset = 1 + (i * 6);
            if (offset + 6 <= payload.length) {
                byte[] macBytes = new byte[6];
                System.arraycopy(payload, offset, macBytes, 0, 6);
                String macAddress = bytesToMacAddress(macBytes);
                
                // Step 2: Get device info to check connection status
                BmapPacket infoResponse = getDeviceInfo(macAddress);
                if (infoResponse != null && !infoResponse.isError()) {
                    ConnectedDevice device = parseDeviceInfo(infoResponse);
                    if (device.isConnected) {
                        connectedDevices.add(device);
                    }
                }
            }
        }
        
        return connectedDevices;
    }
    
    private ConnectedDevice parseDeviceInfo(BmapPacket response) {
        byte[] payload = response.getPayload();
        if (payload.length < 7) return null;
        
        // Extract MAC address (bytes 0-5)
        byte[] macBytes = new byte[6];
        System.arraycopy(payload, 0, macBytes, 0, 6);
        String macAddress = bytesToMacAddress(macBytes);
        
        // Extract flags (byte 6)
        byte flags = payload[6];
        boolean isConnected = (flags & 0x01) == 1;
        boolean isLocalDevice = ((flags >> 1) & 0x01) == 1;
        boolean isBoseProduct = ((flags >> 2) & 0x01) == 1;
        
        // Extract device name (remaining bytes after optional product info)
        int nameOffset = 7;
        if (isBoseProduct && payload.length >= 10) {
            nameOffset = 10; // Skip product info
        }
        
        String deviceName = "";
        if (nameOffset < payload.length) {
            byte[] nameBytes = new byte[payload.length - nameOffset];
            System.arraycopy(payload, nameOffset, nameBytes, 0, nameBytes.length);
            deviceName = new String(nameBytes, StandardCharsets.UTF_8).trim();
        }
        
        return new ConnectedDevice(macAddress, deviceName, isConnected, isLocalDevice, isBoseProduct);
    }
    
    private String bytesToMacAddress(byte[] macBytes) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < macBytes.length; i++) {
            if (i > 0) sb.append(":");
            sb.append(String.format("%02X", macBytes[i] & 0xFF));
        }
        return sb.toString();
    }
    
    private byte[] macAddressToBytes(String macAddress) {
        String[] parts = macAddress.split(":");
        byte[] bytes = new byte[6];
        for (int i = 0; i < 6; i++) {
            bytes[i] = (byte) Integer.parseInt(parts[i], 16);
        }
        return bytes;
    }
    
    public static class ConnectedDevice {
        public final String macAddress;
        public final String name;
        public final boolean isConnected;
        public final boolean isLocalDevice;
        public final boolean isBoseProduct;
        
        public ConnectedDevice(String macAddress, String name, boolean isConnected, 
                              boolean isLocalDevice, boolean isBoseProduct) {
            this.macAddress = macAddress;
            this.name = name;
            this.isConnected = isConnected;
            this.isLocalDevice = isLocalDevice;
            this.isBoseProduct = isBoseProduct;
        }
    }
}
```

### Status Monitoring

```java
public class BmapStatusMonitor {
    private BmapConnection connection;
    
    // Get battery level
    public int getBatteryLevel() {
        BmapPacket request = new BmapPacket(2, 2, 1, null); // GET BATTERY_LEVEL
        BmapPacket response = sendPacket(request);
        
        if (response != null && !response.isError() && response.getPayload().length > 0) {
            return response.getPayload()[0] & 0xFF;
        }
        return -1;
    }
    
    // Check charging status
    public boolean isCharging() {
        BmapPacket request = new BmapPacket(2, 5, 1, null); // GET CHARGER_DETECT
        BmapPacket response = sendPacket(request);
        
        if (response != null && !response.isError() && response.getPayload().length > 0) {
            return response.getPayload()[0] != 0;
        }
        return false;
    }
    
    // Get all status info
    public BmapPacket getAllStatus() {
        BmapPacket request = new BmapPacket(2, 1, 1, null); // GET GET_ALL_FUNCTIONS
        return sendPacket(request);
    }
}
```

## Python Implementation

### Basic BMAP Client

```python
import bluetooth
import struct
import time

class BmapClient:
    def __init__(self):
        self.socket = None
        self.connected = False
        
    def connect(self, device_address):
        """Connect to Bose device via RFCOMM"""
        try:
            self.socket = bluetooth.BluetoothSocket(bluetooth.RFCOMM)
            self.socket.connect((device_address, 1))
            self.connected = True
            return True
        except Exception as e:
            print(f"Connection failed: {e}")
            return False
            
    def disconnect(self):
        """Disconnect from device"""
        if self.socket:
            self.socket.close()
            self.connected = False
            
    def send_packet(self, function_block, function, operator, payload=None):
        """Send BMAP packet and return response"""
        if not self.connected:
            return None
            
        # Build packet
        payload = payload or b''
        device_id = 0
        port = 0
        
        packet = struct.pack('BBBB', 
            function_block,
            function, 
            (device_id << 6) | (port << 4) | operator,
            len(payload)
        ) + payload
        
        # Send packet
        self.socket.send(packet)
        
        # Read response
        header = self.socket.recv(4)
        if len(header) == 4:
            payload_length = header[3]
            if payload_length > 0:
                payload = self.socket.recv(payload_length)
                return header + payload
            return header
        return None
        
    def parse_response(self, response):
        """Parse BMAP response packet"""
        if not response or len(response) < 4:
            return None
            
        function_block = response[0]
        function = response[1]
        byte2 = response[2]
        device_id = (byte2 >> 6) & 0x03
        port = (byte2 >> 4) & 0x03
        operator = byte2 & 0x0F
        payload_length = response[3]
        payload = response[4:4+payload_length] if len(response) > 4 else b''
        
        return {
            'function_block': function_block,
            'function': function,
            'device_id': device_id,
            'port': port,
            'operator': operator,
            'payload': payload,
            'is_error': operator == 4,
            'error_code': payload[0] if operator == 4 and len(payload) > 0 else None
        }
```

### Device Management Examples

```python
class BmapDeviceManager(BmapClient):
    def get_paired_devices(self):
        """Get list of paired devices (MAC addresses only)"""
        response = self.send_packet(4, 4, 1)  # GET LIST_DEVICES
        parsed = self.parse_response(response)
        
        if not parsed or parsed['is_error'] or len(parsed['payload']) < 1:
            return []
            
        device_count = parsed['payload'][0]
        mac_addresses = []
        
        for i in range(device_count):
            offset = 1 + (i * 6)
            if offset + 6 <= len(parsed['payload']):
                mac_bytes = parsed['payload'][offset:offset+6]
                mac_address = ':'.join([f'{b:02X}' for b in mac_bytes])
                mac_addresses.append(mac_address)
                
        return mac_addresses
        
    def get_connected_devices(self):
        """Get list of actually connected devices with full info"""
        paired_devices = self.get_paired_devices()
        connected_devices = []
        
        for mac_address in paired_devices:
            device_info = self.get_device_info(mac_address)
            if device_info and device_info['is_connected']:
                connected_devices.append(device_info)
                
        return connected_devices
        
    def get_device_info(self, mac_address):
        """Get detailed device information including connection status"""
        mac_bytes = bytes.fromhex(mac_address.replace(':', ''))
        response = self.send_packet(4, 5, 1, mac_bytes)  # GET INFO
        parsed = self.parse_response(response)
        
        if not parsed or parsed['is_error'] or len(parsed['payload']) < 7:
            return None
            
        payload = parsed['payload']
        flags = payload[6]
        
        return {
            'mac_address': mac_address,
            'is_connected': bool(flags & 0x01),
            'is_local_device': bool((flags >> 1) & 0x01),
            'is_bose_product': bool((flags >> 2) & 0x01),
            'name': payload[7:].decode('utf-8').strip() if len(payload) > 7 else 'Unknown'
        }
        
    def connect_device(self, mac_address):
        """Connect to device by MAC address"""
        # Convert MAC address to bytes
        mac_bytes = bytes.fromhex(mac_address.replace(':', ''))
        payload = b'\x00' + mac_bytes  # Flags + MAC
        
        response = self.send_packet(4, 1, 5, payload)  # START CONNECT
        return self.parse_response(response)
        
    def get_battery_level(self):
        """Get current battery level"""
        response = self.send_packet(2, 2, 1)  # GET BATTERY_LEVEL
        parsed = self.parse_response(response)
        
        if parsed and not parsed['is_error'] and len(parsed['payload']) > 0:
            return parsed['payload'][0]
        return None
        
    def get_product_info(self):
        """Get device product information"""
        response = self.send_packet(0, 3, 1)  # GET PRODUCT_ID_VARIANT
        return self.parse_response(response)

# Usage example
def main():
    client = BmapDeviceManager()
    
    # Connect to QuietComfort 35 II
    if client.connect("XX:XX:XX:XX:XX:XX"):
        print("Connected to device")
        
        # Get battery level
        battery = client.get_battery_level()
        print(f"Battery level: {battery}%")
        
        # Get product info
        info = client.get_product_info()
        print(f"Product info: {info}")
        
        # Get device list
        devices = client.get_device_list()
        print(f"Paired devices: {devices}")
        
        client.disconnect()
```

## C++ Implementation

### Basic Packet Structure

```cpp
#include <vector>
#include <cstdint>

class BmapPacket {
private:
    uint8_t functionBlock;
    uint8_t function;
    uint8_t deviceId;
    uint8_t port;
    uint8_t operator_;
    std::vector<uint8_t> payload;
    
public:
    BmapPacket(uint8_t fb, uint8_t func, uint8_t op, const std::vector<uint8_t>& data = {})
        : functionBlock(fb), function(func), operator_(op), payload(data), deviceId(0), port(0) {}
    
    std::vector<uint8_t> serialize() const {
        std::vector<uint8_t> packet;
        packet.push_back(functionBlock);
        packet.push_back(function);
        packet.push_back((deviceId << 6) | (port << 4) | operator_);
        packet.push_back(static_cast<uint8_t>(payload.size()));
        packet.insert(packet.end(), payload.begin(), payload.end());
        return packet;
    }
    
    static BmapPacket deserialize(const std::vector<uint8_t>& data) {
        if (data.size() < 4) throw std::invalid_argument("Packet too short");
        
        uint8_t fb = data[0];
        uint8_t func = data[1];
        uint8_t byte2 = data[2];
        uint8_t payloadLen = data[3];
        
        std::vector<uint8_t> payload;
        if (payloadLen > 0 && data.size() >= 4 + payloadLen) {
            payload.assign(data.begin() + 4, data.begin() + 4 + payloadLen);
        }
        
        BmapPacket packet(fb, func, byte2 & 0x0F, payload);
        packet.deviceId = (byte2 >> 6) & 0x03;
        packet.port = (byte2 >> 4) & 0x03;
        return packet;
    }
    
    bool isError() const { return operator_ == 4; }
    uint8_t getErrorCode() const { 
        return (isError() && !payload.empty()) ? payload[0] : 0; 
    }
};
```

## Error Handling Patterns

### Retry Logic

```python
def send_with_retry(client, function_block, function, operator, payload=None, max_retries=3):
    """Send packet with automatic retry for recoverable errors"""
    for attempt in range(max_retries):
        response = client.send_packet(function_block, function, operator, payload)
        parsed = client.parse_response(response)
        
        if not parsed:
            continue  # Communication error, retry
            
        if not parsed['is_error']:
            return parsed  # Success
            
        error_code = parsed['error_code']
        if error_code == 12:  # BUSY
            time.sleep(1)  # Wait and retry
            continue
        elif error_code in [13, 14]:  # Connection errors
            client.disconnect()
            if not client.connect(device_address):
                break
            continue
        else:
            break  # Non-recoverable error
            
    return parsed  # Return last response (likely an error)
```

### State Validation

```java
public class BmapStateManager {
    private boolean connected = false;
    private Set<Integer> supportedFunctionBlocks = new HashSet<>();
    
    public boolean validateOperation(int functionBlock, int function) {
        if (!connected) {
            throw new IllegalStateException("Device not connected");
        }
        
        if (!supportedFunctionBlocks.contains(functionBlock)) {
            throw new UnsupportedOperationException(
                "Function block " + functionBlock + " not supported");
        }
        
        return true;
    }
    
    public void querySupportedFeatures() {
        // Query all supported function blocks
        BmapPacket request = new BmapPacket(0, 2, 1, null); // GET ALL_FUNCTION_BLOCKS
        BmapPacket response = sendPacket(request);
        
        if (response != null && !response.isError()) {
            parseSupportedFunctionBlocks(response.getPayload());
        }
    }
}
```

## Related Pages

- [BMAP Protocol](BMAP-Protocol) - Main protocol overview
- [Device Management](BMAP-Device-Management) - Device control functions
- [Error Codes](BMAP-Error-Codes) - Error handling reference