To make configuration easy we have util. 
To run it you need to have python 3.7 on your system.
Also `pymodbus, coloredlogs` library's are required to run script.
It use full for update firmware and change modbus id

To save firmware use `python3 flasher.py COM5 R -f \path\to\save\hex -a 2`

Were COM5 or /dev/ttyUSB0 - path to serial port and the last is path to write file. `R` - means read. `-f` - path to file, `-a` - modbus address or id.

To update firmware use `python3 flasher.py COM5 W -f \path\to\new\hex -a 2`

Where `W` - means write.

To change modbus id use `python3 flasher.py COM5 I -a 2 -i 3`

Where `-a 2` - old modbus id, `-i 3` - new modbus id, `I` means deal with modbus id. Changes saves to flash.

## Load Configuration of motor
`python3 configloader.py COM5 W -f \path\to\save\config.npy -a 2`
Were COM5 or /dev/ttyUSB0 - path to serial port and the last is path to write file. `W` - means write. `-f` - path to file, `-a` - modbus address or id.