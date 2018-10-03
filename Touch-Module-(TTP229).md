![image](https://ae01.alicdn.com/kf/HTB1ZGBmKXXXXXbrXFXXq6xXFXXXi/16-Keys-Capacitive-touch-TTP229-module-I2C-bus.jpg_640x640.jpg)

[Product page](https://www.aliexpress.com/item/16-Keys-Capacitive-touch-TTP229-module-I2C-bus/32672496161.html?spm=2114.search0104.3.1.351b12cfCuDdIb&ws_ab_test=searchweb0_0,searchweb201602_1_10065_10068_10059_10884_10887_10696_100031_10084_10083_10103_10618_10307,searchweb201603_60,ppcSwitch_0&algo_expid=3f892cff-ff53-4e31-845e-9f8cc675d32c-0&algo_pvid=3f892cff-ff53-4e31-845e-9f8cc675d32c&priceBeautifyAB=0)

## Example

```
from machine import Pin, I2C
import ustruct
import math

i2c = I2C(sda=Pin(23), scl=Pin(16))

touch_i2c_address = 87
touch_data = i2c.readfrom(touch_i2c_address,2) # read two bytes from touch module address
touch_array = ustruct.unpack('>H', touch_data)[0] # unpack the two bytes into '>H' (unsigned short,big endian)
print(bin(touch_array)) # bin() print the binary representation
```

### Explanation

- [ustruct](https://docs.python.org/3.5/library/struct.html) is a great package for converting bytes to [C structs](https://docs.python.org/3.5/library/struct.html#format-characters) such as integer, long, float, double, etc.
- **bin()** returns the binary representation of a number, in this case reflecting the touched (1) and untouched (0) pins