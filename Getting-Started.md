## Installation

You can download and install the latest version of Serial Studio for your platform from the [releases page](https://github.com/Serial-Studio/Serial-Studio/releases/latest). Below are specific instructions for each platform:

## Windows
1. Download the installer file.
2. Double-click the installer to begin the installation.

**⚠️ Unknown Developer Warning**

Windows may show a warning about an "unknown developer" since the installer is not digitally signed. You can safely ignore this warning:
- Click **More Info** on the warning dialog.
- Then click **Run Anyway** to proceed with the installation.

### Microsoft Visual C++ Redistributable 

On a fresh Windows installation, Serial Studio may fail to run and display an error message similar to the one below:

<img width="457" alt="Screenshot 2025-01-30 at 4 20 29 p m" src="https://github.com/user-attachments/assets/18abbd70-9337-4e82-b8ab-0bb5903a66c7" />

To resolve this issue, you will need to install the Microsoft Visual C++ Redistributable (64-bit) from the following link: [https://aka.ms/vs/17/release/vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe). 

For more information about this dependency, you can refer to the official documentation [here](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170).

## macOS

1. Download the DMG file.
2. Open the DMG and drag Serial Studio into the "Applications" folder.

Alternatively, install via Homebrew (community-maintained):

```bash
brew install --cask serial-studio
```

**Note:** The Homebrew cask is not officially developed or tested by the Serial Studio team — use the DMG for guaranteed compatibility.

## GNU/Linux

For GNU/Linux users, there are multiple ways to install and run the application:

### 1. AppImage

Download the AppImage file and ensure it has the correct executable permissions before running:

```bash
chmod +x SerialStudio-Pro-3.2.4-Linux-x64.AppImage
./SerialStudio-Pro-3.2.4-Linux-x64.AppImage
```

*Note:* You may need to install libfuse2 for the AppImage to work. On Debian/Ubuntu-based systems, you can install it using:

```bash
sudo apt update
sudo apt install libfuse2
```

You can integrate the Serial Studio *AppImage* into your system more easily using [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher/).

### 2. Flatpak (via Flathub)

Serial Studio is also available on [Flathub](https://flathub.org/apps/com.serial_studio.Serial-Studio):

```bash
flatpak install flathub com.serial_studio.Serial-Studio
```

This version receives regular updates and may offer better compatibility on some desktop environments. Note that minor graphical glitches may occur under Wayland (e.g., missing window shadows).

### 3. Raspberry Pi / ARM64

An ARM64 AppImage is available for Raspberry Pi and similar single-board computers. Requirements:

- A **64-bit Linux OS** equivalent to or newer than **Ubuntu 24.04** (`glibc 2.38` required)
- `libfuse2` installed
- GPU acceleration available (the UI depends on it; performance varies by hardware and GPU driver quality)

Download the ARM64 AppImage from the [releases page](https://github.com/Serial-Studio/Serial-Studio/releases/latest) and run it the same way as the x64 AppImage.

### 4. DEB/RPM Packages

DEB and RPM packages are available on the releases page as an alternative install method. The AppImage or Flatpak is recommended for most users as it requires no system-level installation.

For Debian-based distributions (e.g., Debian, Ubuntu, Linux Mint):

```bash
sudo dpkg -i SerialStudio-Pro-3.2.4-Linux-x64.deb
```

For RPM-based distributions (e.g., Fedora, RHEL, OpenSUSE):

```bash
sudo rpm -i SerialStudio-Pro-3.2.4-Linux-x64.rpm
```

⚠️ If you are not able to connect to serial port devices, you might need to run:

```bash
sudo usermod -a -G <your-username> dialout
```

## Connecting a Device (Quick Plot Mode)

In this section, I'll guide you through connecting your device to Serial Studio using **Quick Plot Mode**. We'll use an Arduino as an example to send analog readings from its ADC ports to Serial Studio for real-time plotting.

## Step 1: Uploading Arduino Code

To send analog readings to Serial Studio, we’ll upload a simple Arduino sketch that reads the analog input values and transmits them over the serial port.

Here's a basic sketch:

```cpp
void setup() {
  // Initialize serial communication at 115200 baud
  Serial.begin(115200); 

  // Initialize analog pins
  pinMode(A0, INPUT);
  pinMode(A1, INPUT);
  pinMode(A2, INPUT);
  pinMode(A3, INPUT);
  pinMode(A4, INPUT);
  pinMode(A5, INPUT);
}

void loop() {
  // Read analog values from all ADC ports (A0 to A5 on most Arduinos)
  int adc0 = analogRead(A0);
  int adc1 = analogRead(A1);
  int adc2 = analogRead(A2);
  int adc3 = analogRead(A3);
  int adc4 = analogRead(A4);
  int adc5 = analogRead(A5);

  // Send the values as a comma-separated string
  Serial.print(adc0);
  Serial.print(",");
  Serial.print(adc1);
  Serial.print(",");
  Serial.print(adc2);
  Serial.print(",");
  Serial.print(adc3);
  Serial.print(",");
  Serial.print(adc4);
  Serial.print(",");
  Serial.print(adc5);
  Serial.print("\n");

  // Small delay between readings
  delay(20);
}
```

1. **Upload the code** to your Arduino board using the Arduino IDE.

<img width="944" alt="Uploading code in Arduino IDE" src="https://github.com/user-attachments/assets/40d15c59-8510-452a-b057-a4b2c841657c">

2. Once the code is uploaded, your Arduino will start sending readings over the serial port.

## Step 2: Setting up Serial Studio

1. **Open Serial Studio** after installation.
2. On the **Setup** panel (visible on the right side), select **Serial** as the data source from the dropdown menu, and ensure that the operation mode is set to **Quick Plot**.
  
<img width="1185" alt="Serial I/O interface selection" src="https://github.com/user-attachments/assets/ab5039b5-64da-4bfa-8de4-cb39b88deee9">

3. The **Serial Options** panel will appear, where you can configure the following:
   - **Port**: Select the serial port where your Arduino is connected.
   - **Baud Rate**: Set the baud rate to `115200` (to match the speed in the Arduino sketch above).

<img width="1185" alt="Serial port settings" src="https://github.com/user-attachments/assets/e430800f-bea7-431c-93db-907d1d49acfb">

4. Click the **Connect** button in the toolbar at the top. Once connected, the console panel will show incoming data, and when data is correctly parsed, Serial Studio will automatically switch to the **Dashboard View**, where the data will be visualized.

<img width="1185" alt="Connect Button" src="https://github.com/user-attachments/assets/29d99058-8452-40a1-844b-5f8d449e6057">

## Step 3: Viewing Data in Serial Studio

1. After connecting Serial Studio to the serial port, the data stream from your Arduino will appear in the **Console Panel**. The values will be automatically parsed by Serial Studio in **Quick Plot Mode**, which switches to the **Dashboard View** automatically once the data is parsed.

<img width="1185" alt="Console showing data stream from Arduino" src="https://github.com/user-attachments/assets/09fa5c02-e26a-423c-b563-fa7f246920f0">

2. In the **Dashboard View**, you will see real-time plots of your data. By default, each analog input (A0–A5) will be represented as a separate plot on the dashboard.

<img width="1163" alt="Dashboard displaying data stream from Arduino" src="https://github.com/user-attachments/assets/82192ccd-6b70-4593-a951-66de4ac36236">

3. On the **Widgets Setup** sidebar (left side of the screen), you can toggle the visibility of individual plots & widgets.

<img width="1163" alt="Widgets Setup" src="https://github.com/user-attachments/assets/f581b45c-3832-4007-bb9d-8b3b89aac9f1">


## Common First-Time Issues

**Port not showing in dropdown?**
- **Windows**: Check Device Manager for your device. You may need to install drivers ([CH340](http://www.wch-ic.com/downloads/CH341SER_EXE.html), [FTDI](https://ftdichip.com/drivers/vcp-drivers/), or [CP210x](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers))
- **Linux**: Add your user to the `dialout` group: `sudo usermod -a -G dialout $USER` then log out and back in
- **macOS**: Try a different USB port or check System Preferences → Security & Privacy

**No data appearing in console?**
- Verify the baud rate matches your device (115200 in this example)
- Check that your Arduino code is actually sending data (re-upload if needed)
- Try disconnecting and reconnecting
- Close Arduino IDE Serial Monitor if it's open

**Dashboard not switching automatically?**
- Ensure data format is comma-separated values with newline delimiter
- Check the Console panel to see if data is being received
- Try manually selecting a dataset to trigger dashboard view

**Need more help?** Check the [Troubleshooting Guide](Troubleshooting-Guide) for detailed solutions.

---

### What's Next?

Congratulations on connecting your first device! Now that you've visualized data with Quick Plot mode, here are the recommended next steps:

### Learn the Basics
1. **[Operation Modes](Operation-Modes)** - Understand Quick Plot, Project Files, and Device-Defined modes to choose the best approach for your project
2. **[Data Sources](Data-Sources)** - Learn about other connection types: Network (TCP/UDP), Bluetooth LE, and advanced protocols
3. **[Communication Protocols](Communication-Protocols)** - Compare all supported protocols and choose the right one

### Build Custom Dashboards
1. **[Project Editor](Project-Editor)** - Create custom dashboards with specific widgets (gauges, bars, GPS maps, etc.)
2. **[Widget Reference](Widget-Reference)** - Explore all 15+ widget types and choose the best visualization for your data
3. **[Data Flow Explained](Data-Flow-in-Serial-Studio)** - Understand how Serial Studio processes data

### Work with Custom Data Formats
1. **[Data Flow](Data-Flow-in-Serial-Studio)** - Learn about frame parsing and data conversion
2. **[JavaScript API Reference](JavaScript-API-Reference)** - Write custom parsers for binary or complex data formats

### Advanced Features
1. **[CSV Import & Export](CSV-Import-&-Export)** - Save your sessions and replay them later for analysis
2. **[Protocol Setup Guides (Pro)](Protocol-Specific-Setup-Guides)** - Set up MQTT, Modbus, CAN Bus, Audio input, Raw USB, HID, or Process I/O
3. **[Pro vs Free Features](Pro-vs-Free-Features)** - Learn about advanced features available in Serial Studio Pro
4. **[API Reference](API-Reference)** - Automate Serial Studio from scripts, or connect AI models via MCP

### Get Inspired
- **[Examples Repository](https://github.com/Serial-Studio/Serial-Studio/tree/master/examples)** - Browse real-world projects including GPS trackers, IMU visualizers, and more

### Need Help?
- **[Troubleshooting Guide](Troubleshooting-Guide)** - Common issues and solutions
- **[GitHub Discussions](https://github.com/Serial-Studio/Serial-Studio/discussions)** - Ask the community
- **[DeepWiki](https://deepwiki.com/Serial-Studio/Serial-Studio)** - AI-powered documentation search

**Happy visualizing!** 📊