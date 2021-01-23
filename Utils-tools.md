## Firmware structure
Bootloader (can't be updated) -> Firmware (can be updated from server) -> Settings (can be updated by user)

To update last two items we have x4.py python util. It can list available firmware, flash firmware, change modbus id and other settings.

To get help use `python x4.py -h`

## Scan devices on bus
Make sure, that you haven't devices with same id. If you have got more than one new controllers please disconnect all except one. Program id different then 1 and less than 240.

To start scan use `python x4.py scan /dev/ttyUSB0 `. Replace `/dev/ttyUSB0` with your rs485 connection interface.

## Program device id on bus
To change modbus it use `python x4.py settings /dev/ttyUSB0 -n 1 -m 10` where 1 old id and 10 is new one id. 

## Firmware update
We moved from files and move all staff to clouds. Now customers have access to all firmwares. All software protected by AES encryption and double checks CRC. No more files with firmwares, only access to internet required for update. 

### List available firmware
To get list use `python x4.py list /dev/ttyUSB0 -n 10` where 10 is modbus id to deal with. Change it according your id table. 

You will see available list of firmware on server with description.


### Flash firmware
To flash use `python x4.py update /dev/ttyUSB0 -n 10 -f f2 -r`. Wich means flash firmware named f2 to id 10 and run (-r) it. Change this parameters for you configuration.

## Calibration
To get better we save all calibration information on server. We work on this that why this part move to server. You get latest data processing. 
To calibrate your motor make sure that it free turning without any force. Select pwm according 12V-150 pwm, 24v-75 pmw, 32v - 50 pwm.
To run calibration use  `python x4.py calibrate /dev/ttyUSB0 -n 10 -p 75 -l` 75 is pwm. -l save it to flash. Do not use to high values it will produce to high current. 


