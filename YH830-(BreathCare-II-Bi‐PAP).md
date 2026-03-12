![YH-830](https://github.com/Centurix/djmed/blob/master/examples/yh830.png)

BYS YH-830 File Format
----------------------

Again, this file format is different from both the YH-550 and the YH-580.

File is little endian.

The date format is NOT shared with the YH-550/YH-580

| Offset | Length | Data |
|--------|--------|------|
| 0 | 2 | Year |
| 2 | 1 | Month |
| 3 | 1 | Day |
| 4 | 1 | Hour |
| 5 | 1 | Minute |
| 6 | 1 | Second |

The file and directory structure is similar to the YH-550, however supplied data is missing the zero byte RunLog.bys file.

Sessions are stored per file.

File header
-----------

File header is a fixed 60 bytes and contains the start/stop session times.

Header contains the record count and model/serial.

| Offset | Length | Data |
|--------|--------|------|
| 0 | 7 | Start date/time |
| 7 | 7 | Stop date/time |
| 14 | 2 | Record count |
| 16 | 23 | *unknown* |
| 39 | 16 | Model/serial |
| 55 | 5 | *unknown* |

Log Records
-----------

Records are 40 bytes in length.

| Offset | Length | Data |
|--------|--------|------|
| 0 | 1 | Record start (0xF9) |
| 1 | 11 | *unknown* (Always zero) |
| 12 | 1 | Pressure |
| 13 | 1 | Initial pressure |
| 14 | 4 | *unknown* |
| 18 | 1 | Ramp time (minutes) |
| 19 | 2 | *unknown* (Always 0x04 and 0x00) |
| 21 | 2 | Tidal volume |
| 23 | 1 | Leak volume |
| 24 | 1 | *unknown* |
| 25 | 1 | Minute volume |
| 26 | 5 | *unknown* |
| 31 | 1 | Inspiratory Ratio |
| 32 | 2 | *unknown* |
| 34 | 1 | Respiratory rate |
| 35 | 1 | OAI Event |
| 36 | 1 | HI Event |
| 37 | 1 | *unknown* |
| 38 | 1 | CAI Event |
| 39 | 1 | Record end (0xFA)
