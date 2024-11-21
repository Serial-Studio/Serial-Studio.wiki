This page explains how Serial Studio builds a dashboard from incoming data. Once you're familiar with the user interface, the next—and arguably most important—step in mastering Serial Studio is gaining a high-level understanding of how it works. This knowledge will help you to adapt Serial Studio to suit your needs, no matter how complex your project is.

We'll begin with a simple diagram and gradually introduce more details. Whether you're a new user or someone trying to convince others to use this tool, you might start with the following explanation:

> "Serial Studio lets you create a dashboard for your embedded project and optionally export data as CSV."

Here’s a visual representation of this idea:

![Intro](https://github.com/user-attachments/assets/4ca07fd3-4b51-472c-99e8-bd40ec05bb13)

The left side represents your embedded device, which generates the data. Serial Studio processes that data and creates real-time visualizations. While the specifics of your device are beyond this document, Serial Studio provides a flexible framework to manage data effectively.

The left side of this figure shows data from your embedded device. While the specifics of the device are outside the scope of this document, Serial Studio provides a framework to process and visualize the data effectively.

The process that Serial Studio uses to generate dashboards can be divided into three steps:

1. **Data Buffering**: Incoming data is stored in a circular buffer.
2. **Frame Identification**: An algorithm reads the buffer to find useful frames of data.
3. **Frame Parsing**: Each frame is parsed into meaningful pieces of information.

This flow of data can be visualized as follows:

![High-level frame parsing](https://github.com/user-attachments/assets/0046d3f7-69f2-49ff-ad8b-d1ccb760f7a7)

### Circular Buffer and Frame Identification

#### What is a Circular Buffer?

A [circular buffer](https://en.wikipedia.org/wiki/Circular_buffer) is a data structure that uses a fixed-size buffer to manage incoming data efficiently. Think of it as a queue where data wraps around to the beginning once the buffer is full. You don’t need to understand the technical implementation to use Serial Studio, but it’s important to know why we need it:

- Your device might send data with unpredictable delays or timings.
- The length and format of your data frames may vary.
- The buffer helps manage incoming data consistently before processing.
- The buffer implementation ensures that memory usage is not (too) excesive.

#### Frame Delimiters

Since we don't know the format of your data, we need a way to identify where each frame of data begins and ends. This is done using **frame delimiters** — special characters or strings that mark frame boundaries.

Serial Studio provides three approaches to handle incoming data:

1. **No delimiters:** Treat all incoming bursts of data as frames.
2. **End delimiter:** Use a character (e.g., a newline `\n`) to separate frames.
3. **Start and end delimiters:** Use specific characters or strings to mark both the start and end of a frame.

If you've followed the [Quick Plot Tutorial](https://github.com/Serial-Studio/Serial-Studio/wiki/Getting-Started#connecting-a-device-quick-plot-mode), you’ve seen the second approach in action, where a newline character serves as the frame end delimiter.

Consider the following data received from your embedded device:

```
$12:00 PM,45,3.5,90,15.2;$12:05PM,48,4.0,87,16.1;$12:10 PM,50,3.8,88,15.9;
```

By using **frame delimiters**, we can split this into individual frames for further processing. In this case, the **start delimiter** can be set to `$` and the **end delimiter** can be set to `;`, producing the following frames:

```
12:00 PM,45,3.5,90,15.2
12:05PM,48,4.0,87,16.1
12:10 PM,50,3.8,88,15.9
```

### Frame Parsing

Once frames are identified, the next step is to extract meaningful data from within each frame. To do this, we interpret the content of each frame by splitting it into smaller parts, called items. These items can then be assigned specific properties and displayed in your dashboard.

#### Frame Parsing Example: Potato Launcher

Imagine you're tracking a potato launcher to analyze its performance. Your device logs the following data:

| Time     | Launch Speed (m/s) | Launch Angle (°) | Flight Distance (m) |
|----------|--------------------|------------------|---------------------|
| 12:00 PM | 30                 | 45               | 300                 |
| 12:05 PM | 35                 | 50               | 350                 |
| 12:10 PM | 40                 | 60               | 400                 |


Each row is a frame, and each column corresponds to a dataset. A dataset doesn’t just contain the value and title of an item—it also specifies properties that define how it’s displayed. For example:

- **Launch Speed:** A gauge displays the current launch speed of the potatoes.
- **Launch Angle:** Another gauge shows the angle of the launcher.
- **Flight Distance:** A live plot shows the achieved distances.

Each column in the table corresponds to a specific dataset, with additional properties that determine how it is displayed, such as:

- **Widget Type**: Line plots, bar indicators, LEDs, gauges, etc.
- **Analysis Tools**: Options like FFT (Fast Fourier Transform) for frequency analysis.
- **Metadata**: Descriptions or units of measurement (e.g., "m/s" for speed).

The following diagram illustrates how Serial Studio processes frames and maps data to datasets:

![Frame Parsing](https://github.com/user-attachments/assets/d4ff7bbf-be9c-4bac-8c2d-27f891c4b1f7)

In this example:

- Each frame (row) represents a snapshot of data at a specific moment.
- Each column corresponds to a dataset with its own properties.

The mapping of data to datasets creates the foundation of your dashboard. Over time, Serial Studio dynamically updates the dashboard as new frames are received.

📝 **Groups** are simply a conglomeration of datasets that are related in some way between them, and can be used to build more complex widgets, such as attitude indicators and GPS maps.

### Frame Parser Function

Serial Studio offers a flexible way to parse frames using the Frame Parser Function. This is a JavaScript function that processes the contents of each frame. By default, the parser splits frames into arrays using a comma:

```javascript
function parse(frame) {
    return frame.split(',');
}
```

For example, the frame data `12:05 PM,48,4.0,87,16.1` becomes:

```
["12:05 PM", "48", "4.0", "87", "16.1"]
```

You can modify this code to handle more complex formats, such as JSON, binary data, key-value pairs and others. For example, here’s how you could parse a JSON-based frame:

```javascript
function parse(frame) {
    let data = JSON.parse(frame);
    return [data.time, data.speed, data.angle, data.distance];
}
```

The only requirement is that your function returns an array. Serial Studio handles the rest, letting you assign properties to each dataset via the [Project Editor](https://github.com/Serial-Studio/Serial-Studio/wiki/Project-Editor).

---

### Recap

Serial Studio transforms raw data into real-time visualizations by:

- **Buffering Incoming Data:** Stores incoming data in a circular buffer.
- **Identifying Frames:** Finding meaningful boundaries in the data stream.
- **Parsing Frames:** Converting frames into arrays of items.
- **Mapping Datasets:** Assigning properties to each item to build a dashboard.

With this understanding, you can track and visualize almost any kind of data—from industrial sensors to potato launch experiments. The flexibility of Serial Studio can help you create dashboards that meet the needs of your project.