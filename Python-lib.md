## Configuration
For communication you need serial port that connected to controller or controllers.
For Windows based system name looks like COM1, COM7, etc. Replace number according to you system.
On Linux based systems name looks like /dev/ttyUSB1 or /dev/ttyS1 depending USB-UART you using or hardware uart.
So for start communication you need to make client. Example for windows with usb-uart on COM7

```python
from pymodbus.client.sync import ModbusSerialClient as ModbusClient

client= ModbusClient(method = "rtu", port="COM7", stopbits = 1,
                     bytesize = 8, parity = 'N', baudrate= 115200,
                     timeout = 0.8 )
client.connect()
```

Before next step you need to know id of you controller. By default they all have id 1 but you can change it.

```python
M = X4Motor(client, id=id)
```

If no exception accrues motor connected. Now you can set up any parameters you need but to make it simply it's possible
to replace id with dict of parapets that you wont to set up. For example it can be load from json or hjson to dict. In this case _id_ must be in dict. By default it 1.

```python
import hjson

with open('config.json', 'r') as f:
     config = hjson.loads(f.read())
M = X4Motor(client, settings=config ) 
```

Before work with wheel you need to set up some limits and constants in controller to customized it for yous task.

`setMode(value)` or Mode in dict set up mode in which wheel will be work. PWM, Angle and Speed are available.

'setStepsPerMM` or _StepsPerMM_ in dict set up ratio between steps and dimension of steps. By default is 1. So it mean that 3840 steps is full turn. If it will be 71.06 1 step become 10 mm. If 7.106 1 step become 1 mm. It's usfull if you wont to forget about 3840 per full turn.

`setIlimit(value)` or _Ilimit_ in dict set up limitation of current from power supply. value is float in A.

`setVlimit(value)` or _V_min_ in dict set up minimum input voltage to prevent battery from full discharge and mosfeet driver from under voltage. Minimum 12, max 40

`TimeOut(value)` or _TimeOut_ in dict set up timeout in msec. If since last command elapsed time exceeded this limit all power part disabled. It use full for debug if you program hangup. By default it 0 that mean this future disabled.

`setReverse(value)` or _Reverse_ in dict set up reverse. It may be True or False. It use full to swap direction with out making negative value for this wheel.

`setPWM_Limit(value)` or PWM_Limit in dict setup PWM limit in any mode. Its use full for debugging robot to speed down and prevent mechanical damage if something go wrong. Max pwm is 1024, so for start 200-300 is good value, after testing increase value up to you needs.

`setPWM_inc_limit(value)` or _PWM_inc_limit_ in dict limits sharp pwm changes. By default it 0 that mean this future disabled. 

`setTempShutDown` or _TempShutDown_ in dict to set up temperature of shutdown.

`setAngle_PID_P(value)` or _Angle_PID_P_ in dict set up Angle P part of PID

`setAngle_PID_I(value)` or _Angle_PID_I_ in dict set up Angle I part of PID

`setAngle_PID_I_limit(value)` or Angle_PID_I_limit in dict setup saturation value for I part. 

`setSpeed_PID_P(value)` or _Speed_PID_P_ in dict set up Angle P part of PID

`setSpeed_PID_I(value)` or _Speed_PID_I_ in dict set up Angle I part of PID

`setSpeed_PID_I_limit(value)` or _Speed_PID_I_limit_ in dict setup saturation value for I part. 

Some examples of json for 6S 22V power.
```json5
{
      "id": 1,
      "Mode": "Angle",
      "PWM_Limit" : 200, //increase if its to slow
      "PWM_inc_limit" : 2, //increase if its reacts to slow
      "I_limit": 5.0, 
      "V_min": 12.0, 
      "Angle_PID_P" : 100,
      "Angle_PID_I" : 1,
      "StepsPerMM": 71.06,
      "TimeOut" : 1000,
      "TempShutDown" : 75,
      "Reverse": 0
    }
```
You can save setting to flash, but better to load them every time at startup.
`save2flash()` - saves to flash. But remember only 10k times it's available.

To change modbus id call `setID(newid)` and then `save2flash()`. If you don't save to flash it wouldn't save after power off.

## Reading and write data

Library have a few methods to get data from controller.

`dstep` - it's property, when read - gets distance since last read. when write sets increment since last write.

`step` - like dstep but read and write absolute position

`mode` - get and set working mode

`speed` - get real speed and set speed

`pwm` - get current pwm and set pwm

## Read data

`error` - get current error. reading clears error flags.

`release()` - disable motor power part. Encoder still working.

`readV()` - get current voltage in power line. Answer in volts.

`readI()` - get current current in power line. Answer in amps.

## Write data

`setTimeout()` - sets timeout after which release will be called.

`setTempShutDown(value)` - set temperature shutdown

`setIlimit(value)`  - set current limit

`setVlimit(value)` - set voltage limit