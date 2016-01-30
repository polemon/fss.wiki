# manpage
[TODO]

# Chips's keymap
The device maps internal raw key settings to what comes out of the device rather weirdly.

The labels of the following map, are the values written to the device as internal keycode. The cell values
is what the keyboard sends as X keycode. The equivalent `kbd` codes (such as when using `showkey` or `evtest` on a linux console, instead of a terminal emulator in an X session), is the values minus 8.

| keycode | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|-------:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|
|        | `0x-0` | `0x-1` | `0x-2` | `0x-3` | `0x-4` | `0x-5` | `0x-6` | `0x-7` | `0x-8` | `0x-9` | `0x-a` | `0x-b` | `0x-c` | `0x-d` | `0x-e` | `0x-f` |
| `0x0-` | None | None | None | None |   38 |   56 |   54 |   40 |   26 |   41 |   42 |   43 |   31 |   44 |   45 |   46 |
| `0x1-` |   58 |   57 |   32 |   33 |   24 |   27 |   39 |   28 |   30 |   55 |   25 |   53 |   29 |   52 |   10 |   11 |
| `0x2-` |   12 |   13 |   14 |   15 |   16 |   17 |   18 |   19 |   36 |    9 |   22 |   23 |   65 |   20 |   21 |   34 |
| `0x3-` |   35 |   51 |   51 |   47 |   48 |   49 |   59 |   60 |   61 |   66 |   67 |   68 |   69 |   70 |   71 |   72 |
| `0x4-` |   73 |   74 |   75 |   76 |   95 |   96 |  107 |   78 |  127 |  118 |  110 |  112 |  119 |  115 |  117 |  114 |
| `0x5-` |  113 |  116 |  111 |   77 |  106 |   63 |   82 |   86 |  104 |   87 |   88 |   89 |   83 |   84 |   85 |   79 |
| `0x6-` | | | | | | | | | | | | | | | | |
| `0x7-` | | | | | | | | | | | | | | | | |
| `0x8-` | | | | | | | | | | | | | | | | |
| `0x9-` | | | | | | | | | | | | | | | | |
| `0xa-` | | | | | | | | | | | | | | | | |
| `0xb-` | | | | | | | | | | | | | | | | |
| `0xc-` | | | | | | | | | | | | | | | | |
| `0xd-` | | | | | | | | | | | | | | | | |
| `0xe-` | | | | | | | | | | | | | | | | |
| `0xf-` | | | | | | | | | | | | | | | | |
[TODO] finish table

*Example:* raw value `0x21` makes the switch send keycode 13 in X, which on a standard US "QWERTY" keyboard, is a '3'.
In a Linux console (text mode), the sent keycode would be 5 (13 - 8 as mentioned above).

Note that values `0x31` and `0x32`, both send 51 (which is most often mapped to '|')!

Also note, how there is quite a number of repetitions beyond `0x7f`. The keycode table above, applies as it is to key press event. The table is a bit different, when the switch sends a string.
