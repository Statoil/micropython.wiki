![Equinor Logo on SSD1351](https://raw.githubusercontent.com/Statoil/micropython/master/assets/equinor-display.jpg)


This page shows you how to connect the [SSD1351 128x128 px OLED display](https://www.aliexpress.com/item/1-5-inch-7PIN-Full-Color-OLED-module-Display-Screen-SSD1351-Drive-IC-128-RGB-128/32793875682.html?spm=a2g0s.9042311.0.0.27424c4dLlEe5h) to your MicroPython controller.

A brief summary is here (and remember to install `ssd1351` first)

```python
MISO = Pin(18)  # NOT IN USE
MOSI = Pin(19)  # SDA
SCK  = Pin(5)   # SCL
RST  = Pin(23)  # RES
DC   = Pin(25)  # DC
CS   = Pin(4)   # CS

spi = SPI(2, 14500000, miso=MISO, mosi=MOSI, sck=SCK)

display = Display(spi, rst=RST, dc=DC, cs=CS)
```


## Code to display logo

```python

from machine import Pin, SPI, ADC
from time import sleep
from ssd1351 import Display, color565

EQUINOR = '128/128/128/128/128/128/128/128/107 1 20/106 4 18/104 6 18/102 8 \
18/100 10 18/98 12 18/97 13 18/95 15 18/93 17 18/91 19 18/90 20 18/88 22 18/86 \
24 18/85 25 18/83 27 18/81 29 18/80 30 18/78 32 18/76 34 18/74 36 18/72 38 \
18/71 39 18/29 3 37 41 18/29 5 35 41 18/29 7 32 42 18/29 8 31 42 18/29 10 29 \
42 18/29 12 27 42 18/29 13 26 42 18/29 15 24 42 18/29 17 22 42 18/29 18 21 42 \
18/29 20 19 42 18/29 22 17 42 18/29 24 15 42 18/29 26 13 42 18/29 27 12 42 \
18/29 29 10 42 18/29 29 10 42 18/29 29 10 42 18/29 29 10 42 18/29 29 10 42 \
18/29 29 10 42 18/29 29 10 42 18/29 29 10 42 18/29 29 10 42 18/29 29 10 42 \
18/29 29 10 42 18/29 29 10 40 20/29 29 10 38 22/29 29 10 37 23/29 29 10 35 \
25/29 29 10 33 27/29 29 10 31 29/29 29 10 30 30/30 28 10 28 32/32 26 10 26 \
34/34 24 10 25 35/36 22 10 23 37/37 21 10 21 39/39 19 10 19 41/41 17 10 18 \
42/42 16 10 16 44/44 14 10 14 46/46 12 10 12 48/48 10 10 10 50/49 9 10 9 51/51 \
7 10 7 53/53 5 11 4 55/55 3 12 2 56/34 2 92/33 5 90/31 8 89/29 12 87/27 16 \
85/26 19 37 2 44/24 23 33 5 43/22 26 30 9 41/21 29 27 12 39/19 32 24 15 38/19 \
33 23 16 37/20 31 24 15 38/21 28 28 11 40/23 24 32 7 42/24 22 35 4 43/26 18 \
84/28 14 86/30 11 87/31 8 89/33 4 91/56 2 10 3 57/54 4 10 4 56/52 6 10 6 54/51 \
7 10 8 52/49 9 10 9 51/47 11 10 9 51/46 12 10 10 50/46 12 10 10 50/46 12 10 10 \
50/46 12 10 10 50/46 12 12 8 50/46 12 13 7 50/46 12 15 5 50/46 12 17 2 51/46 \
10 72/46 8 74/46 6 76/46 5 77/46 3 \
79/128/128/128/128/128/128/128/128/128/128/128'.split('/')
EQUINOR = list(map(str.split, EQUINOR))

def setup():
    MISO = Pin(18)  # NOT IN USE
    MOSI = Pin(19)  # SDA
    SCK  = Pin(5)   # SCL
    RST  = Pin(23)  # RES
    DC   = Pin(25)  # DC
    CS   = Pin(4)   # CS

    spi = SPI(2, 14500000, miso=MISO, mosi=MOSI, sck=SCK)

    display = Display(spi, rst=RST, dc=DC, cs=CS)
    display.clear()
    display.display_on()
    return display

display = setup()

def col(x):
    return color565(255,0,0) if x else color565(255,255,255)

def equinor():
    display.fill_rectangle(0, 0, 127, 127, col(0))
    for row_idx, row in enumerate(EQUINOR):
        x = 0
        for seq_idx, seq in enumerate(row):
            seq = int(seq)
            y = row_idx
            x2 = min(127, x+seq)
            display.draw_line(x, y, x2, y, col(seq_idx%2))
            x += seq

equinor()
```
