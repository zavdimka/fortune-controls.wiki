Welcome to the fortune-controls wiki!

<img src="motor_promo_eng_web.jpg" width="700">



Fortune motor is powerful high resolution solution for robotics and mechanical applications.
Kit contains 6.5 inch wheel and controller.

**The outstanding feature** of this wheel is that we find way do build in incremental encoder with 3840 counts per full turn. That means that we use only 5 wires from encoder and 3 power wires from coils. No external shafts and encoders requires. 

All of the sensor management and position control is handled by the servo's built-in microcontroller. This distributed approach leaves your main controller free to perform other functions.


Each controller has the ability to track its speed, temperature, wheel position, voltage, and load. Implemented PID control algorithm used to maintain shaft position can be adjusted individually for each wheel, allowing you to control the speed and strength of the motor's response.

All series servos use from 12v up to 40v working voltage, so it can used with 4-9S Lipo batteries

There 3 different algorithms can be selected to control wheel
1. PWM, it's like standard brushed DC motor
2. Angle PID control, it's like standard industrial servo motor from CNC machines
3. Speed PID control, it's based on angle control to calculate speed


It's requires from 12 up to 35v power supply. 
ModBus RTU over RS485 is using for communication.
Intro divided in to parts
1. [[Electrical connection|Electric connection]]
2. Using python lib for control
3. Low level cominucation describe modbus registers behevior.
4. Examples of building robots using this kit