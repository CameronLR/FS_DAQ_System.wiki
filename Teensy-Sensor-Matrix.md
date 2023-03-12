## Teensy Sensors'
In the `FS_DAQ_System` the Teensy MCU is used to interact with all the car's sensors. This wiki page is use to document all the sensors used on the car, how they interact with the Teensy and what pins that use

## Teensy 4.1 Pinout

| Pin No. | Pin Name | Description                                                                          | Connection                  |
| ------- | -------- | ------------------------------------------------------------------------------------ | --------------------------- |
| Vin     | Vin      | 5V input supply                                                                      | 5V power supply             |
| GND     | GND      | Ground                                                                               | Ground                      |
| 3.3V    | 3.3V     | 3.3V source for other components                                                     | 3.3V                        |
| 10      | CS_1     | SPI - Chip Select                                                                    | Arduino Nano D10            |
| 11      | MOSI     | SPI - Master Out Slave In                                                            | Arduino Nano D11 (COPI)     |
| 12      | MISO     | SPI - Master In Slave Out                                                            | Arduino Nano D12 (CIPO)     |
| 13      | SCK      | SPI - Serial Clock                                                                   | Arduino Nano D13 (SCK)      |
| 2       | OUT2     | Digital pins to read signal from Hall Effect wheel speed sensors (Require interrupt) | Wheel speed sensor 1 output |
| 3       | LRCLK2   | Wheel speed sensor 2 output                                                          |
| 4       | BCLK2    | Wheel speed sensor 3 output                                                          |
| 5       | IN2      | Wheel speed sensor 4 output                                                          |
| 14      | A0       | Analog pins to read wiper voltage on damper sensors                                  | Damper Sensor 1 Wiper       |
| 15      | A1       | Damper Sensor 2 Wiper                                                                |
| 16      | A2       | Damper Sensor 3 Wiper                                                                |
| 17      | A3       | Damper Sensor 4 Wiper                                                                |
| 18      | A4 (SDA) | I2C - Serial Data                                                                    | WT61 SDA                    |
| 19      | A5 (SCL) | I2C - Serial Clock                                                                   | WT61 SCL                    |
| 40      | A16      | Analog pin to read battery voltage from 1:5 potential divider                        | 1:5 potential divider       |