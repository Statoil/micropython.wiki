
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