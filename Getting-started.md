After pulling the code, the only thing you need to do is `sh cmp.scr omnical` to compile the C++ code. You can also manually compile the code called omnical.cc with your favorite compiler, (need to include calibration_omni.h in the same directory). It's currently known that this fails on Mac OS.

There are a few python packages you need to install: numpy 1.8.0, scipy 0.7.2, and aipy 1.1.1. If you are new to python, I recommend using a software called pip to install and manage python packages.

In order to test that everything is in place, run `python test.py`, the code should take less than 5 seconds, and the last line should print "TEST PASSED!", if everything is OK.

At the current stage of this code (very early that is), I don't expect anyone to just pull the code and have everything working on his/her data. Please feel free to contact me and I'd be happy to spend an hour on phone/Skype to walk you through the set up process.