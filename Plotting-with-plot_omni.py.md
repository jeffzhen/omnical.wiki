OMNICAL V2.5.7 01/26/2015
**WORK IN PROGRESS**
**NOTE** Make sure to check out the options common to all plot types at the end. Explanations for what these file types are can be found on [the calibration product wiki page](https://github.com/jeffzhen/omnical/wiki/Calibration-products).

**Plot chi^2 in .omnichisq**

![opchisq](https://drive.google.com/uc?id=0B995HUVcBGKYYjhiU05JWXhWekE)


**Plot antenna gain solutions in .omnigain**

![opgain](https://drive.google.com/uc?id=0B995HUVcBGKYbVAzVGxVcTQtRXM)


**Plot best visibility fits for unique baseline types in .omnifit**

![opfit](https://drive.google.com/uc?id=0B995HUVcBGKYWF95MjFSQXRrWm8)


**Plot data sets in UV files**

![opuv](https://drive.google.com/uc?id=0B995HUVcBGKYcC02N1JqY21wQUE)

Due to naming conventions, the code cannot automatically locate the redundantinfo file (.binfo or .bin), so you must supply the path using `-i`.

**Universal options**

`-m` specifies the plotting mode for .omnigain and .omnifit. By default it's plotting the phase, and valid options are 'amp', 'phs', 'real', 'imag'.

`-t` and `-f` are used to specify the time and frequency index. They are mandatory for plotting UV file, and optional for other types. When you specify one of them for non_UV file, it takes one slice out of the waterfall and plot a curve.

`-i` specifies the redundant info file to use. For plots other than UV files, this can be automatically located and is optional.

`-r` specified the plot range. Use a single number such as `-r 1` to set range to [-1, 1] (automatically [0,1] for chi^2), or use a pair of numbers such as `-r 1_2` to set range to [1, 2].

`-o` specifies the output file to be stored.

`-s` suppresses the pop-up plot for batch producing plots.

`--overwrite` overwrites output file if exists.

