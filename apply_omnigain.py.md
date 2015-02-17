Hi Saul,

I have rewritten a big chunk of code that deals with applying omnical results, and here's a new script you can use to apply xx and yy results to xy and yx uv files:

apply_omnigain.py [xy or yx file name] -x [.omnigain from xxcal] -y [.omnigain from yycal] -t [tag for output uv] -o [output directory not including uv file name]

example:

`apply_omnigain.py ~/data/PAPER/example/zen.2456620.64711.xx.uvcRRE -x ~/data/PAPER/example/64711_PSA128_xx.omnigain -y ~/data/PAPER/example/64711_PSA128_yy.omnigain -o ~/data/PAPER/example/ -t EXAMPLE`

Note that you cannot throw in xy and yx at the same time. I have ran a few tests but nowhere near exhausting, so please make a few plots after you get the result and let me know if there are bugs. 

Thanks a lot!

Jeff