**1. Why have an external Watchdog timer? Why it have a voltage monitor?**  

The OBDH has an external Watchdog timer, that cause a reboot if the main execution exceed 1 second, to work in redundancy with the microcontroller one. In addition to this function, the external Watchdog has a voltage monitor to ensure that the OBDH is working above a 2.6V offset. This constraints consists in a strategy to avoid deadlocks (software lock in some code stretch) and ensure correct data interpretations.

**2. Why IMU is important and why use 2 of them?**

The IMU through a accelerometer, a gyroscope and a magnetometer captures important informations about the cubesat's rotation and the earth's gravity and magnetic fields. So, two imu's are used to have redundant readings and ensure accurate data. This data is useful to the Attitude Control and Determination System (ADCS).

**3. Why store data in a Non-volatile memory? How bigger that should be?**  

Since the main function of the satellite is to capture and send data, a non-volatile memory becomes crucial these data be retained until sent. Also, it is important to note that the size of this memory infers the amount of data that can be collected. Then, for a correct data storage, OBDH saves the data in memory in a cyclic way, i.e. when there is no more available space, the memory begins to overwrite the older data. For more details about de time to overwrite and the OBDH memory size, click [here](https://github.com/floripasat/obdh/wiki/Software#non-volatile-memory-organization).

Is used to retain a large amount of data (usually by the entire satellite) and prevent loss in the event of a reboot. The size is 2 GB of SD CARD. (o tamanho não é tão importante. O importante é que os dados são salvos cíclicamente após a memória encher, o que permite que ela nunca "estoure". O tamanho só é relevante para calcular a duração da retenção dos dados. por exemplo, 2GB são suficientes para manter salvos os dados dos ultimos 40 dias. 1GB -> 20 dias)

5. How do we send data to Ground Stations? 
First of all, after the hibernation (45 minutes after deployment), the antenna need to be deployed. To make it possible, OBHD should execute the deployment sequence that consists in arm the system, deploy each monopole, make sure the deployment and report the antennas status. 

6. Why we are using a RTOS? What is RTOS?
The time count is necessary for synchronize and coordinate the OBDH activities

7. Which protocols are used to make the communications with EPS and TT&C?
The protocol used is I2C.

8. What is a shutdown mode? How it is done?
Is a public command to cease the downlink transmissions for 24 hours. This works when someone send to satellite the command of shutdown.

9. Why are we using msp430?

10. What is OBDH?

11. What is OBDH for?

12. How much data can be stored in memory? How many days of data?

13. What failure proof techniques are in OBDH? How they work?
