Widgets allow you to view information from the serial device quickly and conveniently. The [communication protocol](https://github.com/Serial-Studio/Serial-Studio/wiki/Communication-Protocol) page explains how to instruct Serial Studio to generate widgets.

## Accelerometer

The *accelerometer* widget averages the G-forces on each axis and displays them in a gauge similar to that found on most aircraft.

Meaning of each hand:

- **Red** maximum value recorded
- **Blue** minimum value recorded
- **Yellow** last value recorded

To create this widget, it is necessary to have the following syntax in the **group** with the accelerometer data on your JSON definition file:

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/g-meter.png?raw=true" width="300px" align="left">

```
{
   "t":"Accelerometer",                # Group title
   "w":"accelerometer",                # Widget type for this group
   "d":[                               # Dataset array
      {
         "t":"X-Acceleration",         # Dataset title
         "v":"%current_x_value%",      # Current value of dataset
         "w":"x"                       # Corresponding widget option for this dataset
      },
      {
         "t":"Y-Acceleration",         # Dataset title
         "v":"%current_y_value%",      # Current value of dataset
         "w":"y"                       # Corresponding widget option for this dataset
      },
      {
         "t":"Z-Acceleration"          # Dataset title
         "v":"%current_z_value%",      # Current value of dataset
         "w":"z"                       # Corresponding widget option for this dataset
      }
   ]
}
```

## Bar/Tank widget

This widget is used to indicate the value of some measurement with respect to a range of maximum and minimum values. Application examples:
- Battery voltage
- Oxygen/water level
- Progress of a task
- Etc.

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/bar.png?raw=true" width="300px" align="left">

Unlike the other widgets, this widget is built at the `dataset` level, not the `group` level. To create this widget, you need to have the following syntax in a **dataset**:

```
{
   "t":"Battery voltage",  # Dataset title
   "v":"%current_value%,   # Dataset value
   "w":"bar",              # Widget type
   "min":0,                # Minimum value in range
   "max":5                 # Maximum value in range
}
```

**Note:** in case the dataset specifies units (with the JSON key `u`), these will be shown together with the numbers that indicate the tank level.

## Artificial Horizon

The artificial horizon is a two-axis representation of a gyroscope. This instrument is widely used in aircraft and drones to give us a general idea of the orientation of the aircraft.

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/gyro.png?raw=true" width="300px" align="left">

Making use of this instrument requires generating a widget at the `group` level:

```
{
   "t":"Gyroscope",             # Group title
   "w":"gyro",                  # Widget type
   "d":[
      {
         "t":"X",               # Dataset title
         "v":"%current_value%,  # Dataset value
         "w":"yaw"              # Corresponding widget option (yaw)
      },
      {
         "t":"Y",               # Dataset title
         "v":"%current_value%", # Dataset value
         "w":"roll"             # Corresponding widget option (roll)
      },
      {
         "t":"Z",               # Dataset title    
         "v":"%current_value%", # Dataset value
         "w":"pitch"            # Corresponding widget option (pitch)
      }
   ]
}
```

**Note:** the widget expects the received values to be measured in *degrees* with values from `-180°` to `180°`.

## Compass

The compass widget is useful for displaying heading data from magnetometers and similar sensors.

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/compass.png?raw=true" width="300px" align="left">

To use it, add `compass` in the `w` field of any dataset. 

```
{
   "t":"Compass",  # Dataset title
   "v":"%1",       # Heading (0-360)
   "w":"compass"   # Widget type
 }
```

**Note:** the value field should be an integer in the range of `0` to `360`.<br/><br/>

## Gauge

The gauge widget can be used as an alternative to the bar/level widget. 

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/gauge.png?raw=true" width="300px" align="left">

As with the bar & compass widgets, this widget is built at the `dataset` level, not the `group` level. To create this widget, you need to have the following syntax in a **dataset**:

```
{
   "t":"Battery voltage",  # Dataset title
   "v":"%current_value%,   # Dataset value
   "w":"gauge",            # Widget type
   "min":0,                # Minimum value in range
   "max":100               # Maximum value in range
}
```

## Map

Finally, the map can be used to show the GPS location.

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/map.png?raw=true" width="300px" align="left">

Making use of this instrument requires generating a widget at the `group` level:

```
{
   "t":"GPS",                 # Group title
   "w":"map",                 # Widget type
   "d":[
      {
         "t":"Longitude",     # Dataset title
         "v":"%longitude%",   # Dataset value
         "w":"lon"            # Corresponding widget option (longitude)
      },
      {
         "t":"Latitude",      # Dataset title
         "v":"%latitude%",    # Dataset value
         "w":"lat"            # Corresponding widget option (latitude)
      }
   ]
}
```