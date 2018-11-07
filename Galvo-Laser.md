![galvo](https://drive.google.com/open?id=1Lm9KC5ytSo1SNdqjde-JyukYjfbiHvcU)

```
import os
os.sdconfig(os.SDMODE_SPI, clk=18, mosi=23, miso=19, cs=4)
os.mountsd()

from machine import DAC
import ustruct
def abc():
    dacy = DAC(25)
    dacx = DAC(26)
    thunda = '/sd/thunda2.b'
    with open(thunda, 'rb') as f:
        while True:
            try:
                buf = ustruct.unpack('>2B', f.read(2))
                dacy.write(255-buf[1])
                dacx.write(buf[0])
            except ValueError:
                break
while True:
    abc()
```

- [Video - Thunder clouds](https://youtu.be/J6pC4PIwBmY)
- [Video - 8 bit music](https://youtu.be/seRBDN9epr4)
