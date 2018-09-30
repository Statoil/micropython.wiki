This is a very slow and poorly implemented spectrum analyzer.

![Spectrum Analyzer connected with music source](https://raw.githubusercontent.com/Statoil/micropython/master/assets/spectrum-analyzer.jpg)

The code consists of, let's say, four parts
* 8x8 matrix code
* microphone code
* a (slow, but pure Python) [fft algorithm](https://en.wikipedia.org/wiki/Fast_Fourier_transform)
* the sampling and drawing code

**Scroll to the bottom for the complete code**

## The components

### 8x8 matrix

The 8x8 matrix code is taken from the page with the same title: [[Matrix 8x8 (max7219)|Matrix 8x8 (max7219)]].

```python
MISO = Pin(16)  # not in use -- master in slave out
MOSI = Pin(17)  # master out slave in
SCK  = Pin(19)  # clock
CS   = Pin(18)  # cable select

spi  = SPI(-1, 10000000, miso=MISO, mosi=MOSI, sck=SCK)
display = max7219.Matrix8x8(spi, CS, 4)

def draw_matrix(lst):
    for i in range(len(lst)):
        for j in range(8):
            display.pixel(i, 8-j-1, 1 - (j >= lst[i]))
    display.show()
```

### The microphone

The microphone code is taken from the page with the same title: [[Microphone|Microphone]].

```python
OUT = 33  # Connect it to OUT on microphone

mic = ADC(Pin(OUT))
mic.atten(ADC.ATTN_11DB)

def read_mic():
    return min(max(int(round(mic.read()/15.0)) - 44, 0), 127)
```


### FFT

The fast-fourier transform is a single (recursive) function, taken from [Rosetta Code](https://rosettacode.org/wiki/Fast_Fourier_transform#Python)

```python
def fft(x):
    N = len(x)
    if N <= 1: return x
    even = fft(x[0::2])
    odd =  fft(x[1::2])
    T= [exp(-2j*pi*k/N)*odd[k] for k in range(N//2)]
    return [even[k] + T[k] for k in range(N//2)] + \
           [even[k] - T[k] for k in range(N//2)]
```



### Sampling and displaying

This is the section in which it is most obvious that _I have no idea what I'm doing_.   We take 64 samples (we usually take `2**k` or `4**k` samples.  If the input is _real_, the FFT result is mirrored, hence, we're only taking the first 32 values (and we drop the first value, hence `fft(vals)[1:32+1]`).

```python
vals = [0 for _ in range(64)]

while True:
    for i in range(64):
        vals[i] = read_mic()
    draw_matrix(
        [(abs(f)/140.0) for f in fft(vals)][1:32+1]
    )
```







## The complete code

If you put this entire section as `main.py` you get a spectrum analyzer!

**Beware** that it might be a bit hard to continue working with a `main.py` without any exit strategy.

```python
import time
from cmath import exp, pi
import max7219
from machine import Pin, SPI, ADC


### 8x8 MATRIX

MISO = Pin(16)  # not in use -- master in slave out
MOSI = Pin(17)  # master out slave in
SCK  = Pin(19)  # clock
CS   = Pin(18)  # cable select

spi  = SPI(-1, 10000000, miso=MISO, mosi=MOSI, sck=SCK)
display = max7219.Matrix8x8(spi, CS, 4)
display.brightness(15)
display.fill(0)

def draw_matrix(lst):
    for i in range(len(lst)):
        for j in range(8):
            display.pixel(i, 8-j-1, 1 - (j >= lst[i]))
    display.show()

# some startup-art
lst = [ abs(8 - (i%16)) for i in range(32) ]
for i in range(100):
    draw_matrix(lst[(i%32):] + lst[:(i%32)])
    time.sleep(0.01)
display.fill(0)
display.show()
# end startup-art

### END 8x8 MATRIX





### FFT
from cmath import exp, pi

def fft(x):
    N = len(x)
    if N <= 1: return x
    even = fft(x[0::2])
    odd =  fft(x[1::2])
    T= [exp(-2j*pi*k/N)*odd[k] for k in range(N//2)]
    return [even[k] + T[k] for k in range(N//2)] + \
           [even[k] - T[k] for k in range(N//2)]
### END FFT



### MICROPHONE
OUT = 33  # Connect it to OUT on microphone

mic = ADC(Pin(OUT))
mic.atten(ADC.ATTN_11DB)

def read_mic():
    return min(max(int(round(mic.read()/15.0)) - 44, 0), 127)

### END MICROPHONE

prev = time.ticks_ms()

vals = [0 for _ in range(64)]

while True:
    for i in range(64):
        time.sleep(0.001)
        vals[i] = read_mic()

    #now = time.ticks_ms()
    #print(time.ticks_diff(now, prev), 'ms')
    #prev = now
    draw_matrix(
        [(abs(f)/140.0) for f in fft(vals)][1:32+1]
    )

```