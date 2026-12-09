# Sunrise and Sunset Calculator

A BASIC program for the ZX80 or Minstrel 2 with the 8K BASIC ROM to calculate the sunrise and sunset times at a given location (latitude and longitude), time zone, and date in the year. The program can also be run on a ZX81 or Minstrel 3. The program includes support for the ZX Printer.

The program is available as a WAV file, which can be loaded from a PC via the Ear socket and as a ".P" file for use in an emulator or with a ZXpand device. There is also a BASIC listing, if you would like to enter the program by hand. The program requires at least 4K of RAM to run. 

If loading from a ZXpand device, you must specify the 'X' option to disable the ZXpand once loaded:

```
LOAD "SUNRISE-SUNSET.P;X"
```

--as the ZX Printer commands will otherwise be misinterpeted.

Once loaded (or typed in), type `RUN` and enter required information in response to the prompts.

![Sample run](sunrise-sunset.png)

The program takes around 12 seconds to compute the sunrise and sunset times for a one-week period from the date specified. As is usual on the ZX80/ Minstrel 2, the screen is not updated while the calculation is in progress.

If you have a ZX Printer connected, you can produce a hard copy of the output by setting the variable "ZXP" in line 105:

```
105 LET ZXP=1
```

Set to zero to disable ZX Printer support.

Notes:
- Northern latitudes and Eastern longitudes are positive. So, for example, London's coordinates would be specified as +51.5072 and -0.1276, respectively. As another example, Rio de Janeiro's coordinates would be -22.9068 and -43.1729, respectively.
- The timezone is specified as an adjustment to UTC time -- e.g., +1 for British Summer Time (BST).
- Dates should be entered one component at a time -- e.g., 1st March 2023 would be entered as `1`, `<Enter>`, `3`, `<Enter>`, `2023`, `<Enter>`.

## Acknowledgement

The program is adapted from a [BBC Micro listing](https://skyandtelescope.org/wp-content/uploads/sunup.bas) created by R.G. Stuart of Mexico City, Mexico, and published in Sky and Telescope magazine (Sinnott, Roger W. "Sunrise Sunset Challenge: The Winners." Sky and telescope 89.3 (1995): 84-. Print).

More useful information about calculating the position and motion of the sun csn be found in [Sun's Up, by Jsmrd Miller (1985)](https://amsat.org/articles/g3ruh/112.html).
