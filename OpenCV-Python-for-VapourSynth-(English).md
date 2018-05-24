# OpenCV-Python for VapourSynth
This tutorial focuses on the installation and application of OpenCV-Python for VapourSynth.

## Installation with pip
The installation part targets Windows platform, but similar methods should also work on other platforms.

1. Install pip (It should have been installed after you install Python normaly) and make sure it works (for example, type `pip -V` in the shell to check the version of pip).

2. Compile NumPy and OpenCV-Python or download prebuilt packages from [NumPy](https://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy) and [OpenCV-Python](https://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv). 

3. Install the two packages by typing `pip install *.whl` in the shell.

4. Check installation by typing 
```python
import numpy as np
print(np.__version__)

import cv2
print(cv2.__version__)
```
in Python terminal.

## Using OpenCV-Python in VapourSynth
The functions in OpenCV-Python cannot be involked by simply typing `clip = cv2.gaussianFilter(clip)` since they work on NumPy arrays.
To use them conveniently, I have written the [muvsfunc_numpy.py](https://github.com/WolframRhodium/muvsfunc/blob/master/Collections/muvsfunc_numpy.py) to support the usage.

To make OpenCV-Python's functions work on VapourSynth, you only need to define a function (pipeline) which input one or many NumPy arrays and output one NumPy array, as demonstrated in the following examples.

It should be noted that different OpenCV's filters have different requirments on the formats of inputs. You'd better check them before you use them.

In the following examples, I assumed that the script has been imported by `import muvsfunc_numpy as mufnp`.

### Gaussian blur on grayscale
Pure VapourSynth:
```python
sigma = 1.0
gray = core.tcanny.TCanny(gray, sigma=sigma, mode=-1)
```
OpenCV-Python
```python
sigma = 1.0
ksize = (round(sigma*3)*2+1, round(sigma*3)*2+1)
gaussian_core = lambda img: cv2.GaussianBlur(img, ksize=ksize, sigmaX=sigma)
gray = mufnp.numpy_process(gray, gaussian_core)
```

I like to denote a function which inputs and outputs NumPy data by suffix `_core`.

### Detail enhancement on RGB using [Domain Transform](http://inf.ufrgs.br/~eslgastal/DomainTransform/)
To the best of our knowledge, there is no implementation of DT on VapourSynth.
Thus OpenCV with a large library of filters greatly extends the choices of filters.

OpenCV-Python
```python
enhance_core = lambda img: cv2.detailEnhance(img)
rgb = mufnp.numpy_process(rgb, gaussian_core, per_plane=False)
# per_plane=False is required since we filter all of the three channels simultaneously
```

### Canny edge detector
Filters that all belongs to OpenCV library can be chained together in a single function. This enables complex pipeline and also might improves the performance.

Pure VapourSynth:
```python
sigma = 1.0
gray = core.tcanny.TCanny(gray, sigma=sigma, mode=-1)
```

OpenCV-Python
```python
# This time we define a function explicitly rather than using anonymous function
def canny_core(img):
    blur = cv2.GaussianBlur(img, ksize=(7, 7), sigmaX=1)
    edge = cv2.Canny(blur, threshold1=1.0, threshold2=8.0)
    return edge

gray = mufnp.numpy_process(gray, canny_core)
```

(The two results different from each other. I don't figure out the reason and also not care about it.)

## Limitation
1. Currently the temporal filters do not work. Specifically, I do not figure out how to use them inside VapourSynth's [std.ModifyFrame](http://www.vapoursynth.com/doc/functions/modifyframe.html), which is the filter used to support NumPy-based filters.
2. Some OpenCV's filters like [cv2.denoise_TVL1](https://docs.opencv.org/3.4.1/d1/d79/group__photo__denoise.html#ga7602ed5ae17b7de40152b922227c4e4f) also do not work. They have a parameter where the result will be stored, but I can't copy the results to VapourSynth's output arrays.