**Serial Studio** is an open-core, multi-platform data visualization tool designed for embedded engineers, students, hackers, and educators. It allows you to visualize, analyze, and represent data from your projects and devices without the need for custom-built, project-specific software. Whether you are working on a CanSat competition, a data acquisition project, or simply experimenting with sensors, Serial Studio adapts to a wide range of use cases.

<img src="https://github.com/user-attachments/assets/30d43383-95d7-4416-b816-0dd3367f2fcb" />

## Why Serial Studio?

Serial Studio was born out of a need to create a flexible and reusable Ground Station Software for multiple embedded projects. Instead of building new software for each project, the goal was to provide an adaptable tool that lets users define how incoming data is processed and displayed. Today, Serial Studio supports data retrieval from hardware serial ports, MQTT, Bluetooth Low Energy (BLE), and network sockets (TCP/UDP), making it suitable for a variety of embedded systems projects.

## Key Features

**Core Features (Free & Pro):**
- **Cross-platform:** Runs on Windows, macOS, and Linux (including Raspberry Pi ARM64)
- **Real-time Visualization:** 60 FPS dashboards with sub-50ms latency
- **Multiple Data Sources:** Serial/UART, TCP/UDP, Bluetooth LE
- **15+ Widget Types:** Plots, gauges, GPS maps, accelerometer, gyroscope, FFT, and more
- **Visual Project Editor:** Build dashboards without coding
- **Custom JavaScript Parsing:** Handle any data format
- **CSV Export & Playback:** Save and replay sessions
- **No Programming Required:** Quick Plot mode for instant visualization

**Pro Features:**
- **Advanced Protocols:** MQTT, Modbus RTU/TCP, CAN Bus (with DBC import), Audio Input, Raw USB (bulk/isochronous via libusb), HID Devices (gamepads and custom HIDs via hidapi), Process I/O (child process stdout)
- **Pro Widgets:** 3D Plot, XY Plot, and **Image View** (live JPEG/PNG/BMP/WebP camera feed alongside telemetry)
- **Binary Direct Mode:** High-performance binary protocol parsing
- **MDF4 Support:** Export and playback MDF4 files for automotive applications
- **AI Integration (MCP):** Connect AI models (Claude, ChatGPT) via the Model Context Protocol for automated analysis and control
- **Commercial Use:** Full rights for business and enterprise

[Compare Free vs Pro Features](Pro-vs-Free-Features)

## Getting Started

Ready to start visualizing your data? [Click here](Getting-Started) for step-by-step instructions on installing Serial Studio and connecting your device.

## Quick Start Paths

Choose your learning path based on your experience and needs:

**New to Serial Studio?**
1. [Installation Guide](Getting-Started#installation) - Download and install
2. [Quick Plot Tutorial](Getting-Started#connecting-a-device-quick-plot-mode) - Connect your first device
3. [Operation Modes](Operation-Modes) - Learn the three ways to use Serial Studio

**Building Custom Dashboards?**
1. [Project Editor](Project-Editor) - Visual dashboard builder
2. [Widget Reference](Widget-Reference) - All available visualization widgets
3. [Data Flow Explained](Data-Flow-in-Serial-Studio) - Understand how data moves through Serial Studio

**Working with Custom Data Formats?**
1. [Data Flow](Data-Flow-in-Serial-Studio) - How parsing works
2. [JavaScript API Reference](JavaScript-API-Reference) - Complete parser function documentation
3. [Communication Protocols](Communication-Protocols) - Choosing the right protocol

**Using Advanced Protocols?** (Pro)
1. [Protocol-Specific Setup Guides](Protocol-Specific-Setup-Guides) - MQTT, Modbus, CAN Bus, Audio, Raw USB, HID, Process I/O
2. [Pro vs Free Features](Pro-vs-Free-Features) - What's included in Pro
3. [API Reference](API-Reference) - Automate Serial Studio or connect AI via MCP

**Having Issues?**
- [Troubleshooting Guide](Troubleshooting-Guide) - Common problems and solutions
- [DeepWiki](DeepWiki-Reference) - AI-powered answers to your questions

## Documentation

### Core Documentation
- **[Getting Started](Getting-Started)** - Installation and first connection
- **[Operation Modes](Operation-Modes)** - Quick Plot, Project Files, Device-Defined
- **[Data Sources](Data-Sources)** - Configure Serial, Network, BLE connections
- **[Communication Protocols](Communication-Protocols)** - Protocol overview and comparison
- **[Data Flow](Data-Flow-in-Serial-Studio)** - How Serial Studio processes data

### Building Dashboards
- **[Project Editor](Project-Editor)** - Create custom dashboards
- **[Widget Reference](Widget-Reference)** - All 15+ widgets explained
- **[JavaScript API Reference](JavaScript-API-Reference)** - Custom parser documentation

### Advanced Features
- **[CSV Import & Export](CSV-Import-&-Export)** - Save and replay data
- **[MQTT Integration (Pro)](MQTT-Integration)** - IoT cloud connectivity
- **[Protocol Setup Guides (Pro)](Protocol-Specific-Setup-Guides)** - Modbus, CAN Bus, Audio
- **[API Server](API-Reference)** - Automation & Integration of Serial Studio with custom tools & software

### Support & Resources
- **[Troubleshooting Guide](Troubleshooting-Guide)** - Solutions to common problems
- **[Pro vs Free Features](Pro-vs-Free-Features)** - Feature comparison
- **[License Agreement](License-Agreement)** - Terms and licensing
- **[Examples](https://github.com/Serial-Studio/Serial-Studio/tree/master/examples)** - Real-world projects

## Community & Support

- **[GitHub Repository](https://github.com/Serial-Studio/Serial-Studio)** - Source code and releases
- **[GitHub Discussions](https://github.com/Serial-Studio/Serial-Studio/discussions)** - Ask questions, share projects
- **[GitHub Issues](https://github.com/Serial-Studio/Serial-Studio/issues)** - Report bugs and request features
- **[DeepWiki](https://deepwiki.com/Serial-Studio/Serial-Studio)** - AI-powered documentation search
- **Email Support** - alex@serial-studio.com (Pro license holders)