## Welcome to the fortune-controls wiki!

<img src="motor_promo_eng_web.jpg" width="700">


**Fortune motor** is powerful high resolution solution for robotics and mechanical applications.
Kit contains 6.5 inch wheel and controller.

**The outstanding feature** of this wheel is that we find way to build in incremental encoder with 3840 counts per full turn. That means that we use only 5 wires from encoder and 3 power wires from coils. No external shafts and encoders requires. 

**All of the sensor management and position control** is handled by the servo's built-in micro-controller. This distributed approach leaves your main controller free to perform other functions.

Each controller has the ability to track its speed, temperature, wheel position, voltage, and load. Implemented PID control algorithm used to maintain shaft position can be adjusted individually for each wheel, allowing you to control the speed and strength of the motor's response.

All series servos use from 12v up to 40v working voltage, so it can used with 4-9S Lipo batteries

To achieve industrial standers we select RS485 for communication. It's simple and can be easily controlled by arduino and raspberry pi but strong enough for high noise environment.

There 3 different algorithms can be selected to control wheel
1. PWM, like standard brushed DC motor
2. Angle PID control, like standard industrial servo motor from CNC machines
3. Speed PID control, based on angle control to calculate speed


## To start work you need
1. Configure modbus id
2. Write you oun json config or take preset.
3. Start with example code and enjoy it!


## Intro divided in to parts
1. [[Electrical connection|Electric connection]]
2. [[Utils tools|Utils tools]]
3. [[Using python lib for control|Python lib]]
4. Low level cominucation describe modbus registers behevior.
5. Examples of building robots using this kit