For communication you need serial port that connected to controller or controllers.
For Windows based system name looks like COM1, COM7, etc. Replace number according to you system.
On Linux based systems name looks like /dev/ttyUSB1 or /dev/ttyS1 depending USB-UART you using or hardware uart.
So for start communication you need to make client. Example for windows with usb-uart on COM7

`from pymodbus.client.sync import ModbusSerialClient as ModbusClient`

```
client= ModbusClient(method = "rtu", port="COM7", stopbits = 1,
                     bytesize = 8, parity = 'N', baudrate= 115200,
                     timeout = 0.8 )
client.connect()
```

Before next step you need to know id of you controller. By default they all have id 1 but you can change it.

`M = X4Motor(client, id=id)`

If no exception accrues motor connected. Now you can set up any parameters you need but to make it simply it's possible
to replace id with dict of parapets that you wont to set up. For example it can be load from json to dict.

```
with open('config.json', 'r') as f:
     config = json.loads(f.read())
M = X4Motor(client, settings=config ) 
```

`setIlimit(value)` or _Ilimit_ in dict set up limitation of current from power supply. value is float in A.



Before work with wheel you need to set up some limits and constants in controller to customized it for yous task.
