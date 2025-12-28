Detailed setup instructions for each communication protocol supported by Serial Studio.

## Overview

This page provides in-depth setup guides for Serial Studio's communication protocols. For a general overview of all protocols, see [Communication Protocols](Communication-Protocols).

---

## Quick Navigation

### Free Protocols
- [Serial/UART](#serialuart-setup) - USB and hardware serial communication
- [TCP/UDP Network](#tcpudp-network-setup) - Network communication
- [Bluetooth Low Energy](#bluetooth-le-setup) - Wireless BLE devices

### Pro Protocols
- [MQTT Integration](#mqtt-integration-pro) - IoT cloud messaging
- [Modbus](#modbus-setup-pro) - Industrial PLCs and SCADA
- [CAN Bus](#can-bus-setup-pro) - Automotive and industrial networks
- [Audio Input](#audio-input-setup-pro) - Sound and vibration analysis

---

## Serial/UART Setup

**Availability:** Free and Pro

**Hardware:** USB cable, USB-to-Serial adapter, or direct UART connection

**Full documentation:** [Data Sources - Serial Port](Data-Sources#serial-port)

**Educational Video - Serial Communication Basics:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/IyGwvGzrqp8" title="Understanding UART" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

*Video: Learn the fundamentals of UART and serial communication protocols.*

### Quick Setup

1. **Connect device** via USB
2. **Open Serial Studio**
3. **Select COM port** from dropdown
4. **Set baud rate** to match device (common: 9600, 115200)
5. **Set delimiter** (usually newline: `\n`)
6. **Click Connect**

### Common Issues

**Port not showing?**
- Linux: Add user to `dialout` group (see [Troubleshooting](Troubleshooting-Guide#linux-serial-port-permission-denied))
- Windows: Install driver (CH340, FTDI, CP210x)
- All: Check USB cable, try different port

**No data appearing?**
- Verify baud rate matches device
- Check delimiters are correct
- Try disabling DTR signal

---

## TCP/UDP Network Setup

**Availability:** Free and Pro

**Hardware:** Ethernet or WiFi connection

**Full documentation:** [Data Sources - Network Socket](Data-Sources#network-socket)

### Quick Setup

1. **Get device's IP address and port**
2. **In Serial Studio:**
   - Select **Network Socket** as data source
   - Choose **TCP** or **UDP**
   - Enter IP address and port
   - Click Connect

### TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Reliability | Guaranteed delivery | No guarantee |
| Connection | Connection-oriented | Connectionless |
| Speed | Slightly slower | Faster |
| Use when | Data integrity critical | Speed critical, some loss OK |

### Common Issues

**Cannot connect (TCP)?**
- Ping device to verify network connectivity
- Check firewall settings
- Verify device is listening on that port

**No data (UDP)?**
- Verify device is sending to correct IP/port
- Check your computer's IP (it may have changed via DHCP)
- Allow Serial Studio through firewall

---

## Bluetooth LE Setup

**Availability:** Free and Pro

**Hardware:** Bluetooth 4.0+ capable computer, BLE-enabled device

**Full documentation:** [Data Sources - Bluetooth LE](Data-Sources#bluetooth-low-energy-ble)

**Educational Video - Bluetooth Low Energy Tutorial:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/x3DJxfAHCwA" title="Bluetooth Low Energy (BLE) Introduction" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

*Video: Introduction to BLE concepts including services, characteristics, and GATT.*

### Quick Setup

1. **Ensure Bluetooth is enabled** on computer
2. **Put BLE device in advertising mode**
3. **In Serial Studio:**
   - Select **Bluetooth LE** as data source
   - Click **Scan** button
   - Select your device from list
   - Click Connect

### Common Issues

**Device not found in scan?**
- Ensure device is advertising (not already connected elsewhere)
- Move device closer to computer
- Restart Bluetooth on computer

**Connected but no data?**
- Verify correct service/characteristic UUIDs
- Check device is sending notifications

---

## MQTT Integration (Pro)

**Availability:** Pro only

**Hardware:** Internet connection, MQTT broker

**Full documentation:** [MQTT Integration](MQTT-Integration)

### What is MQTT?

MQTT is a lightweight publish/subscribe messaging protocol designed for IoT. Devices publish data to **topics**, and Serial Studio subscribes to those topics.

**Educational Video - MQTT Protocol Basics:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/EIxdz-2rhLs" title="What is MQTT and How It Works" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

*Video: Understanding MQTT publish/subscribe model and how to use it in IoT projects.*

### Quick Setup

1. **Get MQTT broker details:**
   - Broker address (e.g., `test.mosquitto.org`)
   - Port (usually 1883 for plain, 8883 for TLS)
   - Username/password (if required)
   - Topic to subscribe to

2. **In Serial Studio:**
   - Select **MQTT** as data source
   - Enter broker address and port
   - Enter credentials (if needed)
   - Enter topic to subscribe to (e.g., `sensors/temperature`)
   - Click Connect

### Popular MQTT Brokers

**Public Test Brokers (for testing only):**
- `test.mosquitto.org:1883`
- `broker.hivemq.com:1883`

**Self-Hosted:**
- [Mosquitto](https://mosquitto.org/) - Lightweight, easy setup
- [EMQX](https://www.emqx.io/) - Scalable, enterprise-grade

**Cloud Services:**
- AWS IoT Core
- Azure IoT Hub
- Google Cloud IoT Core

### Topic Patterns

MQTT supports wildcard subscriptions:
- `+` matches single level: `sensors/+/temperature` matches `sensors/room1/temperature`
- `#` matches multiple levels: `sensors/#` matches all under `sensors/`

### Security

**Use TLS for production:**
- Port 8883 (TLS)
- Provide CA certificate path
- Never expose credentials in code

**Best practices:**
- Always use username/password authentication
- Use certificate-based auth for enhanced security
- Use unique client IDs
- Set appropriate QoS levels

### Example: ESP32 Publishing to MQTT

**Device code (Arduino/ESP32):**
```cpp
#include <WiFi.h>
#include <PubSubClient.h>

WiFiClient espClient;
PubSubClient client(espClient);

void setup() {
    // Connect to WiFi...
    client.setServer("broker.hivemq.com", 1883);
}

void loop() {
    if (!client.connected()) {
        client.connect("ESP32-Client");
    }

    // Publish sensor data
    String payload = String(temperature) + "," +
                     String(humidity) + "," +
                     String(pressure);

    client.publish("mydevice/sensors", payload.c_str());
    delay(1000);
}
```

**Serial Studio:**
- Broker: `broker.hivemq.com`
- Port: `1883`
- Topic: `mydevice/sensors`

### Troubleshooting

See [MQTT Integration - Troubleshooting](MQTT-Integration#troubleshooting-mqtt)

---

## Modbus Setup (Pro)

**Availability:** Pro only

**Hardware:**
- Modbus RTU: RS-485 to USB adapter
- Modbus TCP: Network connection

### What is Modbus?

Modbus is an industrial communication protocol widely used in PLCs, SCADA systems, and industrial equipment. It allows reading/writing registers and coils.

**Educational Video - Modbus Communication Tutorial:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/txi2p5_OjKU" title="Modbus Protocol Explained" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

*Video: Comprehensive guide to understanding Modbus RTU and TCP protocols.*

### Modbus Variants

| Variant | Medium | Common Use |
|---------|--------|------------|
| **Modbus RTU** | RS-485 serial | Industrial automation, direct device connection |
| **Modbus TCP** | Ethernet/IP | Network-based industrial systems |

### Modbus Concepts

**Slave ID (Unit ID):** Device address (1-247)

**Function Codes:**
- **01**: Read Coils (read multiple discrete outputs)
- **02**: Read Discrete Inputs (read multiple discrete inputs)
- **03**: Read Holding Registers (read multiple 16-bit registers)
- **04**: Read Input Registers (read multiple 16-bit input registers)

**Registers:**
- **Coils**: Single-bit values (ON/OFF)
- **Discrete Inputs**: Single-bit read-only
- **Holding Registers**: 16-bit read/write values
- **Input Registers**: 16-bit read-only values

### Modbus RTU Setup

1. **Connect RS-485 adapter** to computer
2. **Connect device:**
   - A/B terminals to RS-485 lines
   - Proper polarity (A to A, B to B)
   - Termination resistors (120Ω at each end)

3. **In Serial Studio:**
   - Select **Modbus** as data source
   - Choose **Modbus RTU**
   - Select COM port
   - Configure baud rate (common: 9600, 19200)
   - Set Slave ID (device address)
   - Choose Function Code (usually 03 or 04)
   - Set Start Address (first register to read)
   - Set Register Count (how many registers)
   - Set Poll Interval (how often to query, in ms)
   - Click Connect

### Modbus TCP Setup

1. **Connect device to network**
2. **Get device's IP address**

3. **In Serial Studio:**
   - Select **Modbus** as data source
   - Choose **Modbus TCP**
   - Enter IP address
   - Enter port (default: 502)
   - Set Slave ID (usually 1 for TCP)
   - Choose Function Code
   - Set Start Address and Register Count
   - Set Poll Interval
   - Click Connect

### Example: Reading PLC Holding Registers

**Scenario:** Read 10 holding registers from a PLC

**Configuration:**
- Protocol: Modbus TCP
- IP: `192.168.1.100`
- Port: `502`
- Slave ID: `1`
- Function Code: `03` (Read Holding Registers)
- Start Address: `0`
- Register Count: `10`
- Poll Interval: `100` ms

**Project Setup:**
1. Create group with 10 datasets
2. Dataset 1 maps to register 0
3. Dataset 2 maps to register 1
4. ... and so on

### Register Data Types

Modbus registers are 16-bit, but can represent different data types:

| Type | Registers | Range | Notes |
|------|-----------|-------|-------|
| Int16 | 1 | -32768 to 32767 | Signed 16-bit |
| UInt16 | 1 | 0 to 65535 | Unsigned 16-bit |
| Int32 | 2 | -2^31 to 2^31-1 | Two consecutive registers |
| Float | 2 | IEEE 754 | Two consecutive registers |

**Use parser function to combine registers for 32-bit values:**
```javascript
function parse(frame) {
    // frame is array of 16-bit register values
    // Combine registers 0-1 into 32-bit integer
    let value32bit = (frame[0] << 16) | frame[1];
    return [value32bit];
}
```

### Troubleshooting Modbus

**No response from device:**
- ✓ Verify Slave ID matches device
- ✓ Check wiring (RTU: A/B terminals, polarity)
- ✓ Verify baud rate (RTU) or IP/port (TCP)
- ✓ Check function code is supported by device
- ✓ Ensure termination resistors present (RTU: 120Ω at each end)

**Timeout errors:**
- Increase timeout in settings
- Reduce poll frequency
- Check network/serial connection stability

**Invalid data:**
- Verify start address is correct
- Check register count doesn't exceed device limits
- Consider byte order (endianness) for multi-register values

### Example Projects

- [Modbus PLC Simulator](https://github.com/Serial-Studio/Serial-Studio/tree/master/examples) - Example in repository

---

## CAN Bus Setup (Pro)

**Availability:** Pro only

**Hardware:** CAN bus adapter (PEAK PCAN-USB, Kvaser, CANable, etc.)

### What is CAN Bus?

Controller Area Network (CAN) is a robust vehicle bus standard designed for microcontrollers and devices to communicate without a host computer. Widely used in automotive and industrial applications.

**Educational Video - CAN Bus Introduction:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/JZSCzRT9TTo" title="Understanding CAN Bus" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

*Video: Learn how CAN Bus works and how it's used in automotive and industrial applications.*

**Educational Video - DBC Files Explained:**

<iframe width="560" height="315" src="https://www.youtube.com/embed/AV83zt-w-Qk" title="CAN DBC Files Tutorial" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

*Video: Understanding DBC database files for CAN message decoding.*

### Hardware Requirements

**CAN Adapter:**
- PEAK PCAN-USB
- Kvaser interfaces
- CANable (slcan firmware)
- Other SocketCAN-compatible adapters (Linux)

**Physical Connection:**
- CAN-H (High)
- CAN-L (Low)
- Ground
- 120Ω termination resistors at each end of bus

### Quick Setup

1. **Connect CAN adapter** to computer
2. **Install adapter drivers** (if required)
3. **Connect to CAN bus:**
   - CAN-H to CAN-H
   - CAN-L to CAN-L
   - Ground connection
   - Verify termination resistors (120Ω at each end)

4. **In Serial Studio:**
   - Select **CAN Bus** as data source
   - Select adapter/interface
   - Set bitrate (match network: common values are 250 kbps, 500 kbps, 1 Mbps)
   - Enable "Extended Frames" if using 29-bit identifiers
   - Click Connect

### CAN Bus Bitrates

| Application | Typical Bitrate |
|-------------|----------------|
| Automotive (OBD-II) | 500 kbps |
| Industrial CAN | 250 kbps or 500 kbps |
| CAN FD (high-speed) | 1-8 Mbps data phase |

**Important:** Bitrate MUST match the network, or you'll see errors.

### Using DBC Files

DBC (CAN Database) files define CAN message structures and signal mappings.

**To import DBC:**
1. Open Project Editor
2. Click "Import DBC"
3. Select .dbc file
4. Serial Studio automatically creates datasets for all signals

**What is a DBC file?**
A DBC file contains:
- Message definitions (CAN IDs, lengths)
- Signal definitions (bit positions, scaling, units)
- Enum definitions (value meanings)

**Example DBC content:**
```
BO_ 500 EngineData: 8 Engine
 SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16000] "rpm" Vector__XXX
 SG_ VehicleSpeed : 16|8@1+ (1,0) [0|255] "km/h" Vector__XXX
```

This defines:
- Message ID 500 ("EngineData"), 8 bytes long
- Signal "EngineSpeed": starts at bit 0, 16 bits long, scale 0.25, units "rpm"
- Signal "VehicleSpeed": starts at bit 16, 8 bits long, scale 1, units "km/h"

### Manual Frame Parsing (without DBC)

If you don't have a DBC file, write a custom parser:

```javascript
function parse(frame) {
    // frame is array of bytes from CAN message
    // [byte0, byte1, byte2, byte3, byte4, byte5, byte6, byte7]

    // Example: Parse automotive data
    let rpm = (frame[0] << 8) | frame[1];  // Bytes 0-1: RPM
    let speed = frame[2];                   // Byte 2: Speed (km/h)
    let temp = frame[3] - 40;               // Byte 3: Temp (offset by 40°C)
    let throttle = frame[4] * 0.392;        // Byte 4: Throttle (%)

    return [rpm, speed, temp, throttle];
}
```

### OBD-II Automotive Example

**Reading engine RPM and vehicle speed:**

**Hardware:**
- OBD-II to CAN adapter
- Connect to vehicle's OBD-II port (usually under dashboard)

**Configuration:**
- Bitrate: 500 kbps (standard OBD-II)
- Some adapters automatically handle PID requests
- Others require manual PID sending

**Common OBD-II PIDs:**
- 0x0C: Engine RPM
- 0x0D: Vehicle Speed
- 0x05: Engine Coolant Temperature

**Note:** OBD-II is complex. Consider using OBD-II specific software or adapters with built-in translation.

### CAN Bus Filtering

For busy CAN networks, use filtering to reduce data:
- **Acceptance filters**: Only show specific CAN IDs
- **Useful for**: Focusing on specific ECU messages

(Feature availability depends on adapter and Serial Studio version)

### Troubleshooting CAN Bus

**No messages received:**
- ✓ Verify bitrate matches network
- ✓ Check CAN-H and CAN-L connections
- ✓ Ensure termination resistors present (120Ω at each end)
- ✓ Check adapter is recognized by OS
- ✓ Try different CAN channel (if adapter has multiple)

**Garbled/incorrect data:**
- Verify bitrate is exactly correct
- Check if extended frames are used (29-bit IDs vs 11-bit)
- Validate DBC file matches vehicle/device

**High error rate:**
- Check cable quality and length
- Verify termination (measure resistance: should be ~60Ω between CAN-H and CAN-L)
- Look for electromagnetic interference sources
- Ensure proper ground connection

**DBC import fails:**
- Verify DBC file format is correct
- Check for syntax errors in DBC
- Ensure DBC matches protocol version

### Example Projects

- [CAN Bus Example](https://github.com/Serial-Studio/Serial-Studio/tree/master/examples) - ECU simulator

---

## Audio Input Setup (Pro)

**Availability:** Pro only

**Hardware:** Audio input device (microphone, line-in, audio interface)

### What is Audio Input?

Serial Studio Pro can capture audio from your computer's audio input and visualize it in real-time. Useful for:
- Audio spectrum analysis
- Vibration monitoring (via audio-coupled sensors)
- Acoustic measurements
- Analog signal visualization (within audio frequency range: 20 Hz - 20 kHz)

### Hardware Setup

**For Audio Analysis:**
- Built-in microphone
- External USB microphone
- Audio interface

**For Vibration/Sensor Monitoring:**
- Piezo sensor or accelerometer
- Sensor output → 3.5mm audio jack adapter
- Connect to computer's line-in (not mic-in)

**Why line-in vs mic-in?**
- **Line-in**: No automatic gain control, better for sensors
- **Mic-in**: Has gain/boost, designed for microphones

### Quick Setup

1. **Connect audio source** to computer
2. **In Serial Studio:**
   - Select **Audio Input** as data source
   - Choose input device from dropdown
   - Set sample rate (44.1 kHz or 48 kHz recommended)
   - Choose Mono or Stereo
   - Set frame size (samples per frame)
   - Click Connect

3. **Create visualization:**
   - Use **FFT Plot widget** for frequency spectrum
   - Use **Plot widget** for waveform
   - Use **Data Grid** for numeric analysis

### Sample Rate Selection

| Sample Rate | Max Frequency | Use Case |
|-------------|---------------|----------|
| 44.1 kHz | ~22 kHz | Standard audio (music, speech) |
| 48 kHz | ~24 kHz | Professional audio |
| 96 kHz | ~48 kHz | High-resolution audio (if supported) |

**Nyquist theorem:** Max detectable frequency = Sample Rate / 2

### Frame Size

Frame size determines update rate:
- **Smaller frames** (512, 1024): Faster updates, lower frequency resolution
- **Larger frames** (4096, 8192): Slower updates, better frequency resolution

**For FFT:**
- Larger frame = better frequency resolution
- Typical: 2048 or 4096 samples

### Example: FFT Audio Spectrum Analyzer

**Setup:**
- Input Device: Microphone
- Sample Rate: 44.1 kHz
- Channels: Mono
- Frame Size: 2048

**Project:**
1. Create group with one dataset
2. Set dataset widget to "FFT Plot"
3. FFT automatically calculated and displayed

### Example: Vibration Monitor

**Hardware:**
- Piezo vibration sensor
- Sensor → 3.5mm jack adapter
- Connect to computer's line-in

**Use:**
- Monitor machinery vibrations
- Detect resonance frequencies
- Identify bearing failures (via frequency analysis)

**Project:**
- FFT Plot shows vibration frequency spectrum
- Look for peaks at known fault frequencies

### Platform-Specific Notes

**Windows:**
- May need to enable "Stereo Mix" or "What U Hear" in sound settings

**macOS:**
- May require permissions in System Preferences → Security & Privacy → Microphone
- Built-in mic might require app permission

**Linux:**
- Use ALSA or PulseAudio
- Check `arecord -l` to list input devices

### Audio Format

Serial Studio provides raw PCM samples to the parser function:
- **Mono**: Array of single-channel samples
- **Stereo**: Interleaved left/right samples

**Sample values:** -1.0 to +1.0 (normalized)

### Tips

**For accurate measurements:**
- Use **line-in** (not mic-in) to avoid automatic gain
- **Disable audio enhancements** in OS settings (noise cancellation, etc.)
- Use external audio interface for better quality

**For vibration monitoring:**
- Calibrate sensor (if needed)
- Use appropriate coupling (adhesive, magnet, probe)
- Monitor known fault frequencies

**For frequency analysis:**
- Use FFT Plot widget
- Larger frame size = better frequency resolution
- Window functions reduce spectral leakage (Serial Studio handles this)

### Limitations

- **Frequency range**: 20 Hz - 20 kHz (typical audio hardware)
- **DC signals**: Can't measure DC or very low frequencies
- **Resolution**: 16-bit or 24-bit (depending on hardware)
- **Not for high-speed data**: Max sample rate typically 48-96 kHz

### Troubleshooting Audio

**No audio detected:**
- ✓ Check input device selected correctly
- ✓ Verify audio source connected and powered
- ✓ Check OS audio input levels (not muted)
- ✓ Grant microphone permissions (macOS)

**Distorted signal:**
- Reduce input volume/gain
- Check for clipping in OS audio settings
- Use attenuator if signal is too strong

**Noisy signal:**
- Use shielded cables
- Move away from electrical noise sources (power supplies, motors)
- Enable ground loop isolation if needed
- Use balanced input if available

**FFT shows no peaks:**
- Verify audio is actually being captured (check waveform first)
- Increase input gain
- Check frequency range matches expected signal

---

## See Also

- [Communication Protocols](Communication-Protocols) - Protocol overview and comparison
- [Data Sources](Data-Sources) - General configuration for all protocols
- [Troubleshooting Guide](Troubleshooting-Guide) - Common issues and solutions
- [Pro vs Free Features](Pro-vs-Free-Features) - Compare protocol availability

---

## Need Help?

- **Specific protocol issues?** Check [Troubleshooting Guide](Troubleshooting-Guide)
- **General questions?** Visit [GitHub Discussions](https://github.com/Serial-Studio/Serial-Studio/discussions)
- **Pro support:** Email alex@serial-studio.com (Pro license holders)
