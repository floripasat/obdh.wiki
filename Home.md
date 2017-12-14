# FloripaSat OBDH Wiki

The FloripaSat OBDH (On-Board Data Handling) is one of the 3 boards developed for FloripaSat Cubesat Mission. The OBDH module is responsible to synchronize actions and the data flow between other modules (ie. EPS, Payloads) and the Earth segment. It packs the generated data into data frames and transmit back to Earth through TT&C module, or stores it on a non-volatile memory, for later retrieval. Commands sent from Earth segment to the cubesat will be received by the [TT&C](https://github.com/floripasat/ttc/wiki) module and forwarded to OBDH, which takes the appropriate action or forward them to the responsible module, which allows direct communication from Earth to specific Payloads. The below figure shows the 3D model of the Engineering Model.

![OBDH Engineering Model board](https://github.com/floripasat/obdh/blob/master/images/obdh-wiki.png)

## Functionality

* Time tracking (since boot)
* Antenna Deployment Control
* Data acquisition:
    * OBDH Temperature
    * OBDH Power Bus Voltage and Current
    * Inertial Measurement Units (embedded on OBDH board)
    * EPS Module data
    * Sun sensor (located in the Solar Panels)
    * Payloads data
* Data Storage in a Non-volatile memory
* Receive and process Telecommands from Earth segment
    * Public commands (read-only)
    * Restricted commands (read-write/control)
    * Special hibernate command (Public)
* Send stored data to Earth segment

For more information about OBDH module please see the pages:

* [Hardware](https://github.com/floripasat/obdh/wiki/Hardware)
* [Software](https://github.com/floripasat/obdh/wiki/Software)
* [Tutorials](https://github.com/floripasat/obdh/wiki/)


Visit the [FloripaSat Project site] <https://www.floripasat.space>

Source code <https://github.com/floripasat/obdh>
