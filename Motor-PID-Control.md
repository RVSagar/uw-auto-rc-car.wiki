# This page is an introductory to the PID control of the motors used in our RC car.

The motors used in our car are FIT0520 DC geared motors. An encoder is attached to the end of the motors which is used to measured speed and the distance traveled by the car in our application.

To test run the motors and see the outputs of the speed of the car, one can connect the motors to the arduino with the DFROBOT Quad Motor Driver Shield. Figure 1 shows the pins on the motor.
Figure 1: ![](https://image.dfrobot.com/image//data/FIT0520/FIT0520(0521,0522)pinmap.png)
In order to control the motors, we need to wire the motors to the Arduino Board (with the Quad Motor Driver Shield attached on top) with the following pins:
      encoder0pinA = 2; //Encoder0 A pin --> digital pin 2 on Arduino
      encoder0pinB = A0; //Encoder0 B pin --> analog pin A0
      encoder1pinA = 9; //Encoder1 A pin --> digital pin 9
      encoder1pinB = 10; //Encoder1 B pin --> digital pin 10
      encoder2pinA = A4; //Encoder2 A pin --> analog pin A4
      encoder2pinB = A5; //Encoder2 B pin --> analog pin A5
      encoder3pinA = A2; //Encoder3 A pin --> analog pin A2
      encoder3pinB = A3; //Encoder3 B pin --> analog pin A3

After successfully wiring the motors, we upload the code and open the serial monitor where we will be getting outputs of the speeds of the four motors. It will look something like this:
motor 0: 2.77 motor 1: 2.61 motor 2: 2.69 motor 3: 2.63
motor 0: 2.77 motor 1: 2.80 motor 2: 2.57 motor 3: 2.78
motor 0: 2.77 motor 1: 2.73 motor 2: 2.67 motor 3: 2.78
motor 0: 2.77 motor 1: 2.61 motor 2: 2.85 motor 3: 2.66
...
The target speed of the car is predetermined by the user as a data variable. Initially, the speed is set to be 3 m/s, but the value could be changed based on the performance requirement. In addition, there are three numerical factors that are very important to the PID controller: Kp, Ki, Kd. These values are called PID gains. Changing the PID gains will result in change in the behavior of the system. A good strategy in tuning the PID gains is as follows:
  a) set all gains to zero
  b) increase the P gain until the response to a disturbance is steady oscillation
  c) increase the D gain until the the oscillations go away (i.e. it's critically damped)
  d) repeat steps 2 and 3 until increasing the D gain does not stop the oscillations
  e) set P and D to the last stable values
  i) increase the I gain until it brings you to the setpoint with the number of oscillations desired (normally   zero but a quicker response can be had if you don't mind a couple oscillations of overshoot)

Voila! You have just tested your own PID controller. :)