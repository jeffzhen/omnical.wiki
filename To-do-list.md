MAJOR CHANGE:

1) Wrap the omnical.cc in a Cython way with efficient data passing, instead of the current hacky os.system() call.

NEW METHOD:

1) A function that takes in a chunk of calibration parameters, replaces the amplitudes with a smooth function over frequency, and replaces the phases with something linear over frequency. This can be used to ensure that omnical does not introduce any frequency feature that pollutes the 21cm signal.