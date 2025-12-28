# Introduction

Serial Studio allows you to export and import data in **CSV (Comma-Separated Values)** format, making it easy to store and replay sensor data. This feature is useful for reviewing historical data, analyzing trends, or simply testing dashboards with recorded data.

## Enabling CSV Export

CSV export can be enabled directly from the **Setup Panel** in the main window of Serial Studio. When enabled, Serial Studio automatically saves incoming data to a CSV file during a live session.

### Steps to Enable CSV Export:
1. **Open the Setup Panel**: From the main window, go to the **Setup** panel where you configure your data source (Serial, BLE, Network Socket).
2. **Enable CSV Export**: Look for the **CSV Export** toggle and enable it.

<img width="1185" alt="CSV Export" src="https://github.com/user-attachments/assets/7c82a084-52d5-4335-8120-76bf61e9a716">

Once CSV export is enabled, Serial Studio will automatically start saving all incoming data to a CSV file in a designated folder.

## Where CSV Files Are Stored

When CSV export is enabled, the CSV files are saved in the **Documents** directory of the user’s system under a folder named **Serial Studio**. Serial Studio creates a structured folder hierarchy to organize the files by project, year, month, and day.

### File Structure:

- **Documents/Serial Studio/CSV/[Project Name]/[Year]/[Month]/[Day]/**  
  Inside this folder, the files are named based on the exact time they were created, in the following format:

- **[Time].csv** (e.g., `15-30-05.csv` for a file created at 3:30:05 PM).

This hierarchy makes it easy to navigate through saved files for specific projects or time periods.

<img width="941" alt="Hierarchy" src="https://github.com/user-attachments/assets/6e5d5a08-e0f0-4191-a915-28bd6fbca5f9">

## CSV Player

The **CSV Player** allows you to replay data from saved CSV files, generating a dashboard based on the recorded data. This feature is useful for reviewing data at different points in time, testing your dashboard setup, or demonstrating your project without needing live sensor input.

### Accessing the CSV Player

The **CSV Player** is available on the **toolbar** of the main window. To use it:
1. **Click on the CSV Player button**: Located on the main toolbar.
2. **Select a CSV file**: A file dialog will appear, prompting you to select the CSV file you want to replay. Navigate to the appropriate folder and choose a CSV file.

<img width="1185" alt="Screenshot" src="https://github.com/user-attachments/assets/681d9d62-9941-4003-9560-c84399b9c962">

### CSV Player Interface

Once a valid CSV file is selected, a player window will appear with the following controls:
- **Slider**: Represents the current position within the CSV file (like a media player). You can drag it to move to different points in the recorded data.
- **One Frame Back**: Moves back one frame (row) in the CSV file.
- **Play/Pause**: Starts or pauses the replay of the data.
- **One Frame Forward**: Moves forward one frame in the CSV file.

<img width="400" alt="CSV Player" src="https://github.com/user-attachments/assets/c64e815b-2f0a-437c-98a9-448052abf029">


### How the CSV Player Works

- The CSV Player will use the **project file** (if applicable) to generate the dashboard and replay the data frame by frame, based on the recorded values in the CSV file.
- The slider allows you to navigate through the frames (rows) in the CSV, and the play/pause buttons control playback.
- **Quick Plot Mode** and **Project File Mode**: The CSV Player works with both operation modes. In **Quick Plot Mode**, it will generate a plot based on the comma-separated values from the CSV. In **Project File Mode**, it will use the project file to correctly map and display each dataset.

<img width="1169" alt="CSV Player" src="https://github.com/user-attachments/assets/7cef1e7f-9960-461d-abb9-ac000bf3027e">

### Summary of Features:
- **CSV Export**: Automatically saves incoming data in CSV format when enabled.
- **File Organization**: CSV files are stored in a structured folder system based on project name, year, month, and day.
- **CSV Player**: Replays CSV files like a media player, allowing you to review historical data frame by frame with a customizable dashboard.

---

## MDF4 Export and Playback (Pro)

Serial Studio Pro can also export and playback MDF4 (Measurement Data Format) files, which are industry-standard binary files commonly used in automotive and industrial applications.

### What is MDF4?

MDF4 is a binary file format developed by ASAM for storing measurement data. It's widely used in:
- Automotive testing (CAN bus data logging)
- Industrial data acquisition
- High-frequency data recording

### MDF4 vs CSV

| Feature | CSV | MDF4 (Pro) |
|---------|-----|------------|
| File size | Larger (text format) | Smaller (binary, compressed) |
| Speed | Slower | Faster |
| Compatibility | Universal (Excel, Python, MATLAB) | Specialized tools (CANape, DIAdem, MATLAB) |
| Metadata | Limited (headers only) | Rich (channels, units, conversions) |
| Best for | General data analysis | Automotive/industrial, high-frequency data |

### When to Use MDF4

**Use MDF4 export if:**
- Working with CAN bus data
- Recording high-frequency data (>1 kHz)
- Need compatibility with Vector CANape, NI DIAdem, or MATLAB Vehicle Network Toolbox
- File size is critical for long recordings
- **Pro license required**

**Use CSV if:**
- Working with lower frequency data
- Need to analyze in Excel or basic tools
- Sharing data with non-specialized users
- Free version is sufficient

### Analyzing Exported Data

**CSV files can be analyzed with:**
- **Excel/LibreOffice**: Open directly for charts and analysis
- **Python**: `pandas.read_csv('file.csv')`
- **MATLAB**: `data = readtable('file.csv');`
- **R**: `data <- read.csv('file.csv')`

**MDF4 files can be analyzed with:**
- **Vector CANape**: Professional automotive analysis
- **NI DIAdem**: Industrial data analysis
- **MATLAB**: Vehicle Network Toolbox
- **Python**: `asammdf` library

---

## See Also

**Data Management:**
- **[MDF4 Playback (Pro)](Protocol-Specific-Setup-Guides#can-bus-setup-pro)** - More about MDF4 format
- **[CAN Bus Setup (Pro)](Protocol-Specific-Setup-Guides#can-bus-setup-pro)** - CAN data logging

**Getting Started:**
- **[Getting Started](Getting-Started)** - Initial setup
- **[Operation Modes](Operation-Modes)** - Quick Plot vs Project File mode
- **[Project Editor](Project-Editor)** - Create dashboards

**Advanced:**
- **[Pro vs Free Features](Pro-vs-Free-Features)** - MDF4 is a Pro feature
- **[Data Flow](Data-Flow-in-Serial-Studio)** - How data is processed

---

**Pro tip:** Use CSV Player to test your project files without hardware connected!