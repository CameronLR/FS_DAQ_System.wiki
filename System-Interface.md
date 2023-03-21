## Overview
The proposed FS_DAQ system is shown below - 


In the system there are 2 main forms of data transfer:
 - Teensy -> Laptop
 - Teensy -> Display

This document described the standard used to transmit data between these devices.

### Teensy -> Laptop

Data is split using commas, with a checksum at the end of the message.

Data lines are generated in a predefined order

e.g. - 50, 30....50, CHECKSUM\n

| Parameter       | Multiplication | Expected Min | Expected Max |
|-----------------|----------------|--------------|--------------|
| Wheel Speed     | x10 (MPH)      | 0            | ??           |
| Engine Revs     |                | 0            | ??           |
| Damper Position | x10 (mm)       | 0            | ??           |
| Gear Position   | N/A            | 0            | 6            |
| Gyro            | ??             | ??           | ??           |
| Battery Voltage | x10 (V)        | 0            | ~13          |
| Throttle        | x1 (%)         | 0            | 100          |
| Fuel Pressure   | ??             | ??           | ??           |
| Time            | x1 (ms)        | 0            | 4294967295   |

Note: parameters are listed in expected order for communication