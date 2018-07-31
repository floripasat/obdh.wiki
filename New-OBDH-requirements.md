## Requirements OBDH Software

*Legend:*
*- M: Must Have*
*- S: Should Have*
*- C: Could Have*
*- W: Won't have*

### **Table of Contents**

### [*1. Boost*](https://github.com/floripasat/obdh/wiki/Software#boot)

### 1. Boost

<a id="1.1"/> 1.1 The Boost routine must be the first routine when the OBDH is turned on.

<a id="1.2"/> 1.2 The Boost shall have the following structure [click here](https://github.com/floripasat/obdh/wiki/Software-diagrams#boot)

#### <a id="1.3"/> 1.3 Setup Hardware:

<a id="1.3.1"/> 1.3.1 The setup Hardware routine shall be able to configure and incialize all the hardware modules of the OBDH microcontroler.

<a id="1.3.2"/> 1.3.2 The setup hardware  shall configure and incialize the following modules: [click here](https://github.com/floripasat/obdh/wiki/Software-diagrams#setup-hardware)

<a id="1.3.3"/> 1.1.3 The internal and external watchdog timer should have the following behavior: [click here](https://github.com/floripasat/obdh/wiki/Software#watchdog-configuration)

<a id="1.3.4"/> 1.1.3 he Clock of the system should have the following behavior: [click here](https://github.com/floripasat/obdh/wiki/Software#clocks-configuration)

<a id="1.3.5"/> 1.1.3 The Serial interface should have the following behavior: [click here](https://github.com/floripasat/obdh/wiki/Software#serial-interfaces-configuration-i2c-spi-uart)

<a id="1.3.6"/> 1.1.3 The ADC module should have the following behavior: [click here](https://github.com/floripasat/obdh/wiki/Software#adc-configuration)

<a id="1.3.7"/> 1.1.3 The GPIO must be set as follows: [click here](https://github.com/floripasat/obdh/wiki/Software#other-gpio-configuration)
