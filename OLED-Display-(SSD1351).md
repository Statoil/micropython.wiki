
```python
from machine import Pin, SPI, ADC
from time import sleep
from ssd1351 import Display, color565


MISO = Pin(18)  # NOT IN USE
MOSI = Pin(19)  # SDA
SCK  = Pin(5)   # SCL
RST  = Pin(23)  # RES
DC   = Pin(25)
CS   = Pin(4)

spi = SPI(2, 14500000, miso=MISO, mosi=MOSI, sck=SCK)

display = Display(spi, rst=RST, dc=DC, cs=CS)
display.clear()
display.display_on()
```


![SSD1351](https://ae01.alicdn.com/kf/HTB14spsnbsTMeJjSszhq6AGCFXaZ/dongutec-1-5-inch-7PIN-Full-Color-OLED-module-Display-Screen-SSD1351-Drive-IC-128-RGB.jpg_640x640.jpg)

[Product page](https://www.aliexpress.com/item/1-5-inch-7PIN-Full-Color-OLED-module-Display-Screen-SSD1351-Drive-IC-128-RGB-128/32793875682.html?spm=a2g0s.9042311.0.0.27424c4dLlEe5h)