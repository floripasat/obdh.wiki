# Power-on OBDH
1. Connect a voltage source: positive lead in any of pins H1-45 and H1-46 of PC104 header and negative lead in any "GND" pin of PC104 header
1. Configure the voltage source to 3.3 V and the maximum current source to 35 mA
1. Power-on the supply channel and verify if a green LED goes on and a orange LED start to blink. If thats occurs, the power-on is done

# Toolchain setup
1. Download and install Code Composer Studio: http://processors.wiki.ti.com/index.php/Download_CCS
Instructions for Linux environment: http://processors.wiki.ti.com/index.php/Linux_Host_Support_CCSv7
1. Select package: MSP430 Ultra Low Power MCUs 
1. After installed, open and update CCSv7: Help->Check for Updates->Select All-> Update.. / Restart
1. Add the project compiler version: CCS->Help->Install New Software->Work with: All available sites->Disable 'Show only latest version'->Check TI Compoler Updates: MSP430 Compiler Tools 16.6.0 ->Finish/Install/Restart
1. Clone this repository: https://github.com/floripasat/obdh.git
1. Import source project into CCSv7: 
    1. File->Import->Code Composer Studio->CCS Projects
    1. Select the source folder: obdh/firmware 
    1. Leave 'Copy projects into workspace' unchecked

# Build and Upload
1. Take the OBDH board and a MSP-FET (Logical Programmer), then connect the JTAG header at the OBDH (white wire is VCC). After this, connect the USB wire at the computer
1. With the source code opened in the CCS, click in the debug button

  