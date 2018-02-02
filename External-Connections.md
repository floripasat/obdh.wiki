The OBDH has a total of 13 connectors:
* 1 for the [PC104 interface](https://github.com/floripasat/documentation/wiki/PC104-Pin-Distribution)
* 3 for [solar panels](https://github.com/floripasat/obdh/wiki/External-Connections#solar-panels-interface) (only the 3 that have magnetorquers, 1 of each axis)
* 1 for the [antenna deployer](https://github.com/floripasat/obdh/wiki/External-Connections#antenna-deployer)
* 1 three way [jumper](https://github.com/floripasat/obdh/wiki/External-Connections#jumper-power-supply-source) to select the power supply source (PC104 or JTAG)
* 1 three way [jumper](https://github.com/floripasat/obdh/wiki/External-Connections#jumper-reset-source) to select the reset source (External Watchdog Timer or JTAG)
* 3 for [debug purpose](https://github.com/floripasat/obdh/wiki/External-Connections#debug-connectors) (1 SPI, 1 I<sup>2</sup>C and 1 UART)
* 1 for the [JTAG](https://github.com/floripasat/obdh/wiki/External-Connections#jtag) programming interface

The connectors are highlighted in the image below:

![](https://github.com/floripasat/obdh/blob/master/images/obdh_v2_3d_external_connections.png)


# PC104
[PC104](https://pc104.org/hardware-specifications/pc104/) is a bus standard for embedded systems. It specifies dimensions, number of pins, location of holes, electrical characteristics, etc. The OBDH connections over PC104 interface is shown in the figure below:

![PC104](https://github.com/floripasat/obdh/blob/master/images/OBDH%20-%20PC104.svg)

# Solar Panels interface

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

# Antenna Deployer

As the OBDH is responsible for deploy the antenna, an connector has been placed in the board to communicates directly with the antenna's opening system. The connector and the pins are listed below:

![Antenna Connector](https://github.com/floripasat/obdh/blob/master/images/obdh_antenna-connector.png)

| Number | Name               | Description                            |
|:------:|--------------------|----------------------------------------|
|    1   | VCC_3V3_Deployment | 3v3 voltage source                     |
|    2   | VCC_3V3_Deployment | 3v3 voltage source                     |
|    3   | I2C2_SDA           | Antenna serial data line               |
|    4   | I2C2_SCL           | Antenna Serial clock line              |
|    5   | ANTENNA_DEBUG      | Extra GPIO for antenna microcontroller |
|    6   | GND                | Ground                                 |

# Jumper power supply source

The OBDH can be supplied in two ways, JTAG or PC104, by switching a jumper. This was useful for the development and integration phase. 

![Jumper Power Supply](https://github.com/floripasat/obdh/blob/master/images/obdh_jumper_power_supply.png)

| Number | Name  | Description           |
|--------|-------|-----------------------|
| 1      | PC104 | VCC source from PC104 |
| 2      | JTAG  | VCC source from JTAG  |

# Jumper reset source

In the same way, the reset source can be switched for JTAG and the external watchdog.

![Jumper Reset Source](https://github.com/floripasat/obdh/blob/master/images/obdh_jumper_reset_source.png)

| Number | Name  | Description                         |
|--------|-------|-------------------------------------|
| 1      | JRST  | Reset source from JTAG              |
| 2      | WDRST | Reset source from external watchdog |

# Debug Connectors

Debug connectors allow easy access to some communication channels. These spots are listed below:

![Debug Connectors](https://github.com/floripasat/obdh/blob/master/images/obdh_debug-connectors.png)

**P3**

| Number | Name     | Description          |
|--------|----------|----------------------|
| 1      | UART0_TX | Debug serial TX line |
| 2      | UART0_RX | Debug serial RX line |
| 3      | WDI_EXT  | Watchdog pulse pin   |
| 4      | GND      | Ground               |

**P4**

| Number | Name     | Description             |
|--------|----------|-------------------------|
| 1      | I2C1_SDA | Imu's Serial data line  |
| 2      | I2C1_SCL | Imu's Serial clock line |

**P5**

| Number | Name      | Description                |
|--------|-----------|----------------------------|
| 1      | SPI1_CLK  | Memories Serial clock line |
| 2      | SPI1_MISO | Memories Read data line    |
| 3      | SPI1_MOSI | Memoreis Command data line |

# JTAG

The JTAG interface is the main channel between the OBDH board and the Developer. Using the Texas Instruments Programmer and Debugger (MSP-FET), it is possible to send the software developed in the Code Composer Studio (the Texas Instruments IDE) to the OBDH microcontroller through this JTAG interface. 

![JTAG](https://github.com/floripasat/obdh/blob/master/images/obdh_jtag_interface.png)

| Number | Name     | Description            |
|--------|----------|------------------------|
| 1      | TDO      | Test Data Output       |
| 2      | VCC_JTAG | 3v3 voltage source     |
| 3      | TDI      | Test Data Input        |
| 4      |          |                        |
| 5      | TMS      | Test Mode Select Input |
| 6      |          |                        |
| 7      | TCK      | Test Clock             |
| 8      | TEST     | Test Pin               |
| 9      | GND      | Ground                 |
| 10     |          |                        |
| 11     | RST      | JTAG Reset             |
| 12     | UART0_TX | Serial TX              |
| 13     |          |                        |
| 14     | UART0_RX | Serial RX              |


