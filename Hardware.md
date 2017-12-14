The OBDH board is composed by the following main components:

* [MCU](https://github.com/floripasat/obdh/wiki/Hardware#mcu)
* [Non-Volatile Memory](https://github.com/floripasat/obdh/wiki/Hardware#Non-volatile-memory)
* [IMU](https://github.com/floripasat/obdh/wiki/Hardware#imu)
* [Voltage Monitor with Watchdog Timer](https://github.com/floripasat/obdh/wiki/Hardware#voltage-monitor-with-watchdog-timer)
* [Current drivers](https://github.com/floripasat/obdh/wiki/Hardware#current-drivers)
* [Solar Panels interface](https://github.com/floripasat/obdh/wiki/Hardware#solar-panels-interface)
* [Radio interface](https://github.com/floripasat/obdh/wiki/Hardware#radio-interface)
* [EPS interface](https://github.com/floripasat/obdh/wiki/Hardware#eps-interface)
* [TTC interface](https://github.com/floripasat/obdh/wiki/Hardware#ttc-interface)
* [Payloads interface](https://github.com/floripasat/obdh/wiki/Hardware#payloads-interface)

Central Processing Unit (MCU: CPU + RAM + Program Flash)
Non Volatile Memory (Mission Data)
Current Drivers (Active ADCS control)
Inertial Measurement Units (IMU)
Current Sensing (Photodiodes reading and OBDH current consumption)
Interfaces with external modules (UART, I2C, SPI and GPIO)



## MCU

The MCU used in the FloripaSat-I's OBDH is the Texas Instruments' microcontroller [MSP430F6659IPZ](http://www.ti.com/product/MSP430F6659). The family MSP430 is a 16-bit RISC architecture designed for low power consumption. It contains ADC with 12-bit resolution, six universal serial communication interfaces (set as: three I<sup>2</sup>C, two SPI and one UART), 16-bit timers and up to 74 I/O pins. The operating clock of the OBDH module is 16 MHz. The software description can be seen [here](https://github.com/floripasat/obdh/wiki/Software). There is also a Voltage Reference IC ([REF5030A-Q1](http://www.ti.com/product/REF5030A-Q1)) to ensure a clean reference for the ADC readings.

## Non-Volatile Memory

To retain data the OBDH uses a SD card and memories IC's. The micro SD Socket is the [Molex 5031821852](http://www.molex.com/pdm_docs/sd/5031821852_sd.pdf). The memories are a 128MBit Nor Flash ([IS25LP128-JBLE](www.issi.com/WW/pdf/IS25LP032-064-128.pdf)).


## IMU

The IMU module is composed by two 9 axis inertial measure units for redundant readings. A Invensense [MPU9250](https://store.invensense.com/datasheets/invensense/MPU9250REV1.0.pdf) and a Bosch [BMX055](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BMX055-DS000-02.pdf).

## Voltage Monitor with Watchdog Timer

Together with the microcontroller there is a External Voltage Monitor with Watchdog Timer ([TPS3823-33QDBVRQ1](http://www.ti.com/product/TPS3823)) to ensure a certain level of voltage to power up the system and to provide a redundant Watchdog (besides the MSP430's internal Watchdog Timer). 

## Current drivers

The current drivers used are two H-bridges ([DRV8833](http://www.ti.com/lit/ds/symlink/drv8833.pdf)). They control the Magnetorquers from [NanoPower P110](http://www.gomspace.com/documents/ds/gs-ds-nanopower-p110-2.5.pdf) Series solar panels according ADCS logic control.



## Solar Panels interface
## Radio interface
## EPS interface
## TTC interface
## Payloads interface