## Power-on OBDH
1. Connect a voltage source: positive cable to the pins H1-45 or H1-46 (labeled R_OBDH/Transc/SP) of PC104 header and negative cable in any "GND" pin of PC104 header
1. Configure the voltage source to 3.3 V and the maximum current source to 35 mA
1. Power-on the supply channel and verify if a green LED goes on and a orange LED start to blink. If thats occurs, the power-on is done

## Toolchain setup
1. Download and install Code Composer Studio: http://processors.wiki.ti.com/index.php/Download_CCS. Instructions for Linux environment: http://processors.wiki.ti.com/index.php/Linux_Host_Support_CCSv7
1. Select package: MSP430 Ultra Low Power MCUs 
1. After installed, open and update CCSv7: Help->Check for Updates->Select All-> Update.. / Restart
1. Add the project compiler version: CCS->Help->Install New Software->Work with: All available sites->Disable 'Show only latest version'->Check TI Compiler Updates: MSP430 Compiler Tools 16.6.0 ->Finish/Install/Restart
1. Clone this repository: https://github.com/floripasat/obdh.git
1. Import source project into CCSv7: 
    1. File->Import->Code Composer Studio->CCS Projects
    1. Select the source folder: obdh/firmware 
    1. Leave 'Copy projects into workspace' unchecked

## Build and Upload
1. Follow the [Power-On steps](https://github.com/floripasat/obdh/wiki/Tutorials#power-on-obdh)
1. Connect the OBDH board with a MSP-FET (Logical Programmer) and plug it in the computer
1. With the project opened in the CCS, click in the Debug button (green bug icon) or press F11


  