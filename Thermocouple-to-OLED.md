![Thermocouple to OLED](https://raw.githubusercontent.com/Statoil/micropython/master/assets/thermocouple.jpg)


```python
import time
from machine import Pin, SPI, reset
from max31855 import MAX31855 as TC
from ssd1351 import Display, color565
from xglcd_font import XglcdFont

SLEEP = 8.5  # seconds
FONT = XglcdFont('Unispace12x24.c', 12, 24)

def timestamp():
    _, _, _, h, m, s, _, _ = time.localtime()
    return h, m, s


### COMMON SPI UNIT
MISO = Pin(18, Pin.OUT)  # D0
MOSI = Pin(25)  # SDA (yellow)
SCK  = Pin(27)  # SCL (orange)

SPI = SPI(1, 3 * 10**6, miso=MISO, mosi=MOSI, sck=SCK)

### SET UP DISPLAY
DIS_RST  = Pin(32)  # RES (green)
DIS_DC   = Pin(21)  # DC  (blue)
DIS_CS   = Pin(22)  # CS  (purple)

display = Display(SPI, rst=DIS_RST, dc=DIS_DC, cs=DIS_CS)
display.clear()


### SET UP THERMOCOUPLE
TC_CS = Pin(19, Pin.OUT)  # CS  (white)
tc = TC(SPI, TC_CS)
first = tc.read()

print('T: %.2f' % first)

# these two are used to hold the last 10 and 100 for average
data10  = [first for _ in range(10)]
data100 = [first for _ in range(100)]

counter = 0
while True:
    counter += 1
    temp = tc.read()
    txt = 'T:  %.2f' % temp
    print(txt)
    display.draw_text(0, 10, txt, FONT, color565(200, 200, 255))

    data10[counter % 10] = temp
    data100[counter % 100] = temp
    avg10 = sum(data10)/10
    avg100 = sum(data100)/100

    txt10 = 'A:  %.2f' % avg10
    txt100 = "A': %.2f" % avg100

    display.draw_text(0, 40, txt10,  FONT, color565(200, 200, 255))
    display.draw_text(0, 70, txt100, FONT, color565(200, 200, 255))

    txttime = '   %02d:%02d:%02d' % timestamp()
    display.draw_text(0, 100, txttime, FONT, color565(200, 200, 255))

    time.sleep(SLEEP)
    display.clear()
```