Serial Studio has three main sections:

- Data visualization panel
- Devices panel
- Serial console

These panels can be *enabled* or *disabled* using the buttons displayed on the toolbar:

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/toolbar.png?raw=true" width="80%"/>

## Data visualization panel

The data viewer allows observing information in real time delivered by the serial device. There are three main types of objects:

- **Groups** show the received data and their units textually
- **Graphs** provide a graphical representation of the received datasets and how they change over time
- **Widgets** provide a specialized representation of certain groups of information, such as accelerometers, gyros and location on a map

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/data-visualization.png?raw=true" width="90%"/>

Data groups and graphs can be enabled/disabled using the controls on the left sidebar. Widgets can be viewed by clicking on the *Widgets* tab at the top of the window.

## Devices panel

The devices panel allows us to configure the connection and communication options with the serial device:

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/device-manager.png?raw=true" width="320px"/>

As you can see, in the upper part of the window we can select the communication mode we want to use. Serial Studio can process incoming serial information in two ways:

- The serial device periodically sends a full JSON data frame (automatic mode).
- The user specifies the JSON structure in a file and the serial device only sends data separated by commas (manual mode).

Manual mode is useful if you don't want to use a JSON library in your microcontroller program, or if you need to send large amounts of information. On the other hand, the automatic mode is useful in simpler projects or when the microcontroller program already makes use of a JSON library to process data.

## Serial console

Finally, the serial console displays the received data as it is read by the serial port. If necessary, you can write and send commands to the serial device.

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/console.png?raw=true" width="90%"/>

The console can be useful for debugging communication issues between Serial Studio and the serial device.
