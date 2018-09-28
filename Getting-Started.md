Make sure your device is flashed and works, see [[the flashing page|Flashing the microcontroller]].

## Connecting

### Serial

- [Pycharm Plugin](https://blog.jetbrains.com/pycharm/2018/01/micropython-plugin-for-pycharm/)
- Putty
- [Picocom](https://github.com/npat-efault/picocom) (Debian OS)

### Wifi

Connect to network

```python
import network
import time

sta_if = network.WLAN(network.STA_IF)
print('connecting to network...')
sta_if.active(True)
sta_if.connect('Clarion-Connect', '')  # <WIFI SSID>, <Password>
while not sta_if.isconnected():
    time.sleep(0.1)

print('network config:', sta_if.ifconfig())
```