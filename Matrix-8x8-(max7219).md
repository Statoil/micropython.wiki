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

MISO = Pin(16)  # not in use -- master in slave out
MOSI = Pin(23)  # master out slave in
SCK  = Pin(18)  # clock
CS   = Pin(27)  # cable select

spi  = SPI(-1, 10000000, miso=MISO, mosi=MOSI, sck=SCK)
display = max7219.Matrix8x8(spi, CS, 4)

display.brightness(15)
display.fill(0)
display.text('1234', 0, 0, 1)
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


## Scrolling text

Scrolling text function:
```python
def scroll(text):
    WIDTH = 8*4
    x = WIDTH + 2
    while True:
        time.sleep(0.01)
        display.fill(0)
        x -= 1
        if x < - (8*len(text)):
            x = WIDTH + 2
        display.text(text, x, 0, 1)
        display.show()
```

run with
```python
scroll('Equinor Developer Conference 2018'.upper())
scroll('EDC 2018')
```

## Gravity
```python

def draw_circle(x, y):
    display.fill(0)
    display.pixel(x+1, y, 1)
    display.pixel(x-1, y, 1)
    display.pixel(x, y+1, 1)
    display.pixel(x, y-1, 1)
    display.show()

def jump():
    y = -2
    velocity = 0
    while True:
        print('%.2f\t%.2f' % (y, velocity))
        y += -velocity
        inty = int(round(y))
        velocity -= 0.00981
        if inty > 31:  # hit ground -> flip velocity around
            velocity = -velocity*.8  # 20% energy lost in bounce
            inty = y = 31
        if inty > 29 and abs(velocity) < 0.01:  # ball is at rest
            break
        time.sleep(0.001)
        draw_circle(inty, 4)

jump()
```
