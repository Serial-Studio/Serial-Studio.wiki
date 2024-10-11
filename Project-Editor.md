# Introduction

The **Project Editor** in Serial Studio allows you to create and customize **JSON Project Files** that define your dashboard’s layout and data mapping. It provides a graphical interface to easily manage groups, datasets, actions, and frame parsing logic.

In this section, we will explain the main components of the **Project Editor** and how to use them to build your dashboard.

## Overview of the Project Editor Interface

The **Project Editor** consists of the following key elements:

1. **Tree View**: Displays the structure of your project, including groups, datasets, and actions. Clicking on an item will bring up its specific view in the right panel.
2. **Toolbar**: Provides buttons to create a new project, open an existing project, save your project, and add various widgets and components to the project.
3. **Detail Views**: The main area where the details of the selected tree item are displayed and configured. Depending on the selection in the tree view, different views will be shown (e.g., project view, group view, dataset view, action view, or frame parser function).

<img width="1082" alt="Project Editor Sections" src="https://github.com/user-attachments/assets/4427267c-09be-4829-a105-1f2991fe3a71">

### Toolbar Options

The **Toolbar** in the Project Editor allows you to quickly add new components to your project:

- **New**: Start a new project from scratch.
- **Open**: Open an existing JSON Project File.
- **Save**: Save the current project to a JSON file.
- **Add Action**: Add a button to the dashboard that sends specific data to the device when clicked.
- **Add Data Grid**: Add a data grid widget to the dashboard (used for displaying datasets in a table format).
- **Add Multiple Plots**: Add a group with multiple plots for visualizing datasets.
- **Add Accelerometer**: Add an accelerometer widget to the dashboard for displaying X, Y, Z axis data.
- **Add Gyroscope**: Add a gyroscope widget to the dashboard for displaying rotational data.
- **Add Map**: Add a map widget for GPS-based datasets (latitude, longitude, altitude).
- **Add Container**: Add a container group to organize datasets without displaying a specific widget.

### Tree View

The **Tree View** on the left side of the **Project Editor** shows the hierarchical structure of your project. It consists of:
- The **Project Root** (which represents the entire dashboard project).
- **Groups**: These are collections of datasets that will be displayed together in a widget.
- **Datasets**: Individual data values within a group that are mapped to incoming sensor data. Each dataset item in the tree view also displays an **[IDX n]** label to the right, where **n** is the index of the dataset value, starting from 1.
- **Actions**: Buttons that trigger specific commands when clicked by the user.

Clicking on any of these items will load the corresponding view in the main panel, where you can configure its parameters.

# Views in the Project Editor

Clicking on an item in the **Tree View** opens a specific view in the detail panel. These views allow you to configure different aspects of your project.

## **Project View** (when the root item is selected)
The **Project View** allows you to set general properties of the project, such as:
- **Project Title**: A name for the project.
- **Frame Delimiters**: Define the **start delimiter**, **end delimiter**, and **separator sequence** for frames of data received from the device.
- **Conversion Method**: Choose how the data inside the frame delimiters should be processed. The available methods are:
  - **Normal (UTF8)**: Default text-based data processing.
  - **Hexadecimal**: This option is useful if your device sends binary data in hex format. Combined with a custom frame parser function, this can allow you to interpret and display binary data on the dashboard.
  - **Base64**: Use this method to encode incoming in Base64 before passing it to the frame parser function.
- **Thunderforest API Key**: Optional key for using Thunderforest map services in your project.
- **MapTiler API Key**: Optional key for using MapTiler map services in your project.

These options give you control over how the incoming data is handled, allowing you to customize your setup for more complex requirements such as binary data processing and external map services.

<img width="1082" alt="Project View" src="https://github.com/user-attachments/assets/3558b564-9c86-4293-a750-9429f140f36c">

## **Group View** (when a group is selected)
When you select a group in the **Tree View**, the **Group View** is displayed, allowing you to:
- **Title**: Set the title for the group.
- **Widget**: Choose the widget that will represent this group (e.g., multiple plots, accelerometer, data grid, etc.).

A **secondary toolbar** is available when viewing a group. This toolbar allows you to add datasets to the group, duplicate the group or delete it.
  
<img width="1082" alt="Group View" src="https://github.com/user-attachments/assets/da160d7b-c392-47e0-9724-dea03fb16f5a">

## **Dataset View** (when a dataset is selected)
When you select a dataset in the **Tree View**, the **Dataset View** is displayed, allowing you to configure individual datasets:
- **Title**: The label that will be displayed for this dataset.
- **Units**: The measurement units for the dataset (e.g., °C, %, etc.).
- **Index**: The position of the dataset in the incoming frame (this value tells the software which part of the data frame maps to this dataset).
- **Min/Max Values**: Set the range for widgets like gauges and bars.
- **Widget Type**: Choose how this dataset will be visualized (e.g., plot, gauge, bar).

A **secondary toolbar** is available in the **Dataset View** to toggle dataset parameters. Here, you can configure the plotting options & easily set the widget used to display the dataset. As with the group view, you can also duplicate the dataset and/or delete it.

<img width="1082" alt="Dataset View" src="https://github.com/user-attachments/assets/bfe0e8b7-f4e7-4492-b5d1-191c648c8818">

Sure! I’ll add a code block example to show a full frame, highlight how the frame is parsed using the delimiters and separator, and indicate the data that is passed to the frame parser function.

Here’s the updated text with the code block:

## **Frame Parser Function View**

The **Frame Parser Function View** allows you to customize how incoming data frames are parsed. This view contains a JavaScript editor where you can write or modify the function that processes the incoming data based on your project’s needs.

### Reminder: How Frames Are Parsed
Frames are parsed according to the **start delimiter**, **end delimiter**, and **separator sequence** that are configured in the project settings (in the **Project View**). The input passed to the frame parser function is only the data between the start and end delimiters, and the function uses the separator sequence to split or process the data elements within the frame.

- **Start Delimiter**: Indicates where a frame begins.
- **End Delimiter**: Indicates where a frame ends.
- **Separator Sequence**: Defines how the data values within the frame are separated (e.g., comma `,`, semicolon `;`, etc.).

The frame parser function is responsible for processing the content of the frame, which means the function only works with the data between the delimiters, and it should return the parsed values as an array.

### Example Frame

```plaintext
/*1023,512,850,300,45*/
```

In this example:
- **Start Delimiter**: `/*`
- **End Delimiter**: `*/`
- **Separator Sequence**: `,` (comma)

The data inside the delimiters is: `1023,512,850,300,45`.

This string will be passed to the frame parser function and split based on the separator, resulting in the following array:

```json
["1023", "512", "850", "300", "45"]
```

The frame parser function will return this array to be used by the dashboard widgets.

### Using Global Variables

You can declare global variables outside the frame parser function, allowing them to persist between function calls. This is useful for maintaining state or configuration across multiple frames. By using global variables, you can customize the behavior of the frame parser for more complex projects, such as when you need to handle multiple frame types or formats within a single project.

### Default Frame Parser Function:

```javascript
/**
 * This function splits a data frame using the project-specified separator,
 * allowing you to customize frame parsing for different project requirements.
 *
 * Global variables can maintain a constant output array, enabling a single
 * Serial Studio project to display information consistently, even with varying
 * frame types.
 *
 * @param[in]  frame      The latest received frame as a string.
 * @param[in]  separator  The data separator defined in the JSON project.
 * @return     Array of strings containing the parsed frame elements.
 *
 * @note Only data within the delimiters is processed.
 * @note Declare global variables outside @c parse() for state/configuration.
 *
 * @example
 * Given frame: "value1,value2,value3", separator: ","
 * Returns: ["value1", "value2", "value3"]
 */
function parse(frame, separator) {
    return frame.split(separator);
}
```

This default parser simply splits the incoming data frame into individual elements using the separator. However, you can modify this function to handle more advanced parsing needs, such as binary data processing, custom frame formats, or pre-processing the incoming data.

<img width="1082" alt="Frame Parser" src="https://github.com/user-attachments/assets/64d33f85-8b67-46b9-b7b7-bde8469c42c2">

⚠️ Remember to click on the **Apply** button to save your changes in the frame parser code!

### Debugging the Frame Parser

To help debug your **Frame Parser Function**, you can use the `console.log()` function to print messages to the terminal. This allows you to monitor the execution of your parser function and inspect the values of variables or the structure of the data being processed. Debugging with `console.log()` is especially useful when customizing the frame parser for more complex data formats.

#### Example: Using `console.log()` for Debugging

```javascript
function parse(frame, separator) {
    // Log the received frame and separator to the terminal
    console.log("Received frame: " + frame);
    console.log("Using separator: " + separator);

    // Split the frame based on the separator and log the result
    let parsedValues = frame.split(separator);
    console.log("Parsed values: " + parsedValues);

    // Return the parsed values
    return parsedValues;
}
```

In this example:
- The `console.log()` function prints the raw frame data, the separator being used, and the parsed values as an array.
- This helps you debug the function by observing the data flow and ensuring that the function behaves as expected.

By using `console.log()`, you can trace how each frame is processed and troubleshoot issues with your parsing logic.

## **Action View** (when an action is selected)

The **Action View** is where you configure **actions**, which are buttons displayed on the dashboard. These buttons can be used to send specific commands or data to your device when clicked by the user. Each action is fully customizable, from its label and icon to the data it sends.

### Action View Configuration

- **Title**: The label displayed on the button.
- **Icon**: The icon that will be displayed on the button.
- **Data to Send**: The specific data or command that will be sent to the device when the button is clicked.
- **EOL Character**: The **End-of-Line (EOL)** character appended to the data. This can be useful for commands that require a specific ending (e.g., newline `\n`, carriage return `\r`, etc.).

### Example Action Configuration

Imagine you have an embedded system where sending the string `"RESET\n"` to the device will trigger a reset operation. You could create an action button for this:

- **Title**: Reset Device
- **Icon**: Reset Icon (choose any icon representing a reset action)
- **Data to Send**: `"RESET"`
- **EOL Character**: `\n` (newline)

When this action button is clicked on the dashboard, it sends the command `"RESET\n"` to the device.

<img width="1082" alt="Action View" src="https://github.com/user-attachments/assets/1f81d091-380e-4f9b-a6b7-a261216b755d">

# Saving and Exporting Your Project

Once you have finished setting up your project:
- Click **Save** on the toolbar to save the project to a JSON file.
- This file can then be loaded by Serial Studio to visualize data according to your project’s configuration.

# Summary

The **Project Editor** in Serial Studio gives you full control over your dashboard's layout and data mapping. By using the toolbar, tree view, and various item-specific views, you can easily create complex dashboards with multiple datasets, widgets, and actions. Whether you're visualizing sensor data or controlling a device through action buttons, the **Project Editor** provides the flexibility needed for a wide range of embedded projects.