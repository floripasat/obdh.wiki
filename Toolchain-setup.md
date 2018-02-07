This tutorial is a reference to install and setup the Code Composer Studio (CCS), a necessary tool for use and change the OBDH software. Also, it allows to import and open the project, leaving it ready for use.

### Download
The CCSv7.0.0 can be downloaded [here](http://processors.wiki.ti.com/index.php/Download_CCS).

### Install
After downloaded, start the install process. For the OBDH, only the `MSP430 Ultra Low Power MCUs` package is necessary.
More instructions for Linux environment, click [here](http://processors.wiki.ti.com/index.php/Linux_Host_Support_CCSv7).

### Update
After finished, open the CCS and follow this steps to update: 

`Help -> Check for Updates -> Select All -> Update.. / Restart`

Next, update the project compiler version: 

`CCS -> Help -> Install New Software -> Work with: All available sites -> Disable 'Show only latest version' -> Check TI Compiler Updates: MSP430 Compiler Tools 16.6.0 -> Finish/Install/Restart`

### Import the OBDH project 
Clone [this repository](https://github.com/floripasat/obdh.git). After this, import the source project into CCS: 

`File -> Import -> Code Composer Studio -> CCS Projects -> Select the source folder: obdh/firmware -> Leave 'Copy projects into workspace' unchecked / Finish`