01/25/2015 Omnical V.2.5.4

**NOTE** If you have trouble viewing some of the screenshots on this page, right click the image and choose "Open image in new tab" or similar options to see full sized images.

In this wiki page we'll walk through how to use OMNICAL on a fresh data set consists of UV files. For demonstration purpose, let's imagine we have a data epoch of two UV files to calibrate (usually you would have hundreds of them):
![ls](https://lh5.googleusercontent.com/DpL0QCngiER5f1bGP0dakh4IxD0HBgVstaeW7I_5H2Sdy6eF5cuWdK9T1Dr8V3TfTCt4UcIG_HU=w1896-h955)

To calibrate these UV files, you need to go through two major steps:

1. Pick one UV file and run first_cal.py to obtain an initial calibration solution that is necessary for batch processing all UV files.
2. Run omnical_PSA128.py on all UV files.

**STEP 1) first_cal.py**

**STEP 1a.** Pick your favorite data set that has the least number of working antennas and a clean spectrum, and run first_cal.py on it:
`first_cal.py /home/omniscope/data/PAPER/example/zen.2456620.64016.xx.uvcRRE -C psa6730_v000 -p xx --plot`

`-C psa6730_v000` tells the code to use the Calfile psa6730_v000.py that describes the PAPER array configuration (make sure it's in your PYTHONPATH); `-p xx` ask the code to do xx polarization only. `--plot` asks the code to plot useful things. Here's the command line output before the plots pop up:

![fsc1](https://lh6.googleusercontent.com/rjtEOBA_DfmL8gCE-XExDopOT1aSLkEBNEf8P4s6A_KK_FJqe6wHzkB31Gz2BZdemvDrOr4oJcE=w1896-h955)

The first plot that pops up is the delay solution in blue and its linear fit in green. The antenna number and RMS error in radian are in the plot titles. Typical good errors should be less than 0.1 rad.

![fsc2](https://lh3.googleusercontent.com/g2fjN-CWgJCaCnjFCza_sCaJmoxbt8OQCknyT6oLtdOdkhUE6Ej21ELavAvLhjJEaLF1UudOWTc=w1896-h955)

The second plot is the histogram of the aforementioned RMS errors for all of the antennas. A good histogram should center at < 0.05 rad with no outliers larger than 0.1 rad.

![fsc3](https://lh3.googleusercontent.com/-lKqe85HolTRw9bl8s7aD-R5DoHJ84qX62OX1-9GZZRD3brRsxs0WwVcv8bMJ8Z7nKEDlAKtfPc=w1896-h955)

**STEP 1b.** If the plots all look good, proceed to next step. If not, look at the delay fitting plots, and see if you can find a frequency range where the blue curves all look very linear, say from bin 110 to bin 160. If so, re-run first_cal.py with the option `-f 110_160`. This limits the delay fitting to that frequency range and may improve your results.

**STEP 1c.** The important command line print outs are bad antennas and bad baselines:
![fsc4](https://lh5.googleusercontent.com/iu1Mh9tNWrvZan6FlSQO4nFD4cJYyUVI9U31ZwHC-KcVqz6Ly3P3ZNnMzU4w-Fk3vxs-qYlJujQ=w1896-h955)
The bad antennas are automatically excluded, so all you need to do is to make sure nothing looks insane, say too many antennas are excluded. 

The bad unique baselines are the ones that are heavily affected by crosstalk, and one has the option to exclude them from OMNICAL to improve calibration quality. The software does not automatically exclude them, so you need to make your own call. The first vector is the [South, East, Up] vector describing the baseline type, and the following number is the 'badness' of the crosstalk. The last pair of numbers is an example baseline for this baseline type. For this example, let's say we decide we want to remove the two worst types: [ 4. -0.  0.] with pair 0.12 and [ 8. -0.  0.] with pair 6.11. Now we are ready to move to the final step.

**STEP 1d.** 
Now we'd like to have first_cal.py outputs files for use in batch processing. We run

`first_cal.py /home/omniscope/data/PAPER/example/zen.2456620.64016.xx.uvcRRE -C psa6730_v000 -p xx --plot -o /home/omniscope/data/PAPER/example/ -t EXAMPLE --ba 2,10,15,16,22,26,27,28,31,33,34,38,42,43,46,47,50,53,58,64,72,84,85,91,97,105,107 --bu 0.12,6.11`

The `-o` option specifies which folder to put the output files. `-t EXAMPLE` gives all the outputs a tag name "EXAMPLE", as we'll see soon. `--ba` list the bad antennas that you know are bad to start with to save the code some time/confusion. `--bu` list the bad unique baseline types that you decide to exclude by giving it example baseline pairs, and you can see 0.12 and 6.11 are both outputed in the last run.

If you see a good histogram centered at < 0.05 rad with no outliers larger than 0.1 rad, you have successfully finished this step. If not, go back to STEP 1b.

The two output files that we need for the next step are `calpar_first_cal_EXAMPLE.p` and `redundantinfo_first_cal_EXAMPLE.bin`:
![fsc5](https://lh6.googleusercontent.com/cLznKEOsleInyBfxSYQv9r9ghMLnNAKya8T2E8TwSYso_v20szo80vqlcyspG8ZNIf3jvb8AS5M=w1896-h955)

**STEP 2.**
Now we are ready to run omnical_PSA128.py on all of out data files. Keep in mind that while omnical_PSA128.py accepts multiple UV files at once, it will attempt to load all files into memory before calibrating, so you should not input many UV files at once. For batch processing hundreds of files, you should write your own batch script to process all UV files. Here we show an example where we process the second file in our set `zen.2456620.64711.xx.uvcRRE`:

![oc1](https://lh4.googleusercontent.com/Dd7NacqAshoqZR0vomY9sokUaGnv9NIq0jFmU1wU5t1JKLV5NtYudbhDMvKpqH_8CPBIGwRdYrU=w1896-h955)

The first few options are the same as for first_cal.py. `-d` specifies the data tag that you want to give to this data set. `-i` and `-r` specifies the paths to the two output files from first_cal.py, .bin and .p respectively. `-u` means you would like to generate new UV files in addition to calibration results. 

Typical outputs look like this:
![oc2](https://lh4.googleusercontent.com/RfsRSCAuRjVpXRd3cRDjefIKeiaRT8rzokHf5dFII3aRhkl9S_zfk-Orfczd4NqAzJzDkwrJWBY=w1896-h955)

And we now have 6 output files:
![oc3](https://lh5.googleusercontent.com/WILAubxzi5mYMv0LBJctVF2oB5bfmHmaWxjEeEDM1ax8Lxuu2l6-2xpcQJ_z2Mzm_wB1FmqF9Fw=w1896-h955)

The first file is the calibrated UV file, zen.2456620.64711.xx.uvcRREPSA128O. The post-fix is decided by the calibration tag "PSA128" (default, you can change it using `-t`), and a character 'O'. To check if calibratin is working, pick a clean time and frequency, say 5 and 130, run plot_omni.py:
![op1](https://lh5.googleusercontent.com/28I2CFsfcI5tj4QAXfryqGvwOPtPT3P-je_0DvEF_dhwxOKkjyneeyRVRwVA4dwWoUkA9IUWXyU=w1896-h955)

64711_PSA128_xx.diagtxt contains the diagnosis text telling us if any bad antennas are detected. Currently you need to manually grep all of the diagnosis texts and make sure no bad antennas are consistently present. Otherwiese you may want to start over from first_cal.py excluding that bad antenna. 

64711_PSA128_xx.binfo is identical to the .bin file you inputed with `-i` option for record purpose.

The .omnichisq, .omnigain, and .omnifit files are the major outputs of calibration solutions. You can use plot_omni.py to plot all of them. See the plotting wiki page for more details.

**STEP 2. continued**
*to do*
`-t` specifies the tag name you would like to give this 