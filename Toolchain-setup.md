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