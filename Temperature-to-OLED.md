Temperature sensor is read when the user click a button.  

The measurement is displayed on the OLED screen.


```python
import machine
import dht
from machine import Pin
from machine import Pin, SPI, ADC
from time import sleep
from ssd1351 import Display, color565
from xglcd_font import XglcdFont

def setup_display():
    spi = SPI(2, 14500000, miso=Pin(19), mosi=Pin(18), sck=Pin(5))
    display = Display(spi, rst=Pin(26), dc=Pin(25), cs=Pin(4))
    return display

button = machine.Pin(27, machine.Pin.IN, machine.Pin.PULL_UP)
display=setup_display()
d = dht.DHT22(machine.Pin(22))
font = XglcdFont('fonts/Bally7x9.c', 7, 9)

def writer(p):
    d.measure()
    display.clear()
    display.draw_text(40, 30, "Temp: " + str(d.temperature()), font, color565(0, 0, 255))
    display.draw_text(38, 40, "Hum: " + str(d.humidity()), font, color565(0, 0, 255))

button.irq(trigger=Pin.IRQ_FALLING, handler=writer)
```

3 files were downloaded from [https://github.com/rdagger/micropython-ssd1351](ssd1351) and transferred to the controller using amps.

```bash
ampy -b 115200 -p /dev/tty.SLAB_USBtoUART put ssd1351.py
ampy -b 115200 -p /dev/tty.SLAB_USBtoUART mkdir fonts
ampy -b 115200 -p /dev/tty.SLAB_USBtoUART put Bally7x9.c fonts/Bally7x9.c
ampy -b 115200 -p /dev/tty.SLAB_USBtoUART put xglcd_font.py
```

We installed `ampy` using `pip install adafruit-ampy`
