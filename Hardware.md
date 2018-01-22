The OBDH board is composed by the following main components:

* [MCU](https://github.com/floripasat/obdh/wiki/Hardware#mcu)
* [Non-volatile memory](https://github.com/floripasat/obdh/wiki/Hardware#non-volatile-memory)
* [IMU](https://github.com/floripasat/obdh/wiki/Hardware#imu)
* [Voltage monitor with watchdog timer](https://github.com/floripasat/obdh/wiki/Hardware#voltage-monitor-with-watchdog-timer)
* [Current drivers](https://github.com/floripasat/obdh/wiki/Hardware#current-drivers)
* [Solar panels interface](https://github.com/floripasat/obdh/wiki/Hardware#solar-panels-interface)
* [Radio interface](https://github.com/floripasat/obdh/wiki/Hardware#radio-interface)
* [EPS interface](https://github.com/floripasat/obdh/wiki/Hardware#eps-interface)
* [TTC interface](https://github.com/floripasat/obdh/wiki/Hardware#ttc-interface)
* [Payloads interface](https://github.com/floripasat/obdh/wiki/Hardware#payloads-interface)
* [Current sensing circuit](https://github.com/floripasat/obdh/wiki/Hardware#current-sensing)

![OBDH Hardware Topology](https://github.com/floripasat/obdh/blob/master/images/obdh-hw-topology.png)

![OBDH Submodules](https://github.com/floripasat/obdh/blob/master/images/obdh-hw-submodules.png)

## MCU

The MCU used in the FloripaSat-I's OBDH is the Texas Instruments' microcontroller [MSP430F6659IPZ](http://www.ti.com/product/MSP430F6659). The family MSP430 is a 16-bit RISC architecture designed for low power consumption. It contains ADC with 12-bit resolution, six universal serial communication interfaces (set as: three I<sup>2</sup>C, two SPI and one UART), 16-bit timers and up to 74 I/O pins. The operating clock of the OBDH module is 16 MHz. The software description can be seen [here](https://github.com/floripasat/obdh/wiki/Software). There is also a Voltage Reference IC ([REF5030A-Q1](http://www.ti.com/product/REF5030A-Q1)) to ensure a clean reference for the ADC readings.

## Non-Volatile Memory

To retain data the OBDH uses a SD card and memories IC's. The micro SD Socket is the [Molex 5031821852](http://www.molex.com/pdm_docs/sd/5031821852_sd.pdf). Also, there are three 128MBit Nor Flash ([IS25LP128-JBLE](www.issi.com/WW/pdf/IS25LP032-064-128.pdf)) memories.

## IMU

The IMU module is composed by two 9 axis inertial measure units for redundant readings. An Invensense [MPU9250](https://store.invensense.com/datasheets/invensense/MPU9250REV1.0.pdf) and a Bosch [BMX055](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BMX055-DS000-02.pdf). Both of them are connected to the MSP430 through an I<sup>2</sup>C bus.

## Voltage Monitor with Watchdog Timer

Together with the microcontroller there is an External Voltage Monitor with Watchdog Timer ([TPS3823-33QDBVRQ1](http://www.ti.com/product/TPS3823)) to ensure a certain level of voltage to power up the system and to provide a redundant Watchdog (besides the MSP430's internal Watchdog Timer). 

## Current drivers

The current drivers used are two H-bridges ([DRV8833](http://www.ti.com/lit/ds/symlink/drv8833.pdf)). They control the Magnetorquers from [Gomspace's NanoPower P110 solar panels](https://gomspace.com/Shop/subsystems/solar-panels/p110-solar-panel.aspx) according ADCS logic control.

## Solar Panels interface

In order to measure the temperature of the [Gomspace's NanoPower P110 solar panels](https://gomspace.com/Shop/subsystems/solar-panels/p110-solar-panel.aspx), the OBDH has connection with temperature sensors of 3 panels (in -X, -Y and -Z faces). Together, there is a [circuit](https://github.com/floripasat/obdh/wiki/Hardware#current-sensing) to measure the solar irradiation intensity through a photodiode present on the solar panels. The image below show the connections of each solar panel:

![](https://github.com/floripasat/obdh/blob/master/images/obdh_v2_3d_solar_panels_connector.png)

| **Pin Number** | **Name** | **Description**                |
|--------|------------------|--------------------------------|
| 1      | MAGNETORQUER_A0  | Magnetorquer Connection 0      |
| 2      | MAGNETORQUER_A1  | Magnetorquer Connection 1      |
| 3      | GND              | Ground                         |
| 4      | VCC_5V           | 5v Voltage Source              |
| 5      | GYRO_A_CSn       | Gyroscope Chip Select          |
| 6      | SPI1_MOSI        | Serial Command Line            |
| 7      | SUNSEN_A_CATHODE | Photodiode Cathode             |
| 8      | SUNSEN_A_ANODE   | Photodiode Anode               |
| 9      | SPI1_CLK         | Serial Clock line              |
| 10     | SPI1_MISO        | Serial Read Line               |
| 11     | VCC_3V3          | 3v3 Voltage Source             |
| 12     | TEMP_A_CSn       | Temperature Sensor Chip Select |

## Radio interface

To interface the MSP430 with the [NiceRF's RF4463 radio](http://nicerf.com/product_153_140.html) there are 4 pins that compound the SPI bus (MISO, MOSI, SCLK, CSn) and more 4 GPIOs to monitor interruptions, reset the radio and assume other generic functions. The OBDH controls the regulator, located on EPS board, that supply the radio through another GPIO. All this 9 connections are made over the PC104 connector.

## EPS interface

OBDH is powered by the EPS module, when the energy level is high enough. It is supplied at 3,3 V via PC104 pins. Beyond that, there is an I<sup>2</sup>C bus, also via PC104 pins, to transmit some data generated in EPS to OBDH. This data is stored and part of it is forwarded to send through the Beacon.

## TTC interface

In order to have a connection between the MCUs of OBDH and TTC, there is 4 GPIOs that compound a full duplex bus.

## Payloads interface

To interfaces with the payloads, is used the same I<sup>2</sup>C bus that OBDH shares with EPS. The OBDH controls the regulator, located on EPS board, that supply the payloads through GPIOs (1 to each payload).

## Current Sensing

The Current Sensing module have three Rail to Rail Op Amps ([TLV341AIDBVR](http://www.ti.com/lit/ds/symlink/tlv341.pdf)) for the sun sensors readings. And a Current Sense amplifier ([MAX9934TAUA+](http://www.digikey.com/product-detail/en/maxim-integrated/MAX9934TAUA-/MAX9934TAUA--ND/2239130)) for the OBDH total current consumption.

## Power Analysis

The OBDH power budget was splitted on static and dynamic. The static consumption refers to components and features that will be always on or do not change its consumption profile over the time. The dynamic consumption refers to components and features that has a variable consumption, according the satellite status or mission needs. So we can infers that the static budget will be used to estimate the basic/normal operation power consumption and the dynamic budget can be used together to estimate the mean and peak power consumption.

The maximum estimated OBDH static power budget is approximately **0,11W**. Adding the dynamic power budget we get approximately **0,24W** of mean consumption and could reach **2,59W** in a peak. The value used to estimate the batteries capacity must be **0,24W**. The value used to estimate the voltage regulators and the power lines must be **2,59W**.


[Back to Top](https://github.com/floripasat/obdh/wiki/Hardware#)