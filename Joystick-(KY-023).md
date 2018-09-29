[Product page](https://www.aliexpress.com/item/1PCS-LOT-Dual-axis-XY-Joystick-Module-For-Arduino-Free-Shipping/32280675550.html?spm=a2g0s.9042311.0.0.27424c4dLlEe5h)


```python
from machine import Pin, ADC
import time

PINX = 33   # needs to be a pin that supports ADC
PINY = 35   # needs to be a pin that supports ADC
PINSW = 17

adcx = ADC(Pin(PINX))
adcx.atten(ADC.ATTN_11DB)
adcy = ADC(Pin(PINY))
adcy.atten(ADC.ATTN_11DB)
sw = Pin(PINSW, Pin.IN, Pin.PULL_UP)

def button_pressed(p):
    print('Click')

def joystick(adc):
    return max(6, min(120, int(adc.read()/32)))

sw.irq(trigger=Pin.IRQ_FALLING, handler=button_pressed)

while True:
    time.sleep(0.1)
    x = joystick(adcx)
    y = joystick(adcy)
    print('%.2f\t%.2f' % (x,y))
```