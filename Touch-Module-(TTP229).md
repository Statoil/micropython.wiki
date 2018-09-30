![image](https://ae01.alicdn.com/kf/HTB1ZGBmKXXXXXbrXFXXq6xXFXXXi/16-Keys-Capacitive-touch-TTP229-module-I2C-bus.jpg_640x640.jpg)

[Product page](https://www.aliexpress.com/item/16-Keys-Capacitive-touch-TTP229-module-I2C-bus/32672496161.html?spm=2114.search0104.3.1.351b12cfCuDdIb&ws_ab_test=searchweb0_0,searchweb201602_1_10065_10068_10059_10884_10887_10696_100031_10084_10083_10103_10618_10307,searchweb201603_60,ppcSwitch_0&algo_expid=3f892cff-ff53-4e31-845e-9f8cc675d32c-0&algo_pvid=3f892cff-ff53-4e31-845e-9f8cc675d32c&priceBeautifyAB=0)

```
from machine import Pin, I2C
import ustruct
import math

i2c = I2C(sda=Pin(23), scl=Pin(16))
```

```
touch_array = ustruct.unpack('>H', i2c.readfrom(87,2))[0]
print(bin(touch_array))
```