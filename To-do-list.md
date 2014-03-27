MAJOR CHANGE:

1) Wrap the omnical.cc in a Cython way with efficient data passing, instead of the current hacky os.system() call.

NEW METHOD:

1) Create in Python the configuration file for the omnical.cc code, with antenna locations, baseline ordering, bad antenna, and bad unique baseline as the only four sets of inputs. This is currently done in my Mathematica notebook.

2) A function that takes data and computes the best unique baseline fits without any calibration. This can be used on already calibrated data to set up calibration parameters for lincal, and bypass logcal.

3) A function that takes in a chunk of calibration parameters, replaces the amplitudes with a smooth function over frequency, and replaces the phases with something linear over frequency. This can be used to ensure that omnical does not introduce any frequency feature that pollutes the 21cm signal.