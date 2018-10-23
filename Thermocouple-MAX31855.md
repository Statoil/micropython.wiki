Using thermocouple for measuring temperature.

The MAX31855 driver is from [thesheep/micropython-max31855 at bitbucket.org](https://bitbucket.org/thesheep/micropython-max31855/).  Some minor modifications were necessary; `cs.high()` and `cs.low()` don't exist and have been replaced with `.value`.


```python
import ustruct
from machine import Pin, SPI

miso = Pin(18, Pin.OUT)  # D0
cs = Pin(19, Pin.OUT)    # CS
sck = Pin(16, Pin.OUT)   # CLK

class MAX31855:
    def __init__(self, spi, cs):
        self.spi = spi
        self.cs = cs
        self.data = bytearray(4)

    def read(self, internal=False):
        self.cs.value(0)
        try:
            self.spi.readinto(self.data)
        finally:
            self.cs.value(1)
        if self.data[3] & 0x01:
            raise RuntimeError("thermocouple not connected")
        if self.data[3] & 0x02:
            raise RuntimeError("short circuit to ground")
        if self.data[3] & 0x04:
            raise RuntimeError("short circuit to power")
        if self.data[1] & 0x01:
            raise RuntimeError("faulty reading")
        temp, refer = ustruct.unpack('>hh', self.data)
        refer >>= 4
        temp >>= 2
        return refer * 0.0625 if internal else temp * 0.25

spi = SPI(1, baudrate=10**5, sck=sck, miso=miso)
tc = MAX31855(spi, cs)
print(tc.read())
```