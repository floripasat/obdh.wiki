1. Why have an external Watchdog timer? Why it have a voltage monitor?  
The Watchdog is to perform a microcontroller reboot case the internal watchdog doesn't work. The reboot through the external Watchdog will happen if the microcontroller main execution exceed 1 second.  
It have a voltage monitor for the reason that microcontroller can't be less than 2.6 V. This voltage is because the sensors below 2.6 V can read wrong values.

2. Why IMU is important and why use 2 of them? 


3. Why count the time? How we do that?

4. Why store data in a Non-volatile memory? How bigger that should be?

5. How do we send data to Ground Stations? 

6. Why we are using a RTOS?

7. Which protocols are used to make the communications with EPS and TT&C?

8. What is a shutdown mode? How it is done?
