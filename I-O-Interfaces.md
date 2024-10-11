# Introduction

Serial Studio supports multiple data input methods, allowing you to receive and visualize data from different sources. This page explains how to configure each data source: **Serial Port**, **Network Socket (TCP/UDP)**, and **Bluetooth Low Energy (BLE)**.

## **Serial Port Configuration**

The **Serial Port** interface allows you to receive data from devices connected via a physical serial connection (e.g., Arduino, ESP32).

### Parameters:

- **COM Port**: The communication port your device is connected to (e.g., COM3 on Windows, /dev/ttyUSB0 on Linux).
- **Baud Rate**: The communication speed between your device and Serial Studio. This must match the baud rate set on the device (common baud rates: 9600, 115200).
- **Data Bits**: Number of data bits per frame (common values: 8).
- **Parity**: Error-checking bit used in data transmission. Options are:
  - **None**: No parity checking.
  - **Even**: Ensures even parity.
  - **Odd**: Ensures odd parity.
- **Stop Bits**: Defines the number of bits used to signal the end of a frame (common values: 1 or 2).
- **Flow Control**: Controls the flow of data to prevent buffer overflows. Options are:
  - **None**: No flow control.
  - **Hardware (RTS/CTS)**: Hardware-based flow control.
  - **Software (XON/XOFF)**: Software-based flow control.
- **Send DTR Signal**: Enables the Data Terminal Ready (DTR) signal, which can be used to reset certain devices (e.g., some microcontrollers).
- **Auto-reconnect**: Automatically reconnects to the serial port if the connection is lost.

### Step-by-Step Guide:

1. **Select the COM Port**: Choose the serial port to which your device is connected.
2. **Set the Baud Rate**: Make sure it matches the baud rate set on your device.
3. **Configure Data Bits, Parity, Stop Bits, and Flow Control**: Set these according to your device's requirements.
4. **Enable DTR Signal (if needed)**: Some devices (e.g., Arduinos) may require this signal to reset or establish communication.
5. **Enable Auto-reconnect**: If you want Serial Studio to automatically reconnect when the device is disconnected.
6. **Click "Connect"**: Start receiving data from the connected device.

## **Network Socket Configuration**

The **Network Socket** interface allows you to receive data over the network via TCP or UDP sockets. This method is useful for remote data collection from devices connected to a network.

### Parameters:

- **Socket Type**: Choose between:
  - **TCP**: Reliable, connection-oriented protocol.
  - **UDP**: Unreliable, connectionless protocol that offers faster transmission.
- **Address**: The IP address of the remote device.
- **Port**: The port number through which data is sent or received.

#### Additional UDP-Specific Parameters:

- **Local Port**: The port on your local machine that listens for incoming data.
- **Remote Port**: The port on the remote device from which data is being sent.
- **Multicast**: Enable this option if you are using UDP multicast to receive data from multiple devices.
- **Ignore Data Delimiters**: If enabled, Serial Studio will ignore start and end delimiters when parsing UDP data. This is useful when receiving continuous or unstructured data.

### Step-by-Step Guide for TCP:

1. **Select TCP as the Socket Type**.
2. **Enter the Address and Port**: Input the IP address and port of the device or server you wish to connect to.
3. **Click "Connect"**: Serial Studio will establish a TCP connection and start receiving data.

### Step-by-Step Guide for UDP:

1. **Select UDP as the Socket Type**.
2. **Enter the Local and Remote Ports**:
   - **Local Port**: The port on your machine that listens for data.
   - **Remote Port**: The port from which the remote device sends data.
3. **Configure UDP Options**:
   - **Enable Multicast**: If using multicast, check this option.
   - **Ignore Data Delimiters**: Check this option if the incoming UDP data does not have start/end delimiters.
4. **Click "Connect"**: Serial Studio will listen for incoming data on the specified ports.

## **Bluetooth Low Energy (BLE) Configuration**

The **BLE** interface allows you to receive data from Bluetooth Low Energy devices, such as sensors or microcontrollers equipped with BLE communication capabilities.

### Parameters:

- **Device Selection**: First, scan and select the BLE device you wish to connect to.
- **Services**: After connecting to the device, Serial Studio will display the available services that the device supports. Choose the service from which you want to start receiving data.

### Step-by-Step Guide:

1. **Scan for Devices**: In the BLE setup panel, click the "Scan" button to search for nearby BLE devices.
2. **Select the Device**: Choose the BLE device from the list of detected devices.
3. **Click "Connect"**: Establish the BLE connection.
4. **Choose a Service**: Once connected, Serial Studio will list the available services on the device. Select the service that corresponds to the data you wish to receive.
5. **Start Receiving Data**: Serial Studio will now receive and visualize data from the BLE device.

### Common Data Source Troubleshooting

If you're having trouble receiving data from your device, here are some troubleshooting tips:

- **Serial Port**: Ensure the correct COM port is selected, and the baud rate matches the device's configuration.
- **Network Socket**: Verify that your network settings (IP address, ports) are correct and that no firewall or network issues are blocking the connection.
- **BLE**: Ensure your BLE device is powered on and within range, and check that it's broadcasting the correct services.