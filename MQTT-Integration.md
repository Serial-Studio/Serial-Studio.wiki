# Introduction

**MQTT (Message Queuing Telemetry Transport)** is a lightweight messaging protocol commonly used in IoT (Internet of Things) applications. It enables devices to communicate with each other by sending messages through a central broker. In Serial Studio, MQTT integration allows you to publish or subscribe to **frame data** over the internet, enabling real-time data visualization from anywhere.

## What is MQTT?

**MQTT** is a publish/subscribe messaging protocol designed for devices with limited resources and unreliable network connections. The protocol works through a central server known as an **MQTT broker**, which handles message delivery between clients.

### How MQTT Works:

- **Broker**: The server that manages message transmission between clients.
- **Clients**: Devices or applications that either publish messages to the broker or subscribe to topics to receive messages.
- **Topics**: Channels through which messages are organized. Clients publish messages to a specific topic, and other clients that are subscribed to that topic receive the message.

### Example Scenario:
1. **Device A** publishes sensor data (e.g., temperature readings) to the topic `sensors/temperature` on the broker.
2. **Device B** subscribes to the topic `sensors/temperature` and receives the data published by **Device A**.
3. **Serial Studio** can either **publish** frame data (data inside the start/end delimiters) to an MQTT broker or **subscribe** to a topic to visualize incoming frame data.

![mqtt-overview](https://github.com/user-attachments/assets/3022e5a1-3873-489d-845b-43effd688c65)

## MQTT Integration in Serial Studio

Serial Studio allows you to:
- **Publish** incoming frame data (data inside the start and end delimiters) to an MQTT broker.
- **Subscribe** to MQTT topics to receive frame data and visualize it on the dashboard.

### Opening the MQTT Dialog

To configure MQTT in Serial Studio, click the **MQTT** button on the toolbar.

<img width="1185" alt="MQTT Toolbar" src="https://github.com/user-attachments/assets/a9d36869-0679-466d-ba78-58a76589b322">

This will open the **MQTT Configuration Dialog**, where you can configure MQTT settings, including broker details, topics, and frame data publishing/subscribing.

## Configuring MQTT in Serial Studio

Once the **MQTT Dialog** is open, you will be able to configure the following settings:

### Broker Settings

- **Broker Address**: The IP address or hostname of the MQTT broker.
- **Port**: The port number of the broker (default MQTT port is **1883**).
- **Client ID**: A unique identifier for this client on the broker. This helps the broker identify the client.
- **Username/Password**: Optional fields if your broker requires authentication.

### Publishing Frame Data

If you want to publish frame data from Serial Studio to the MQTT broker:
- **Publish Topic**: The topic where Serial Studio will send the frame data (e.g., `sensors/data`).

The frame data that Serial Studio sends is the raw data inside the start and end delimiters.

_**Example**: If the incoming frame is `/*1023,512,850*/`, Serial Studio will publish `1023,512,850` to the MQTT topic._

### Subscribing to Topics

To receive frame data from an MQTT broker:
- **Subscribe Topic**: Enter the topic to subscribe to (e.g., `sensors/temperature`).

Serial Studio expects the incoming message to be in the same format as the frame data (the data inside the start and end delimiters).

_**Example**: If Serial Studio is expecting frame data in the format `1023,512,850`, then this is the format that should be published to the MQTT topic._

### Example Configuration:

For a simple configuration where you publish frame data:
1. **Broker Address**: `mqtt.example.com`
2. **Port**: `1883`
3. **Publish Topic**: `sensors/temperature`
4. **Client ID**: `SerialStudioClient`
5. **Click "Connect"** to start sending frame data to the MQTT broker.

<img width="682" alt="MQTT Setup" src="https://github.com/user-attachments/assets/7578fd9e-8aab-4753-bd23-9429c22dac24">

## MQTT Data Visualization

When Serial Studio subscribes to an MQTT topic, it expects the incoming data to be the **frame data** (the data within the delimiters but without the start and end delimiters). The data is parsed and visualized in real-time using the dashboard, just like with other data sources (Serial, BLE, Network Socket).

## Summary of Features

- **Publish**: Send frame data (inside the delimiters) from Serial Studio to an MQTT broker, which can then be received by other devices.
- **Subscribe**: Receive and visualize frame data from remote devices by subscribing to MQTT topics.
- **Real-time Visualization**: Data received through MQTT can be displayed in real-time on Serial Studio’s dashboard.

### Common Issues and Troubleshooting

**Connection Issues:**
- ✓ Verify broker address and port are correct
- ✓ Check broker is running and accessible (try `ping broker-address`)
- ✓ Verify username/password if authentication is required
- ✓ Check firewall settings (allow outgoing connections on broker port)
- ✓ Ensure internet connection is active

**No Data Received:**
- ✓ Confirm you're subscribed to the correct topic
- ✓ Check topic name exactly matches (topics are case-sensitive)
- ✓ Verify broker has active publishers on that topic (use MQTT client like MQTT Explorer to test)
- ✓ Check data format matches expected frame format
- ✓ Review console output for parsing errors

**Connection Drops:**
- ✓ Check network stability
- ✓ Increase keep-alive interval in broker settings
- ✓ Verify broker isn't limiting connections

**Incorrect Data Format:**
- ✓ Ensure published data is formatted as frame data (without delimiters)
- ✓ Data should match what your parser function expects
- ✓ Use console output to verify incoming data format

**Pro Feature Notice:**
⚠️ MQTT integration requires a Serial Studio Pro license. [Learn more about Pro features](Pro-vs-Free-Features)

---

## See Also

**Setup and Configuration:**
- **[Protocol-Specific Setup Guides](Protocol-Specific-Setup-Guides#mqtt-integration-pro)** - Detailed MQTT setup
- **[Communication Protocols](Communication-Protocols)** - Protocol comparison
- **[Data Sources](Data-Sources)** - General connection configuration

**Understanding MQTT:**
- **[MQTT.org](https://mqtt.org)** - Official MQTT specification
- **[HiveMQ MQTT Essentials](https://www.hivemq.com/mqtt-essentials/)** - MQTT tutorial
- **[Mosquitto](https://mosquitto.org/)** - Popular open-source broker

**Building Dashboards:**
- **[Operation Modes](Operation-Modes)** - Quick Plot vs Project File modes
- **[Project Editor](Project-Editor)** - Create custom dashboards
- **[Data Flow](Data-Flow-in-Serial-Studio)** - How data is processed

**Examples:**
- **[LTE Modem Example](https://github.com/Serial-Studio/Serial-Studio/tree/master/examples/LTE%20modem)** - MQTT usage example

**Need Help?**
- **[Troubleshooting Guide](Troubleshooting-Guide)** - General troubleshooting
- **[Pro Features](Pro-vs-Free-Features)** - Learn about Pro license
- **Email Support**: alex@serial-studio.com (Pro license holders)