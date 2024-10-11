# Installation

You can download and install the latest version of Serial Studio for your platform from the [releases page](https://github.com/Serial-Studio/Serial-Studio/releases/latest). Below are specific instructions for each platform:

## Windows
1. Download the installer file.
2. Double-click the installer to begin the installation.

**⚠️ Unknown Developer Warning**

Windows may show a warning about an "unknown developer" since the installer is not digitally signed. You can safely ignore this warning:
- Click **More Info** on the warning dialog.
- Then click **Run Anyway** to proceed with the installation.

## macOS

1. Download the DMG file.
2. Open the DMG and drag Serial Studio into the "Applications" folder.

## GNU/Linux

1. Download the AppImage file.
2. Make the AppImage executable by running the following command in a terminal:
   ```bash
   chmod +x SerialStudio-2.1.0-Linux.AppImage
   ```
3. Run the AppImage:
   ```bash
   ./SerialStudio-2.1.0-Linux.AppImage
   ```
   Optionally, you can integrate Serial Studio into your system using [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher/).

For Linux users, if you need access to serial ports, you might need to run:
```bash
sudo usermod -a -G <your-username> dialout
```

# Connecting a Device (Quick Plot Mode)

In this section, I’ll guide you through connecting your device to Serial Studio using **Quick Plot Mode**. We’ll use an Arduino as an example to send analog readings from its ADC ports to Serial Studio for real-time plotting.

## Step 1: Uploading Arduino Code

To send analog readings to Serial Studio, we’ll upload a simple Arduino sketch that reads the analog input values and transmits them over the serial port.

Here's a basic sketch:

```cpp
void setup() {
  // Initialize serial communication at 115200 baud
  Serial.begin(115200); 
}

void loop() {
  // Read analog values from all ADC ports (A0 to A5 on most Arduinos)
  int sensorValue1 = analogRead(A0);
  int sensorValue2 = analogRead(A1);
  int sensorValue3 = analogRead(A2);
  int sensorValue4 = analogRead(A3);
  int sensorValue5 = analogRead(A4);
  int sensorValue6 = analogRead(A5);

  // Send the values as a comma-separated string
  Serial.print(sensorValue1);
  Serial.print(",");
  Serial.print(sensorValue2);
  Serial.print(",");
  Serial.print(sensorValue3);
  Serial.print(",");
  Serial.print(sensorValue4);
  Serial.print(",");
  Serial.print(sensorValue5);
  Serial.print("\n");

  // Small delay between readings
  delay(20);
}
```

1. **Upload the code** to your Arduino board using the Arduino IDE.
   
<img width="944" alt="Uploading code in Arduino IDE" src="https://github.com/user-attachments/assets/1f4a211c-5c62-4075-92a1-a94f9926b504">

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

<img width="1185" alt="Console showing data stream from Arduino" src="https://github.com/user-attachments/assets/109e7631-b960-4474-b951-58bda0d3b357">

2. In the **Dashboard View**, you will see real-time plots of your data. By default, each analog input (A0–A5) will be represented as a separate plot on the dashboard.

<img width="1185" alt="Dashboard displaying data stream from Arduino" src="https://github.com/user-attachments/assets/80db40fb-f80b-49fc-8bf9-acfd79a3a3f3">

3. On the **Widgets Setup** sidebar (left side of the screen), you can toggle the visibility of individual plots & widgets.

<img width="1185" alt="Screenshot 2024-10-10 at 11 32 50 p m" src="https://github.com/user-attachments/assets/e65014e8-f466-432a-8695-10c05b21ea6b">

Sure! Here's the revised **Summary** section with the added links to further explain the operation modes and guide users to the project editor for more advanced configurations:

## Summary

In this simple tutorial, we connected an Arduino to Serial Studio using **Quick Plot Mode**, which automatically generated a real-time dashboard of the analog sensor readings. With this mode, you can quickly visualize sensor data from any device that outputs comma-separated values over serial communication.

- Want to learn more about the different **Operation Modes**? [Click here](#operation-modes) to explore how to use JSON-based dashboards or project files for more flexibility.
- Ready to create more complex dashboards or use widgets like bars, levels, and gauges? [Click here](#project-editor) to get started with the **Project Editor**.