To make configuration easy we have util. 
To run it you need to have python 3.7 on your system.
It use full for update firmware and change modbus id

To save firmware use `python3 flasher.py a 2 R COM5 \path\to\save\hex`

Were 2 after _a_ is modbus id of controller, _R_ - means read, COM5 or /dev/ttyUSB0 - path to serial port and the last is path to write file.


To update firmware use `python3 flasher.py a 2 W COM5 \path\to\new\hex`

Where _a_ 2 - modbus id, _W_ - write. COM5 or /dev/ttyUSB0 - path to serial port. Erease done automaticali only for used flash pages.

To change modbus id use `python3 flasher.py a 2 i 3 I COM5 `

Whare _a_ 2 - old modbus id, _i_ 3 - new modbus id, _I_ means deal with modbus id. COM5 or /dev/ttyUSB0 - path to serial port
