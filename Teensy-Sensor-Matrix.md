## Teensy Sensors
In the `FS_DAQ_System` the Teensy MCU is used to interact with all the car's sensors. This wiki page is used to document all the sensors used on the car, how they interact with the Teensy and what pins they use

## Teensy 4.1 Pinout

| Pin No. | Pin Name | External Connection         | Description                                                                          |
| ------- | -------- | --------------------------- | ------------------------------------------------------------------------------------ |
| Vin     | Vin      | 5V power supply             | Teensy's power supply                                                                |
| GND     | GND      | Ground                      | Ground                                                                               |
| 3.3V    | 3.3V     | 3.3V                        | 3.3V source for other components                                                     |
| VBAT    | VBAT     | 3V coin cell                        | 3V coin cell (RTC)                                                     |
| 2       | OUT2     | [Wheel sensor](###Wheel) FR             | Wheel speed hall-effect sensor (Digital Interrupt)                                   |
| 3       | LRCLK2   | [Wheel sensor](###Wheel) FL             | Wheel speed hall-effect sensor (Digital Interrupt)                                   |
| 4       | BCLK2    | [Wheel sensor](###Wheel) RL             | Wheel speed hall-effect sensor (Digital Interrupt)                                   |
| 5       | IN2      | [Wheel sensor](###Wheel) RR             | Wheel speed hall-effect sensor (Digital Interrupt)                                   |
| 7       | RX2      | [GPS](###GPS) UART                  | CD-PA1616D pin 9 (TX)                                                                |
| 8       | TX2      | [GPS](###GPS) UART                  | CD-PA1616D pin 10 (RX)                                                               |
| 24      | A10      | [GPS](###GPS) I2C - Serial Clock              | CD-PA1616D pin 14 (I2C_SCL)                                                          |
| 25      | A11      | [GPS](###GPS) I2C - Serial Data               | CD-PA1616D pin 15 (I2C_SDA)                                                          |
| 10      | CS_1     | [RF Module] SPI - Chip Select                  | nRF24L01 (CE)                                                     |
| 11      | MOSI     | [RF Module] SPI - MOSI                         | nRF24L01 (MOSI)                                                   |
| 12      | MISO     | [RF Module] SPI - MISO                         | nRF24L01 (MISO)                                                   |
| 13      | SCK      | [RF Module] SPI - SCK                          | nRF24L01 (SCK)                                                    |
| 14      | A0       | [Damper sensor FR](Damper Sensor)            | Damper sensor (Analogue)                                               |
| 15      | A1       | [Damper sensor FL](Damper Sensor)             | Damper sensor (Analogue)                                             |
| 20      | A6       | [Damper sensor RL](Damper Sensor)             | Damper sensor (Analogue)                                           |
| 21      | A7       | [Damper sensor RR](Damper Sensor)             | Damper sensor (Analogue)                                             |
| 16      | A2 (SCL1)    | [Whole car gyroscope/accelerometer] (SCL)           | I2C - Serial Clock                                       |
| 17      | A3 (SDA1)    | [Whole car gyroscope/accelerometer] (SDA)           | I2C - Serial Data                                        |
| 18      | A4 (SDA) | [Steering wheel sensor](###Steering) (SDA) | I2C - Serial Data                                                                    |
| 19      | A5 (SCL) | [Steering wheel sensor](###Steering) (SCL) | I2C - Serial Clock                                                                   |
| 22      | A8       | CAM sensor                                 | CAM sensor signal 5V->3V step down                                    |
| 23      | A9       | [Gear position sensor](###Gear)                                 | Gear sensor signal 5V->3V step down                                    |
| 28      | RX7      | [LCD](###LCD) UART                            | NX4024T032 (TX)                                                            |
| 29      | TX7      | [LCD](###LCD) UART                            | NX4024T032 (RX)                                                            |
| 31      | CTX3     | Normally close push buttons           | Push button 1 - Shift Up/Neutral                                                             |
| 32      | OUT1B    | Normally close push buttons           | Push button 2 - Shift Down                                                             |
| 40      | A16      | Stepped-down 12V supply     | 1/5 of 12V Battery (Analogue)                                                        |

### Wheel Sensor
For each of the wheels a [GS1005](https://docs.rs-online.com/fb25/0900766b8110a251.pdf) hall-effect gear tooth speed sensor is used

### Steering Wheel Sensor
For the steering wheel sensor a [WitMotion](https://www.wit-motion.com/6-axis/witmotion-wt61-6-axis-ahrs-sensor-digital.html) WT61 6-axis gyroscope is used

### LCD
For the dashboard LCD a 3.5inch [Nextion](https://nextion.tech/datasheets/nx4832t035/) display is used

### GPS
For the GPS module an [Adafruit](https://www.adafruit.com/product/746) Ultimate Breakout v3 GPS module is used

### Gear Position Sensor
For the gear position sensor a generic hall effect sensor that has been rebranded by KTM is used

### Damper Sensor
For each of the dampers (the suspension links) an [aim](https://www.aimshop.com/products/aim-car-suspension-potentiometer-rose-joint-fitting?currency=GBP&utm_source=google&utm_medium=cpc&utm_campaign=google%2Bshopping&gad_source=1&gclid=CjwKCAiAjrarBhAWEiwA2qWdCFmZoYrFiv3uzNb19yV4XbV9mcAZJrx2shpcamKH4P-vp2nDDdwZyBoCzYMQAvD_BwE) potentiometer is used