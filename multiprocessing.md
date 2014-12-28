Hi People,

I'm writing to let you know a major upgrade to OMNICAL! In this new version I added support for parallel processing through Python's built-in multiprocessing package, which gives a factor of 6 speed increase on my lab server. All the function calls stay the same, and the code automatically decides the number of processes to use, so you don't need to do anything to take advantage of the speed gain. 

Two things to keep in mind:
1) If for any reason you want to disable multiprocessing, you can give the kwarg nthread=1 in logcal() or lincal() to force single process.
2) The parallelization happens on the frequency axis, so if you are doing simulation/testing, you can stack multiple data sets on the frequency axis to take advantage of the speed gain.

Thanks a lot and happy new year!

Jeff