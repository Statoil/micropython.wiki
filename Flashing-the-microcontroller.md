If you have Linux, you can run
```bash
pip install esptool picocom adafruit-ampy
```
which is used for flashing, communication and copying files, respectively.

## Flashing the device

To flash the device, we use `esptool`:
```
sudo esptool.py --port /dev/ttyUSB0 --chip esp32 erase_flash
sudo esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash -z 0x1000 esp32-20180926-v1.9.4-575-g6ea6c7cc9.bin
```


## Communicating with the controller

To set up communication, we use `picocom`:
```
sudo picocom -b115200 /dev/ttyUSB0
```

After that command, the following should display in the terminal:
```
$ sudo picocom -b115200 /dev/ttyUSB0
picocom v2.2

port is        : /dev/ttyUSB0
flowcontrol    : none
baudrate is    : 115200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        : 
omap is        : 
emap is        : crcrlf,delbs,

Type [C-a] [C-h] to see available commands

Terminal ready
```

Booting the device then adds additional output, which ends with
```
MicroPython v1.9.4-575-g6ea6c7cc9 on 2018-09-26; ESP32 module with ESP32
Type "help()" for more information.
>>> 
```

You now have a Python interpreter and can try to type `print('Hello, world!')`

```
>>> print('Hello, World!')
Hello, World!
>>> 
```
