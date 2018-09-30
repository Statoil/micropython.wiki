```python
from machine import Pin, SPI, ADC
import time

OUT = 33  # Connect it to OUT on microphone

mic = ADC(Pin(OUT))
mic.atten(ADC.ATTN_11DB)

def read_mic():
    return min(max(int(round(mic.read()/15.0)) - 44, 0), 127)

while True:
    val = read_mic()
    print(val)
    time.sleep(0.1)
```