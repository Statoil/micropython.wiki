To install copy the files `mfrc522.py` and `examples/read.py` to the divice using e.g. `ampy`
Start reader using:
```python
import read
read.do_read()
```
My fork has been updated to support the `esp32` device

See `read.py` and compare to `__init__` in `mfrc522.py` for pin mappings.
When using spi the SDA pin is used as the cs.

[https://github.com/kjellkongsvik/micropython-mfrc522](https://github.com/kjellkongsvik/micropython-mfrc522)