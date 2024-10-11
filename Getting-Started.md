# Installation

You can download and install the latest version of Serial Studio for your platform from the [releases page](https://github.com/Serial-Studio/Serial-Studio/releases/latest). Below are specific instructions for each platform:

## Windows
1. Download the installer file.
2. Double-click the installer to begin the installation.

#### ⚠️ Unknown Developer Warning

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