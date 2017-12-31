Welcome to the sailing-autopilote-arduino wiki!

The purpose of this project is to make a DIY autopilot for sailing boat.
### Hardware : 
* 2 arduino mini
* 1 IMU BNO 055
* 1 DC Motor driver
* 1 Liquidcrystal LCD (20x4) I2C
* 5 buttons

### Arduino No 1 is dedicated to
* manage menu
* detect action on button
* print information on LCD
* send parameters to the second arduino

### Arduino No 2 is dedicated to
* calibrate the IMU
* save/recall calibrating informations to Eprom
* get information from IMU
* get paramters from Arduino 1
* compute PID asservissement
* send data to Motor driver



 