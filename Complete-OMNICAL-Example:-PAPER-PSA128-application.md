In this wiki page we'll walk through how to use OMNICAL on a fresh data set consists of UV files. For demonstration purpose, let's imagine we have a data epoch of two UV files to calibrate (usually you would have hundreds of them):
![ls](https://lh5.googleusercontent.com/DpL0QCngiER5f1bGP0dakh4IxD0HBgVstaeW7I_5H2Sdy6eF5cuWdK9T1Dr8V3TfTCt4UcIG_HU=w1896-h955)

To calibrate these UV files, you need to go through two major steps:

1. Pick one UV file and run first_cal.py to obtain an initial calibration solution that is necessary for batch processing all UV files.
2. Run omnical_PSA128.py on all UV files.


**STEP 1) first_cal.py**

**STEP 1a.** Pick your favorite data set that you think everything is working well, and run first_cal.py on it:
`first_cal.py /home/omniscope/data/PAPER/example/zen.2456620.64016.xx.uvcRRE -C psa6730_v000 -p xx --plot`

`-C psa6730_v000` tells the code to use the Calfile psa6730_v000.py that describes the PAPER array configuration (make sure it's in your PYTHONPATH); `-p xx` ask the code to do xx polarization only. `--plot` asks the code to plot useful things.

![fsc1](https://lh6.googleusercontent.com/rjtEOBA_DfmL8gCE-XExDopOT1aSLkEBNEf8P4s6A_KK_FJqe6wHzkB31Gz2BZdemvDrOr4oJcE=w1896-h955)

The first plot that pops up is the delay solution in blue and its linear fit in green. The antenna number and RMS error in radian are in the plot titles. Typical good errors should be less than 0.1 rad.

![fsc2](https://lh3.googleusercontent.com/g2fjN-CWgJCaCnjFCza_sCaJmoxbt8OQCknyT6oLtdOdkhUE6Ej21ELavAvLhjJEaLF1UudOWTc=w1896-h955)

The second plot is the histogram of the aforementioned RMS errors for all of the antennas. A good histogram should center  at < 0.05 rad with no outliers larger than 0.1 rad.

![fsc3](https://lh3.googleusercontent.com/-lKqe85HolTRw9bl8s7aD-R5DoHJ84qX62OX1-9GZZRD3brRsxs0WwVcv8bMJ8Z7nKEDlAKtfPc=w1896-h955)

**STEP 1b.** If the plots all look good, proceed to next step. If not, look at the delay fitting plots, and see if you can find a frequency range where the blue curves all look very linear, say from bin 110 to bin 160. If so, re-run first_cal.py with the option `-f 110_160`. This limits the delay fitting to that frequency range and may improve your results.

**STEP 1c.** The important command line print outs are bad antennas and bad baselines:
![fsc4](https://lh5.googleusercontent.com/iu1Mh9tNWrvZan6FlSQO4nFD4cJYyUVI9U31ZwHC-KcVqz6Ly3P3ZNnMzU4w-Fk3vxs-qYlJujQ=w1896-h955)
The bad antennas are automatically excluded, so all you need to do is to make sure nothing looks insane, say too many antennas are excluded. 

The bad unique baselines 
-t gives all the outputs a tag name, as we'll see later.