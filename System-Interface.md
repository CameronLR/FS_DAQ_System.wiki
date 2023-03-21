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