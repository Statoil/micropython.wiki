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

    display.pixel(0, game.left_pad-1, 1)
    display.pixel(0, game.left_pad, 1)
    display.pixel(0, game.left_pad+1, 1)

    display.pixel(31, game.right_pad-1, 1)
    display.pixel(31, game.right_pad, 1)
    display.pixel(31, game.right_pad+1, 1)

    ball = int(round(game.ball[0])), int(round(game.ball[1]))
    display.pixel(ball[0], ball[1], 1)
    display.show()

def show_ball(game):
    ball = int(round(game.ball[0])), int(round(game.ball[1]))
    for i in range(10):
        display.pixel(ball[0], ball[1], (i%2)==0)
        display.show()
        time.sleep(0.1)

def show_score(game):
    a,b = game.the_score
    x_idx = 4
    if max(a,b) > 9:
        x_idx = 0
    for i in range(5):
        display.brightness(i)
        display.fill(0)
        display.show()
        time.sleep(0.1)
        display.text('{}:{}'.format(a,b), x_idx, 0, 1)
        display.show()
        time.sleep(0.2)
    display.fill(0)
    display.show()

### END 8x8 MATRIX


### CAPACITIVE


SDA = 33
SCL = 23

i2c = I2C(sda=Pin(SDA), scl=Pin(SCL))

def pos(touch_array):
    touch_array = ustruct.unpack('>H', i2c.readfrom(87,2))[0]
    post = str(bin(touch_array))[3:]
    return [i for i in range(len(post)) if post[i] == '1']

### END CAPACITATIVE




### START GAME

class Pong(object):
    def __init__(self):
        self.left_pad = 4
        self.right_pad = 4
        self.ball = [0,0]
        self.vector = [0,0]
        self.the_score = [0,0]
        self._start()

    def _start(self):
        self.ball = [16,4]
        self.vector = [1.0, 0.2]
        if randint(0,1):
            self.vector[0] = -self.vector[0]
        if randint(0,1):
            self.vector[1] = -self.vector[1]

    def _is_goal(self):
        if self.ball[0] <= 0:
            self.ball[0] = 0
            return -1
        if self.ball[0] >= 31:
            self.ball[0] = 31
            return 1
        return 0  # no goal == 0

    def _score(self):
        goal = self._is_goal()
        if goal != 0:
            goal += 1
            goal = goal//2
            self.the_score[1-goal] += 1
            show_ball(self)
            show_score(self)
            self._start()

    def _edge_of_bat(self):
        ball = int(round(self.ball[0])), int(round(self.ball[1]))
        if ball[0] == 1 and ball[1] == self.left_pad - 1:
            self.vector[1] = -abs(self.vector[1])*1.2
        elif ball[0] == 1 and ball[1] == self.left_pad + 1:
            self.vector[1] =  abs(self.vector[1])*1.2
        elif ball[0] == 30 and ball[1] == self.right_pad - 1:
            self.vector[1] = -abs(self.vector[1])*1.2
        elif ball[0] == 30 and ball[1] == self.right_pad + 1:
            self.vector[1] =  abs(self.vector[1])*1.2
        print(self.vector)

    def _collision_detection(self):
        if self.ball[0] <= 1 and abs(self.ball[1] - self.left_pad) < 2:
            self.ball[0] = 1
            self.vector[0] = -self.vector[0]
            self._inc_speed()
            self._edge_of_bat()
        elif self.ball[0] >= 30 and abs(self.ball[1] - self.right_pad) < 2:
            self.ball[0] = 30
            self.vector[0] = -self.vector[0]
            self._inc_speed()
            self._edge_of_bat()

        if self.ball[1] < 0:
            self.vector[1] = -self.vector[1]
            self.ball[1] = 0
        elif self.ball[1] > 7:
            self.vector[1] = -self.vector[1]
            self.ball[1] = 7


    def _inc_speed(self):
        self.vector[0] *= 1.1

    def _ai(self):
        if int(self.ball[0]) % 2 == 0:  # easy/medium/hard = 4/3/2
            if self.right_pad > self.ball[1] + 2:
                self.right_pad -= 1
            elif self.right_pad < self.ball[1] - 2:
                self.right_pad += 1
        else:
            self.right_pad = min(6, max(self.right_pad + randint(-1,1), 1))

        if int(self.ball[0]) % 2 == 0:  # easy/medium/hard = 4/3/2
            if self.left_pad > self.ball[1] + 2:
                self.left_pad -= 1
            elif self.left_pad < self.ball[1] - 2:
                self.left_pad += 1
        else:
            self.left_pad = min(6, max(self.left_pad + randint(-1,1), 1))

    def update(self):
        self._ai()
        self.ball[0] += self.vector[0]
        self.ball[1] += self.vector[1]
        self._collision_detection()
        self._score()
        return self.left_pad, self.right_pad, self.ball, self.vector

    def __repr__(self):
        return 'Pong({}\t{}\t{}\t{})'.format(self.left_pad, self.right_pad, self.ball, self.vector)

show_board(Pong())

def play():
    game = Pong()
    while max(game.the_score) < 10:
        game.update()
        show_board(game)
        time.sleep(0.05)

play()

```
