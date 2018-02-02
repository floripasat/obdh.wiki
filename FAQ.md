**1. Why have an external Watchdog timer? Why it have a voltage monitor?**  
The OBDH has an external Watchdog timer, that cause a reboot if the main execution exceed 1 second, to work in redundancy with the microcontroller one. In addition to this function, the external Watchdog has a voltage monitor to ensure that the OBDH is working above a 2.6V offset. This constraints consists in a strategy to avoid deadlocks (software lock in some code stretch) and ensure correct data interpretations.

2. Why IMU is important and why use 2 of them?   
This is so important to capture the information about the cubesat's rotation, the gravity and magnetic fields, using accelerometer, gyroscope and magnetometer. Its use 2 for redundant readings. (incluir controle de atitude)

3. Why count the time? How we do that?  
To know the seconds and minutes to do:
* 1 measurement every 10 seconds of: microcontroller internal temperature, microcontroller supply voltage and supply current;
* 1 measurement every 1 second of IMU Data;
* 1 measurement every 30 seconds of Solar Panels.  
The counter will increment each time that a minute was completed in power on mode and this will stored in the Memory Segment B of MSP430. (45 minutes until antenna deployment. Contador salvo em endereços sequenciais)

4. Why store data in a Non-volatile memory? How bigger that should be?  
Is used to retain a large amount of data (usually by the entire satellite) and prevent loss in the event of a reboot. The size is 2 GB of SD CARD. (o tamanho não é tão importante. O importante é que os dados são salvos cíclicamente após a memória encher, o que permite que ela nunca "estoure". O tamanho só é relevante para calcular a duração da retenção dos dados. por exemplo, 2GB são suficientes para manter salvos os dados dos ultimos 40 dias. 1GB -> 20 dias)

5. How do we send data to Ground Stations? 
First of all, after the hibernation (45 minutes after deployment), the antenna need to be deployed. To make it possible, OBHD should execute the deployment sequence that consists in arm the system, deploy each monopole, make sure the deployment and report the antennas status. 

6. Why we are using a RTOS? What is RTOS?

7. Which protocols are used to make the communications with EPS and TT&C?
The protocol used is I2C.

8. What is a shutdown mode? How it is done?
Is a public command to cease the downlink transmissions for 24 hours. This works when someone send to satellite the command of shutdown.

9. Why are we using msp430?

10. What is OBDH?

11. What is OBDH for?

12. How much data can be stored in memory? How many days of data?

13. What failure proof techniques are in OBDH? How they work?
