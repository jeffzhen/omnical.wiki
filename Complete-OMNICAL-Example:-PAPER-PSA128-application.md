In this wiki page we'll walk through how to use OMNICAL on a fresh data set consists of UV files. For demonstration purpose, let's imagine we have a data epoch of two UV files to calibrate (usually you would have hundreds of them):
![ls](https://drive.google.com/open?id=0B995HUVcBGKYTWZqMlR2Znp1SVk&authuser=0)

To calibrate these UV files, you need to go through two major steps:

1. Pick one UV file and run first_cal.py to obtain an initial calibration solution that is necessary for batch processing all UV files.
2. Run omnical_PSA128.py on all UV files.


STEP 1) first_cal.py

1a. Pick your favorite data set that you think everything is working well, and run first_cal.py on it:
`first_cal.py /home/omniscope/data/PAPER/example/zen.2456620.64016.xx.uvcRRE -C psa6730_v000 -p xx --plot`

-C psa6730_v000 tells the code to use the Calfile psa6730_v000.py that describes the PAPER array configuration; -p xx ask the code to do xx polarization only. --plot asks the code to plot useful things.



-t gives all the outputs a tag name, as we'll see later.