In this wiki page we'll walk through how to use OMNICAL on a fresh data set consists of UV files. For demonstration purpose, let's imagine we have a data epoch of two UV files to calibrate (usually you would have hundreds of them):
`/home/omniscope/data/PAPER/zen.2456620.60536.xx.uv`

and

`/home/omniscope/data/PAPER/zen.2456620.61232.xx.uv`.

To calibrate these UV files, you need to go through two major steps:

1. Pick one UV file and run first_cal.py to obtain an initial calibration solution that is necessary for btch processing all UV files.
2. Run omnical_PSA128.py on all UV files.


1) first_cal.py
