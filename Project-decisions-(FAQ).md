 1. Why have an external Watchdog timer? Why it have a voltage monitor?  
The Watchdog is to perform a microcontroller reboot to redundant internal Watchdog (besides the MSP430). The reboot through the external Watchdog will happen if the microcontroller main execution exceed 1 second.  
It have a voltage monitor for the reason that microcontroller can't be less than 2.6 V. This voltage is because the sensors below 2.6 V can read wrong values.

2. Why IMU is important and why use 2 of them?   
IMU measure units in 9 axis inertial. Two from each one: accelerometer, gyroscope and magnetometer. This is so important to capture the information about the cubesat's rotation, the gravity and magnetic fields. Its use 2 for redundant readings. 

3. Why count the time? How we do that?  
To know the seconds and minutes to do:
* 1 measurement every 10 seconds of: microcontroller internal temperature, microcontroller supply voltage and supply current;
* 1 measurement every 1 second of IMU Data;
* 1 measurement every 30 seconds of Solar Panels.  
The counter will increment each time that a minute was completed in power on mode and this will stored Forstored in the Memory Segment B of MSP430.

4. Why store data in a Non-volatile memory? How bigger that should be?  
Is used to retain a large amount of data (usually by the entire satellite) and prevent loss in the event of a reboot. The size is 2 GB of SD CARD.

5. How do we send data to Ground Stations? 
First of all, after the hibernation (45 minutes after deployment), the antenna need operate the communication with Ground Station. To make it possible, OBHD want execute the deployment sequence that consists in arm the system, deploy each monopole, make sure the deployment and report the antennas status. The satellite have 4 monopoles antennas, two for VHF(145,9 MHz) and two for UHF(437,9 MHz).

6. Why we are using a RTOS? What is RTOS?

7. Which protocols are used to make the communications with EPS and TT&C?
The protocol used is I2C.

8. What is a shutdown mode? How it is done?
Is a public command to cease the downlink transmissions for 24 hours. This works when someone send to satellite the command of shutdown.