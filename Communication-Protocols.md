Serial Studio supports multiple communication protocols, allowing you to connect to virtually any device. This page helps you understand which protocol to use for your project.

## Supported Protocols Overview

Serial Studio supports **10 different communication protocols**, each designed for specific use cases:

| Protocol | Type | Range | Speed | Best For | Pro Required |
|----------|------|-------|-------|----------|--------------|
| **Serial/UART** | Wired | Cable length | Low-High | Arduino, embedded dev | No |
| **TCP/UDP Network** | Wired/WiFi | Local/Internet | Medium-High | ESP32, remote devices | No |
| **Bluetooth LE** | Wireless | ~10-100m | Low-Medium | Battery-powered sensors | No |
| **MQTT** | Internet | Global | Medium | IoT cloud, distributed systems | Yes |
| **Modbus** | Wired/Network | Local/Network | Medium | Industrial PLCs, SCADA | Yes |
| **CAN Bus** | Wired | Vehicle/Industrial | High | Automotive, industrial machinery | Yes |
| **Audio Input** | Wired | Cable length | High | Sound analysis, vibration monitoring | Yes |
| **Raw USB** | Wired | Cable length | High | Custom USB devices (bulk/isochronous) | Yes |
| **HID Devices** | Wired | Cable length | Medium | Gamepads, custom USB HIDs, sensors | Yes |
| **Process I/O** | Local | N/A | Varies | Child process stdout, named pipes | Yes |

## Free Protocols (GPLv3)

These protocols are available in both the free (GPLv3) and Pro versions:

### Serial/UART

**What it is:** Traditional serial communication over USB, RS-232, or hardware UART.

**When to use:**
- Connecting Arduino, ESP32, or other microcontrollers via USB
- Direct hardware UART connections
- RS-232/RS-485 industrial devices
- Quick prototyping and development

**Typical applications:**
- Arduino sensor projects
- Embedded systems development
- Hardware debugging
- Educational projects

**Educational Video - Understanding Serial Communication:**

[![Understanding UART](https://img.youtube.com/vi/IyGwvGzrqp8/0.jpg)](https://www.youtube.com/watch?v=IyGwvGzrqp8)

*Video: Understanding UART Communication - A comprehensive introduction to serial communication fundamentals.*

**Learn more:** [Data Sources - Serial Port Configuration](Data-Sources#serial-port)

---

### TCP/UDP Network

**What it is:** Network communication over Ethernet or WiFi using TCP (reliable) or UDP (fast) protocols.

**When to use:**
- ESP8266/ESP32 WiFi projects
- Remote data acquisition over network
- Distributed sensor systems
- When devices are on the same network or internet

**Typical applications:**
- ESP32-based weather stations
- Remote telemetry over WiFi
- Network-connected sensors
- Multi-device monitoring

**Learn more:** [Data Sources - Network Socket Configuration](Data-Sources#network-socket)

---

### Bluetooth Low Energy (BLE)

**What it is:** Low-power wireless protocol for short-range communication (typically 10-100 meters).

**When to use:**
- Battery-powered wireless sensors
- Wearable devices
- Mobile device integration
- Low-power applications

**Typical applications:**
- Heart rate monitors
- Environmental sensors
- Fitness trackers
- Wireless IMU/accelerometer modules

**Educational Video - Bluetooth Low Energy Explained:**

[![Bluetooth Low Energy (BLE) Introduction](https://img.youtube.com/vi/JSQhRyTKnW4/0.jpg)](https://www.youtube.com/watch?v=JSQhRyTKnW4)

*Video: Introduction to Bluetooth Low Energy - Learn about BLE fundamentals, services, and characteristics.*

**Learn more:** [Data Sources - Bluetooth LE Configuration](Data-Sources#bluetooth-low-energy-ble)

---

## Pro Protocols

These advanced protocols require a Serial Studio Pro license:

### MQTT (Pro)

**What it is:** Lightweight publish/subscribe messaging protocol designed for IoT applications.

**When to use:**
- Cloud-connected IoT devices
- Distributed sensor networks
- Remote monitoring over internet
- Multi-subscriber dashboards
- Integration with cloud services (AWS IoT, Azure IoT Hub, etc.)

**Typical applications:**
- Remote weather station dashboard
- Multi-location sensor monitoring
- Cloud data logging
- Smart home integration

**Educational Video - MQTT Protocol Explained:**

[![What is MQTT and How It Works](https://img.youtube.com/vi/EIxdz-2rhLs/0.jpg)](https://www.youtube.com/watch?v=EIxdz-2rhLs)

*Video: MQTT Protocol Tutorial - Understanding the publish/subscribe model and IoT messaging.*

**Learn more:** [MQTT Integration](MQTT-Integration)

---

### Modbus TCP/RTU (Pro)

**What it is:** Industrial communication protocol widely used in SCADA systems and PLCs.

**When to use:**
- Connecting to PLCs (Programmable Logic Controllers)
- Industrial automation systems
- Building management systems
- Reading data from Modbus-enabled equipment

**Variants:**
- **Modbus RTU:** Serial (RS-485) communication
- **Modbus TCP:** Ethernet/IP communication

**Typical applications:**
- Factory automation monitoring
- PLC data visualization
- HVAC system monitoring
- Industrial equipment diagnostics

**Educational Video - Modbus Protocol Introduction:**

[![Modbus Protocol Explained](https://img.youtube.com/vi/txi2p5_OjKU/0.jpg)](https://www.youtube.com/watch?v=txi2p5_OjKU)

*Video: Modbus Protocol Tutorial - Learn about Modbus RTU, TCP, registers, and function codes.*

**Learn more:** [Protocol-Specific Setup Guides - Modbus](Protocol-Specific-Setup-Guides#modbus-setup-guide)

---

### CAN Bus (Pro)

**What it is:** Robust vehicle bus standard designed for automotive and industrial applications.

**When to use:**
- Automotive diagnostics (OBD-II)
- Vehicle telemetry and data logging
- Industrial machinery with CAN networks
- Racing car telemetry
- Electric vehicle monitoring

**Features:**
- DBC file import for automatic signal decoding
- Standard and extended frame support
- High-speed data logging

**Typical applications:**
- OBD-II vehicle diagnostics
- Racing car telemetry
- Electric vehicle battery monitoring
- CAN bus network analysis

**Educational Video - CAN Bus Fundamentals:**

[![Understanding CAN Bus](https://img.youtube.com/vi/JZSCzRT9TTo/0.jpg)](https://www.youtube.com/watch?v=JZSCzRT9TTo)

*Video: CAN Bus Protocol Explained - Learn the fundamentals of Controller Area Network communication.*

**Learn more:** [Protocol-Specific Setup Guides - CAN Bus](Protocol-Specific-Setup-Guides#can-bus-setup-guide)

---

### Audio Input (Pro)

**What it is:** Capture and visualize audio signals from your computer's audio input (microphone, line-in).

**When to use:**
- Audio spectrum analysis
- Vibration monitoring via audio-coupled sensors
- Acoustic measurements
- Any analog signal within audio frequency range (20 Hz - 20 kHz)

**Typical applications:**
- Sound level monitoring
- Machinery vibration analysis
- Musical instrument tuning
- Frequency analysis
- Analog signal visualization

**Learn more:** [Protocol-Specific Setup Guides - Audio Input](Protocol-Specific-Setup-Guides#audio-input-setup-guide)

---

### Raw USB (Pro)

**What it is:** Direct bulk, control, and isochronous USB access via libusb. Bypasses OS serial/HID drivers to communicate directly with USB endpoints.

**When to use:**
- Custom USB firmware with bulk endpoints (STM32, TinyUSB, PIC, etc.)
- High-bandwidth sensors that exceed standard Serial/UART throughput
- Devices requiring vendor-specific control transfers
- Isochronous USB devices (fixed-rate audio or video endpoints)

**Transfer modes:**
- **Bulk Stream**: Synchronous bulk IN/OUT transfers (default, works for most devices)
- **Advanced Control**: Bulk + vendor control transfers
- **Isochronous**: Async isochronous transfers for time-sensitive streams

**Typical applications:**
- Custom data acquisition hardware
- USB logic analyzers or oscilloscopes with raw access
- High-speed industrial sensors

**Learn more:** [Data Sources - Raw USB](Data-Sources#raw-usb-configuration-pro)

---

### HID Devices (Pro)

**What it is:** Cross-platform Human Interface Device access via hidapi. Connects to gamepads, custom USB HIDs, and sensors using the HID USB class without custom drivers.

**When to use:**
- Gamepad or joystick data for robotics and simulation
- Custom USB HID firmware (Arduino HID library, STM32 USB HID)
- Sensors and measurement devices that expose an HID interface
- Any USB device requiring no custom driver installation

**Platform backends:**
- Windows: WinAPI (hid.dll)
- macOS: IOHIDManager / IOKit
- Linux: hidraw kernel interface

**Typical applications:**
- Gamepad-controlled robot dashboards
- Custom measurement devices
- Force gauges and instrumentation with HID USB class

**Learn more:** [Data Sources - HID Devices](Data-Sources#hid-devices-configuration-pro)

---

### Process I/O (Pro)

**What it is:** Spawns a child process and reads its stdout as a data source, or connects to a named pipe/FIFO from an external process.

**When to use:**
- Python, Node.js, or shell scripts that aggregate sensor data and print CSV to stdout
- Simulation programs that output telemetry (physics engines, flight simulators)
- Bridging proprietary protocols to Serial Studio via a translator program
- Testing dashboards with synthetic data generators

**Modes:**
- **Launch**: Serial Studio spawns the program; reads stdout, writes to stdin
- **Named Pipe**: Serial Studio connects to an existing named pipe or FIFO

**Typical applications:**
- Python sensor aggregation scripts
- Data generator scripts for dashboard testing
- Protocol bridge programs

**Learn more:** [Data Sources - Process I/O](Data-Sources#process-io-configuration-pro)

---

## Choosing the Right Protocol

### Quick Decision Guide

**Answer these questions to find your protocol:**

| If your situation is... | Use this protocol |
|------------------------|-------------------|
| Device already connected via USB (serial) | **Serial/UART** |
| Device has WiFi/Ethernet | **TCP/UDP Network** |
| Battery-powered wireless sensor | **Bluetooth LE** |
| Need cloud connectivity or multi-user access | **MQTT (Pro)** |
| Connecting to industrial PLCs or SCADA | **Modbus (Pro)** |
| Working with automotive CAN bus networks | **CAN Bus (Pro)** |
| Want to analyze audio or vibration signals | **Audio Input (Pro)** |
| Custom USB device with bulk/isochronous endpoints | **Raw USB (Pro)** |
| Gamepad, custom HID firmware, or HID-class sensor | **HID Devices (Pro)** |
| Script or program writing data to stdout | **Process I/O (Pro)** |

### By Device Type

| Device Type | Recommended Protocol |
|------------|---------------------|
| Microcontroller (Arduino, ESP32) | Serial/UART or TCP/UDP |
| Industrial PLC | Modbus (Pro) |
| Vehicle/CAN device | CAN Bus (Pro) |
| BLE sensor | Bluetooth LE |
| IoT cloud device | MQTT (Pro) |
| Audio/Vibration source | Audio Input (Pro) |
| Custom USB firmware (bulk endpoints) | Raw USB (Pro) |
| Gamepad, HID-class device | HID Devices (Pro) |
| Python/Node.js data script | Process I/O (Pro) |

### By Connection Method

| Connection Method | Recommended Protocol |
|------------------|---------------------|
| USB cable (serial) | Serial/UART |
| Network cable/WiFi | TCP/UDP or MQTT (Pro) |
| Wireless (BLE) | Bluetooth LE |
| RS-485/Modbus | Modbus (Pro) |
| CAN bus | CAN Bus (Pro) |
| Audio jack | Audio Input (Pro) |
| USB cable (bulk/isochronous endpoints) | Raw USB (Pro) |
| USB cable (HID class) | HID Devices (Pro) |
| Local process (stdout/pipe) | Process I/O (Pro) |

## Protocol Comparison Details

### Speed Comparison

**Fastest to Slowest (typical):**
1. CAN Bus (Pro) - Up to 1 Mbps
2. Raw USB (Pro) - USB 2.0 bulk: up to 480 Mbps theoretical; practical rates depend on firmware
3. Audio Input (Pro) - 44.1-48 kHz sample rate
4. Serial/UART - Up to 921,600 baud (common: 115,200)
5. TCP/UDP Network - Depends on network (typically 1-100 Mbps)
6. HID Devices (Pro) - Interrupt endpoint: up to 64 bytes per 1 ms interval
7. Bluetooth LE - ~1 Mbps (practical throughput lower)
8. MQTT (Pro) - Network-dependent, plus protocol overhead
9. Modbus (Pro) - Typically 9,600 - 115,200 baud (RTU) or network speed (TCP)
10. Process I/O (Pro) - Depends on the child process and local IPC speed

### Range Comparison

**Longest to Shortest:**
1. MQTT (Pro) - Global (internet-based)
2. TCP/UDP Network - Local network to internet
3. Modbus TCP (Pro) - Network-based
4. Bluetooth LE - ~10-100 meters
5. Serial/UART - Cable length (typically <5m for RS-232, longer for RS-485)
6. Modbus RTU (Pro) - Cable length (RS-485 up to 1200m)
7. CAN Bus (Pro) - Cable length (up to 500m at low speeds)
8. Audio Input (Pro) - Cable length

### Complexity Comparison

**Easiest to Most Complex:**
1. Serial/UART - Plug and play for most USB devices
2. Audio Input (Pro) - Select input device and go
3. Process I/O (Pro) - Enter a command path and run
4. HID Devices (Pro) - Select from enumerated device list
5. TCP/UDP Network - Requires IP address and port
6. Bluetooth LE - Requires device scanning and pairing
7. MQTT (Pro) - Requires broker configuration
8. Modbus (Pro) - Requires register addressing and function codes
9. Raw USB (Pro) - Requires endpoint selection and may need OS-level access setup
10. CAN Bus (Pro) - Requires bitrate config and optionally DBC files

## Common Use Cases by Industry

### Education & Learning
- **Serial/UART**: Arduino projects, beginner tutorials
- **Bluetooth LE**: Wireless sensor experiments
- **TCP/UDP**: Network programming labs

### Hobbyist/Maker
- **Serial/UART**: Arduino, Raspberry Pi projects
- **TCP/UDP**: ESP32/ESP8266 WiFi projects
- **Bluetooth LE**: Battery-powered sensors
- **MQTT (Pro)**: Home automation, IoT projects

### Professional/Industrial
- **Modbus (Pro)**: PLC monitoring, factory automation
- **CAN Bus (Pro)**: Vehicle diagnostics, industrial machinery
- **MQTT (Pro)**: Enterprise IoT deployments

### Automotive
- **CAN Bus (Pro)**: OBD-II diagnostics, race car telemetry
- **Serial/UART**: ECU development and testing

### Research & Scientific
- **Serial/UART**: Lab equipment, data acquisition
- **Audio Input (Pro)**: Acoustic analysis, vibration studies
- **TCP/UDP**: Distributed sensor networks

## Mixing Protocols

You can only use **one protocol at a time** in Serial Studio. However, you can:

- Run multiple instances of Serial Studio (one per protocol)
- Switch between protocols in the same session
- Log data from one protocol and replay it later

## Hardware Requirements

Different protocols require different hardware:

**Serial/UART:**
- USB cable (most common)
- USB-to-Serial adapter (CH340, FTDI, CP210x)
- RS-232 or RS-485 adapter (for industrial devices)

**TCP/UDP Network:**
- Ethernet cable or WiFi connection
- Device must support TCP/IP stack

**Bluetooth LE:**
- Computer with Bluetooth 4.0+ support
- BLE-enabled device

**MQTT (Pro):**
- Internet connection
- MQTT broker (self-hosted or cloud service)

**Modbus (Pro):**
- RS-485 to USB adapter (for Modbus RTU)
- Ethernet connection (for Modbus TCP)

**CAN Bus (Pro):**
- CAN bus adapter (PEAK PCAN-USB, Kvaser, CANable, etc.)
- Proper termination resistors (120Ω)

**Audio Input (Pro):**
- Audio input device (microphone, line-in, audio interface)
- Appropriate adapter for your sensor

**Raw USB (Pro):**
- USB device with bulk or isochronous endpoints
- On Linux: `udev` rules or root access for libusb device access
- On macOS: kernel driver detachment may be required for some devices

**HID Devices (Pro):**
- USB HID-class device (gamepad, custom HID firmware, sensor)
- On Linux: `udev` rules for `hidraw` access (no root required with proper rules)
- On Windows/macOS: most HID devices work without additional drivers

**Process I/O (Pro):**
- A program or script that writes data to stdout (or a named pipe/FIFO)
- No special hardware required

## Troubleshooting Connection Issues

If you're having trouble connecting:

1. **Verify protocol selection** - Make sure you've selected the correct protocol in Serial Studio
2. **Check hardware** - Verify cables, adapters, and connections
3. **Check device settings** - Ensure baud rate, IP address, or other settings match your device
4. **Review permissions** - Some protocols require system permissions (Linux serial ports, audio access, etc.)
5. **Consult troubleshooting guide** - [Troubleshooting Guide](Troubleshooting-Guide)

## See Also

- [Data Sources](Data-Sources) - Detailed configuration for each protocol
- [Protocol-Specific Setup Guides](Protocol-Specific-Setup-Guides) - Step-by-step setup for advanced protocols
- [Getting Started](Getting-Started) - First-time setup tutorial
- [Troubleshooting Guide](Troubleshooting-Guide) - Solutions to common problems
- [Pro vs Free Features](Pro-vs-Free-Features) - Compare free and Pro protocol features

---

**Need help choosing?** Ask on the [GitHub Discussions](https://github.com/Serial-Studio/Serial-Studio/discussions) or consult the [DeepWiki](https://deepwiki.com/Serial-Studio/Serial-Studio) for AI-powered assistance.
