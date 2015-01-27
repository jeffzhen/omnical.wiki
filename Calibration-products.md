**############OVERVIEW############**

Omnical calibrates independently each set of visibilities at a single time and frequency. The corresponding calibration results for each set of visibilities include one number that is chi^2, (# of good antenna) complex gains, (# of good unique baseline) best fit unique baseline visibilities. These parameters are stored in the rawCalpar field of the RedundantCalibrator class after running lincal or logcal. While one can access this numpy array directly, (with the convention explained in the .omnical file description at the end of this document,) RedundantCalibrator class has three methods to extract more user friendly format of these calibration products, `get_omnichisq()`, `get_omnigain()`, and `get_omnifit()`.

**############omnichisq############**

chi^2 is the sum of errors from the OMNICAL fitting. It is sum of squares of (model - data) on all visibilities in a single time and frequency snapshot.

Dimensions: nTime x (3 + nFrequency), float32
Content: At each time, the 3 + nFrequency entries are: (2) floats that should be packed into a double as Julian date, (1) number of frequencies, (nFrequency) chi^2 for each frequency.


**############omnigain############**

These are the complex gains for each antenna solved by OMNICAL. There's one complex gain for each antenna at each time and frequency snapshot.

Dimensions: nTime x nAntenna x (4 + 2 * nFrequency), float32
Content: At each time and each (good) antenna, the 4 + 2 * nFrequency entries are: (2) floats that should be packed into a double as Julian date, (1) antenna number, (1) number of frequencies, (nFrequency) real and imaginary parts (together as complex64) of complex gains. 


**############omnifit############**

These are the complex visibilities for each unique baseline type solved by OMNICAL. There's one complex visibility for each unique baseline type at each time and frequency snapshot.

Dimensions: nTime x nUniqueBaseline x (6 + 2 * nFrequency), float32
Content: At each time and each (good) unique baseline, the 6 + 2 * nFrequency entries are: (2) floats that should be packed into a double as Julian date, (3) floats for the 3D vector of the unique baseline, (1) number of frequencies, (nFrequency) real and imaginary parts (together as complex64) of the best fit unique baseline visibility. 

**############Outdated .omnical files############**

omnical.cc saves the calibration parameters computed in a binary file with .omnical extension. Each .omnical file contains one polarization only. The binary file  contains 32 bit floating point numbers, with dimensions (nTime, nFrequency, 3 + 2 * nAntenna + 2 * nUBL), where nTime is the slowest varying dimension, and nAntenna and nUBL are specified in configuration file passed into omnical.cc.

Along the 3+2nAntenna+2nUBL dimension, the numbers are:

0: number of iterations lincal performed

1: sum (over all visibilities in that time/frequency) of squares of difference between input visibilities and best fit redundant solution, prior to lincal
 
2: sum (over all visibilities in that time/frequency) of squares of difference between input visibilities and best fit redundant solution, after running lincal

3 to (2+nAntenna): log10(Abs(g_i))

(3+nAntenna) to (2+2nAntenna): arg(g_i) IN RADIANS

(3+2nAntenna) to end: best fit visibility c_ij for each unique baseline specified in the input configuration file

As a reminder, our convention is v_ij ~ conj(g_i)*g_j*c_ij

To import the .omnical into python, try:

`calpar = numpy.fromfile('myfile.omnical',dtype='float32').reshape(nT,nF,3+2*(nAnt+nUBL))`