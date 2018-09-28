Download [max7219.py](https://github.com/mcauser/micropython-max7219/blob/master/max7219.py).

Copy file with `ampy`:
```
sudo ampy -b 115200 -p /dev/ttyUSB0 put max7219.py
```

Connect
* `mosi=din=D23` (master out, slave in)
* `clk=D18` (clock)
* `cs=D27` (cable select)
* `miso` is not in use

```python

import max7219
import time
from machine import Pin, SPI
spi = SPI(-1, 10000000, miso=Pin(19), mosi=Pin(23), sck=Pin(18))
display = max7219.Matrix8x8(spi, Pin(27), 4)

display.brightness(15)
display.fill(0)
display.text('1234',0,0,1)
display.show()
```

For fun

```python
def write(display, text):
    display.fill(0)
    display.text(text, 0, 0, 1)
    display.show()
    return display

import time
for i in range(10):
    for j in range(10):
        for k in range(10):
            for l in range(10):
                text = '{}{}{}{}'.format(i,j,k,l)
                write(display, text)
                time.sleep(0.1)
```
