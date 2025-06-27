Binary file is in little-endian format <br/>
Data is saved in two bytes

| Byte | Description |
| --- | --- |
| 1 - 2 | Magic number `6E 6F` |
| 3 | Puzzle height |
| 4 | Puzzle width |
| 5+ | Puzzle data. Number of bytes is `puzzle width * 2`. Each piece of data is 2 bytes |