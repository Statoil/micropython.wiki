The amazing _Bird Game_ is now available for the µPython controller!

```python
import math
import time
from random import randint
from cmath import exp, pi
import ustruct

from machine import Pin, SPI, ADC, I2C

import max7219


### 8x8 MATRIX
MISO = Pin(16)  # not in use -- master in slave out
MOSI = Pin(17)  # master out slave in
SCK  = Pin(19)  # clock
CS   = Pin(18)  # cable select

spi  = SPI(-1, 10000000, miso=MISO, mosi=MOSI, sck=SCK)
display = max7219.Matrix8x8(spi, CS, 4)
display.brightness(10)
display.fill(0)
display.show()

def show_board(game):
    display.fill(0)
    display.line(0,7,31,7,1)

    for idx, height in enumerate(game.world):
        display.line(idx, 8, idx, 8-height, 1)

    bird = int(round(game.bird[0])), int(round(game.bird[1]))
    display.pixel(bird[0], 8-bird[1], 1)
    display.show()


def show_score(score):
    for i in range(10):
        display.fill(0)
        display.text('%.1f' % score, 0, 0, (i%2))
        display.show()
        time.sleep(0.2)
    display.fill(0)

    time.sleep(0.2)
    display.text('{}'.format('the'), 3, 0, 1)
    display.show()
    time.sleep(0.2)

    for i in range(6):
        display.fill(0)
        txt = 'bird' if 1-(i%2) else 'game'
        display.text(txt, 0, 0, 1)
        display.show()
        time.sleep(0.2)

def show_press_play():
    for i in range(6):
        display.fill(0)
        txt = 'press' if 1-(i%2) else 'play'
        display.text(txt, 0, 0, 1)
        display.show()
        time.sleep(0.2)



def countdown():
    for i in range(10, -1, -1):
        display.fill(0)
        display.text('{}'.format(i), 10, 0, 1)
        display.show()
        time.sleep(0.1)
### END 8x8 MATRIX



### CAPACITIVE
SDA = 33
SCL = 23
i2c = I2C(sda=Pin(SDA), scl=Pin(SCL))

def human_pad():
    """Return [0,7] or None"""
    touch_array = ustruct.unpack('>H', i2c.readfrom(87,2))[0]
    for i in range(16):
        if touch_array & (1<<i):
            return (1+15-i)/15.0
    return None
### END CAPACITATIVE


GRAVITY = -0.0981


### START GAME
class Bird(object):
    def __init__(self):
        self.tick = 0
        self.bird = [0,0]
        self.vector = [0,0]
        self.world = [0 for _ in range(32)]
        self._start()

    def _start(self):
        self.bird = [4,4]
        self.vector = [1.0, -GRAVITY]

    def _update_world(self):
        for i in range(1,32):
            self.world[i-1] = self.world[i]
        if randint(0, 100) > 95:
            self.world[31] = int(math.log(randint(1, 200)))
        else:
            self.world[31] = 0

    def collision_detection(self):
        birdx = 4
        birdy = self.bird[1]
        if self.world[birdx] >= birdy:
            return birdy
        return 0

    def update(self):
        self._update_world()
        self.tick += 1
        h = human_pad()
        #self.bird[0] += self.vector[0]
        self.bird[1] += self.vector[1]
        if self.bird[1] <= 2:
            self.bird[1] = 2
            self.vector[1] = 0.
        if self.vector[1] == 0. and h is not None:
            self.vector[1] += h
        else:
            self.vector[1] += GRAVITY

        coll = self.collision_detection()
        if coll > 0:
            return self.tick
        return None

    def __repr__(self):
        return 'Bird({}\t{})\n\t{}'.format(self.bird, self.vector, self.world)


def play():
    game = Bird()
    t = 0
    while True:
        t = game.update()
        if t is not None:
            break
        show_board(game)
        time.sleep(0.03)
    show_score(t/10.0)

while True:
    countdown()
    play()
    while human_pad() is None:
        time.sleep(1.0)
        show_press_play()
```
