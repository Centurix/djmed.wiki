![YH-580](https://github.com/Centurix/djmed/blob/master/examples/yh580.png)

BYS YH-580 File Format
----------------------

This file is considerably different to the YH-550 but does share some aspects:

* Date format
* Decimal precisions of 1 decimal place

There are two files written to SD-CARD:
* `YHSD-NEW.BYS`
* `YHSD-OLD.BYS`

These files seem to be capped in file size to 64Kb and log records will overwrite themselves
after a period of time.

All sessions are stored in a single file instead of one session file per file.

The file consists of three main sections:

1. File header
2. Session summary records (With a record offset pointer the start of the session log lines)
3. Session log lines, offset from position 0x7600 in the file

The file header contains fixed length fields and is 3072 (3Kb) bytes in length. It includes machine settings and record count. Most numeric fields are unsigned bytes.

File header
-----------

Dates are formatted with a single byte for year, month, day, hour, minute and seconds.

Years are 2 digit (25=2025 etc.)

Decimal values are represented as the value multiplied by 10

File is little endian


| Offset | Length | Data |
|--------|--------|------|
| 0 | 4 | Magic Number 'AAAA' |
| 4 | 1 | Mode: 0x00=CPAP, 0x01=APAP |
| 5 | 1 | Ramp time in minutes |
| 6 | 1 | Initial pressure (Decimal) |
| 7 | 1 | Pressure settings (Unsure exactly what this is) |
| 8 | 1 | Maximum pressure (Decimal) |
| 9 | 1 | Minimum pressure (Decimal) |
| 10 | 1 | Huimidity level |
| 11 | 1 | Flexible Pressure Support (FPS) Level |
| 12 | 1 | *Unknown* |
| 13 | 2 | Session count |
| 15 | 99 | *Unknown (But full of 0xFF bytes)* |
| 114 | 16 | Model-Serial |
| 130 | 144 | *Unknown (But full of 0xFF bytes)* |
| 274 | 12 | *Unknown (But has some data)* |
| 286 | 2768 | *Unknown, possibly padding (But full of 0xFF bytes)* |


Session Summary Records
-----------------------

The session summary records appear directly after the 3Kb header. Date/time records are identical to the YH-550 from above.

| Offset | Length | Data |
|--------|--------|------|
| 0 | 6 | Session start date/time |
| 6 | 6 | Session end date/time |
| 12 | 1 | Mode: 0x00=CPAP, 0x01=APAP |
| 13| 1 | Ramp time in minutes |
| 14 | 1 | Initial pressure (Decimal) |
| 15 | 1 | Pressure settings (Unsure exactly what this is) |
| 16 | 1 | Maximum pressure (Decimal) |
| 17 | 1 | Minimum pressure (Decimal) |
| 18 | 1 | Huimidity level |
| 19 | 1 | Flexible Pressure Support (FPS) Level |
| 20 | 1 | OAI Count |
| 21 | 1 | HI Count |
| 22 | 1 | CAI Count |
| 23 | 1 | *Unknown* |
| 24 | 1 | Average Pressure (Decimal) |
| 25 | 1 | Average Leak Volume (Decimal) |
| 26 | 2 | Session log lines byte offset from 0x7600 (In big endian for *reasons*) |
| 28 | 1 | *Unknown* |
| 29 | 1 | Minutes in this session (Count of session log lines) |


Session Log Lines
-----------------

Each record represents a minute of data containing the pressure level and leak level as well as event flags. Each record is 7 bytes in length.

All records are offset from position 0x7600 in the file. The session summary record has an offset for the log lines from this point.

From observation, the log lines are overwritten once the record pointer has reached the end of the 64Kb file size. It also appears that the maximum number of log lines per session is 256 as there are allocated gaps between some session of 256 * 7 bytes (record size), for 1792 bytes + an overhead of 2 bytes for a total gap of 1794 bytes. I'm guessing that the device allocates spare room for some session logs in particular situations.

The 7 byte record looks like this, all bytes are accounted for. Log lines are recorded for each minute. OAI, HI and CAI counts are the number of events *in that minute*:

| Offset | Length | Data |
|--------|--------|------|
| 0 | 1 | Leakage volume |
| 1 | 1 | Pressure (Decimal) |
| 2 | 1 | SPo2 |
| 3 | 1 | OAI Count |
| 4 | 1 | HI Count |
| 5 | 1 | Pulse |
| 6 | 1 | CAI Count |


NOTE: The user manuals for the Yuwell units are included, there are no copyright terms in either documents.
