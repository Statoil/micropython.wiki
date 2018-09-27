
[Product page](https://www.aliexpress.com/item/YX5300-UART-Control-Serial-MP3-Music-Player-Module-For-Arduino-AVR-ARM-PIC-CF/32661368166.html?spm=a2g0s.9042311.0.0.27424c4dBJ4rK0)

https://github.com/mlupo/micropython-yx5300/blob/master/yx5300.py

uart = UART(2, baudrate=9600, rx=32, tx=25, timeout=10)
import yx5300 as cmd