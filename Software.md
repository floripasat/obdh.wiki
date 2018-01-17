The OBDH board has a MSP430 microcontroller that manages the others sub-modules in the board. This page describes the developed software for this device.

The programming language used is C. All software was developed in the [Code Composer Studio](http://www.ti.com/tool/ccstudio) IDE (a.k.a. CCS). To learn more about how to install and configure CCS go to the [Toolchain Setup](https://github.com/floripasat/obdh/wiki/Toolchain-setup) page.

OBDH module has to do many tasks, such interfacing peripherals and other MCUs, over distinct protocols and time requirements. Because of that, it needs a Real Time Operating System to assure that it will deal with its deadlines, even under a fault in some task routine. The RTOS chosen is [FreeRTOS](http://www.freertos.org/) (v9.0.0), since it is designed for embedded systems and it was already validated in space applications.

The software was made to have some abstraction layers. This is reached using drivers to manage internal peripherals, such as GPIO, watchdog timers, timers, clocks, USCIs and ADCs. The following figure shows the software architecture.

![OBDH Software Topology](https://github.com/floripasat/obdh/blob/master/images/obdh_software_topology.png)

# Software flow
1. Boot
    1. Setup Hardware
        1. Watchdog configuration
        1. Clocks configuration
        1. Serial Interfaces configuration (I<sup>2</sup>C, SPI, UART)
        1. ADC configuration
        1. Other GPIO configuration
    1. Update the reset counter and reset cause
    1. Restore the time counter
2. Deploy antenna
3. Create tasks
    1. Store data
    1. Ground Communications
    1. Housekeeping
    1. Reset Watchdog timers
    1. IMU interface
    1. Solar panels interface
    1. EPS interface
    1. TTC interface
    1. Payload 1 interface
    1. Payload 2 interface
4. Start scheduler

# Boot

## Setup Hardware

### Watchdog configuration
### Clocks configuration
### Serial Interfaces configuration (I<sup>2</sup>C, SPI, UART)
### ADC configuration
### Other GPIO configuration

##  Update the reset counter and reset cause
##  Restore the time counter

# Operating System

FreeRTOS task scheduler can be setup to work in preemptive or cooperative mode. For OBDH, the preemptive mode was chosen. In preemptive mode a task can be interrupted in the middle of it execution, because of an OS event, for instance. In cooperative mode a task just leave the processor when it finishes it execution. Other way is if a task request to leave the processor. "Leave the processor" means stop to use it, which let it free to another tasks. When the processor is free, the next task to use it is the next in a queue, ordered by its priorities. So, the most important tasks may be at the beginning of the queue. This allows us to overweight the mandatory jobs, to assure that a fault in a less relevant task do not compromise the mission. When a task be ready again to executes, it is putted in the queue, according its priority.

# Tasks

The next subsections describe the functionality and behavior of each OBDH's task. They are arranged in order of priority, in the RTOS context, from highest to lowest.

## Reset Watchdog timers

A strategy to avoid a deadlock (software lock in some code stretch) 2 watchdog is used: 1 internal and 1 external. This task will run periodically and reset the watchdog timers, so, if a lock occurs, the timer reset will not happen, the counter will overflow and the watchdog will reset the MCU. There are 2 watchdog to bring redundancy for the system.

## Ground Communications

Handle the ground-space communications. To transmit, assemble the data (sensors data, current time, reset events, received messages, peripheral status, among others) and send, over SPI protocol, to the radio transceiver. In a reception, decodes the payload of the packet, verify its authenticity and operates according the received command.

## Housekeeping

This task is responsible to maintain the proper functioning of the OBDH. Its functions are listed below:
* Read the MSP's internal sensors. The internal temperature sensor, the supply voltage and the current consumption is read over the internal ADC;
* Read system status: verify if the communication with EPS, Beacon, Payloads, IMUs and Memories are working, read the reset counter and last reset cause and read the clocks fault flags;
* Update the time counter;
* Count the time to return to Normal Mode after receiving a Shutdown Command;
* Do a periodic reset (every 12 hours).

## Store data

To avoid that a reset causes lost of data, the data persistence is made on a non-volatile memory. Then (in Ground Communications task) this data could be sent over downlink. The connection with the non-volatile memory is over a SPI interface. This task read the data sent from other tasks over message queues. 

## EPS interface

This task is responsible to trade messages with the EPS module. This communication is done over I<sup>2</sup>C protocol. The purpose of this message could be: sensors data trading, notify to each other about its current status, do handshaking about some necessary shutdown, among others integration commands.

## Beacon interface

This task is responsible to trade messages with the Beacon module. This communication is done over SPI protocol, implemented in software. The purpose of the messages could be: send some data to be transmitted along Beacon signal, warn Beacon MCU about a Shutdown command or request antenna usage.

## IMU interface

Read the 2 on-board IMUs. Each IMU has a 3-axis Accelerometer, 3-axis Gyroscope, 3-axis Magnetometer and 1 temperature sensor. This data is necessary to allow the Attitude Control in ADCS module. The both IMU are in an I<sup>2</sup>C bus.

## Solar panels interface

Read the solar panels sensors over a SPI interface. Each solar panel (there are 3 interfaces at all) have an 1-axis gyroscope, a sun sensor and a temperature sensor.

# Software Diagrams

<insert main flowchart>

<insert a flowchart for each task>

# Software Reference

<insert link to site/doxygen>