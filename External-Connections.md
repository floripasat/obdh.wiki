The OBDH has a total of 13 connectors:
* 1 for the [PC104 interface](https://github.com/floripasat/documentation/wiki/PC104-Pin-Distribution)
* 3 for solar panels (only the 3 that have magnetorquers, 1 of each axis)
* 1 for the Antenna Deployer
* 1 three way jumper to select the power supply source (PC104 or JTAG)
* 1 three way jumper to select the reset source (External Watchdog Timer or JTAG)
* 3 for debug purpose (1 SPI, 1 I<sup>2</sup>C and 1 UART)
* 1 for the JTAG programming interface

The connectors are highlighted in the image below:

![](https://github.com/floripasat/obdh/blob/master/images/obdh_v2_3d_external_connections.png)


# PC104
[PC104](https://pc104.org/hardware-specifications/pc104/) is a bus standard for embedded systems. It specifies dimensions, number of pins, location of holes, electrical characteristics, etc. The OBDH connections over PC104 interface is shown in the figure below:

![PC104](https://github.com/floripasat/obdh/blob/master/images/OBDH%20-%20PC104.svg)

