The OBDH board has a MSP430 microcontroller that manages the others sub-modules in the board. This page describes the developed software for this device.

The programming language used is C. All software was developed in the [Code Composer Studio](http://www.ti.com/tool/ccstudio) IDE (a.k.a. CCS). To learn more about how to install and configure CCS go to the [Toolchain Setup](https://github.com/floripasat/obdh/wiki/Toolchain-setup) page.

OBDH module has to do many tasks, such interfacing peripherals and other MCUs, over distinct protocols and time requirements. Because of that, it needs a Real Time Operating System to assure that it will deal with its deadlines, even under a fault in some task routine. The RTOS chosen is [FreeRTOS](http://www.freertos.org/) (v9.0.0), since it is designed for embedded systems and it was already validated in space applications.

The software was made to have some abstraction layers. This is reached using drivers to manage internal peripherals, such as GPIO, watchdog timers, timers, clocks, USCIs and ADCs. The following figure shows the software architecture.

![OBDH Software Topology](https://github.com/floripasat/obdh/blob/master/images/obdh_software_topology.png)


## Software flow
1. Setup Hardware
    1. Watchdog configuration
    1. Clocks configuration
    1. Serial Interfaces Configuration (I<sup>2</sup>C, SPI, UART)
    1. Other GPIO configuration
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


## Operating System

FreeRTOS task scheduler can be setup to work in preemptive or cooperative mode. For OBDH, the preemptive mode was chosen. In preemptive mode a task can be interrupted in the middle of it execution, because a OS event, for instance. In cooperative mode a task just leave the processor when it finishes it execution. Other way is if a task request to leave the processor. "Leave the processor" means stop to use it, which let it free to another tasks. When the processor is free, the next task to use it is the next in a queue, ordered by its priorities. So, the most important tasks may be at the beginning of the queue. This allows us to overweight the mandatory jobs, to assure that a fault in a less relevant task do not compromise the mission. When a task be ready again to executes, it is putted in the queue, according its priority.

## Tasks

## Software Diagrams

## Software Reference