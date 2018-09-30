
[Product page: YX5300-UART-Control-Serial-MP3-Music-Player](https://www.aliexpress.com/item/YX5300-UART-Control-Serial-MP3-Music-Player-Module-For-Arduino-AVR-ARM-PIC-CF/32661368166.html?spm=a2g0s.9042311.0.0.27424c4dBJ4rK0)

Download `yx5300` module here: [yx5300.py](https://github.com/mlupo/micropython-yx5300/blob/master/yx5300.py)

```python
import yx5300 as cmd

RX = 32
TX = 25
uart = UART(2, baudrate=9600, rx=RX, tx=TX, timeout=10)
```
