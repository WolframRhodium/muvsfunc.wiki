`muvs` is an experimental interface to VapourSynth. It features
* [Unified infix expression syntax for `std.Expr` and `std.Lut/Lut2`](#Unified-infix-expression-syntax)
* [Simple common sub-expression elimination for `std.Expr`](#Common-sub-expression-elimination)
* [Simple plane extraction syntax](#Simple-plane-extraction-syntax)
* [Code transformation](#Code-transformation)
* [Dynamic method](#Dynamic-method)
* [Known issues](#Known-issues)

Most of the existing VapourSynth-Python code is legacy code in this interface, 
except the syntax for clip concatenation and multiplication is abandoned.

Use `std.Splice([clip1, clip2, clip3])` for `clip1 + clip2 + clip3` and `std.Loop(clip, times=N)` for `clip * N` instead.

## Usage
The following header is suggested in `.vpy` file.
```python3
import vapoursynth as vs
from muvs import core, options, pollute

# functions for expression
from muvs import Abs, Exp, Not, Log, Sqrt, Min, Max, Conditional

# import mvsfunc as mvf
# ...

pollute()
```

`pollute` is used for automatic pollution to modules using vapoursynth. It must be executed after all import statements. `__main__` and `__vapoursynth__` will never be polluted.

_(Although automatic pollution is feasible, it is encouraged to pollute modules manually for clarity, e.g._
```python3
import havsfunc as haf
import mvsfunc as mvf
import muvsfunc as muf

pollute(haf, mvf, muf)
```

## Unified infix expression syntax
Instead of [writting postfix expression](https://github.com/HomeOfVapourSynthEvolution/havsfunc/blob/338e57f2d43106a80de21e9ef75c606bc9f54089/havsfunc.py#L423)
```python3
# from havsfunc.DeHalo_alpha
darkstr = 1.0
brightstr = 1.0
them = core.std.Expr([clp, remove], expr=[f'x y < x x y - {darkstr} * - x x y - {brightstr} * - ?'])
```

you can write
```python3
options.enable_arithmetic_expr()

darkstr = 1.0
brightstr = 1.0
them = Conditional(clp < remove, clp - (clp - remove) * darkstr, clp - (clp - remove) * brightstr)

# options.disable_arithmetic_expr()
```

Note that `them` is computed lazily. `.compute()` method can be used to get the lazily computed value
```python3
them = them.compute(planes=0)
```

Laziness encourages the fusion of expression evaluations, as demonstrated in the following polynomial evaluation using Horner’s scheme
```python3
from typing import Iterable
import numbers

def polyval(p: Iterable[numbers.Real], x: muvs._VideoNode) -> muvs._VideoNode:
    p = iter(p)

    y = next(p)
    for coeff in p:
        y = y * x + coeff

    return y.compute()

res = polyval([1, 2, 3], src)
# res = core.std.Expr(clips=[src], expr='1.0 x * 2.0 + x * 3.0 +')
```

---

`std.Lut/std.Lut2` is used if available, which can also be specified by the parameter `use_lut`:
```python3
with options.expr(), options.record("test_output.vpy"):
    clip_a = core.std.BlankClip(format=vs.GRAY8)

    flt_a = ((clip_a ** 3.5) + 0.75 * clip_a) / 2
    flt_a = flt_a.compute(use_lut=True)

    flt_a.set_output()
```

executes

```python3
# ...... (headers)

# output: 640 x 480, Gray8, 240 frames, 24/1 fps
clip0 = core.std.BlankClip(format=vs.PresetFormat.GRAY8)

clip1 = core.std.Lut(clip=clip0, function=lambda x: min(max(int((((x ** 3.5) + (0.75 * x)) / 2.0) + 0.5), 0), 255), bits=8)

clip1.set_output()
```

And
```python3
with options.record("test_output.vpy"), options.expr():
    clip_a = core.std.BlankClip(format=vs.GRAY8)
    clip_b = core.std.BlankClip(format=vs.GRAY8)

    flt = (clip_b * clip_a / 255 + 0.75 * clip_a) / 2
    flt = flt.compute(use_lut=True)

    flt.set_output()
```

executes
```python3
# output: 640 x 480, Gray8, 240 frames, 24/1 fps
clip0 = core.std.BlankClip(format=vs.PresetFormat.GRAY8)

# output: 640 x 480, Gray8, 240 frames, 24/1 fps
clip1 = core.std.BlankClip(format=vs.PresetFormat.GRAY8)

clip2 = core.std.Lut2(clipa=clip1, clipb=clip0, function=lambda x, y: min(max(int(((((x * y) / 255.0) + (0.75 * y)) / 2.0) + 0.5), 0), 255), bits=8)

clip2.set_output()
```

### Example: [Ridge Detection](https://docs.opencv.org/master/d4/d36/classcv_1_1ximgproc_1_1RidgeDetectionFilter.html)
[Source from OpenCV](https://github.com/opencv/opencv_contrib/blob/40b238b01db2d7f06df63c20a2e36d18089de8d1/modules/ximgproc/src/ridgedetectionfilter.cpp) (default params)
```Python3
from muvs import core, pollute, options, Sqrt
import mvsfunc as mvf
pollute(mvf)

def ridge_detection(clip):
    bits = clip.format.bits_per_sample
    clip = mvf.Depth(clip, 32)

    Sobel_x = lambda clip: clip.std.Convolution([-1, 0, 1, -2, 0, 2, -1, 0, 1])
    Sobel_y = lambda clip: clip.std.Convolution([-1, -2, -1, 0, 0, 0, 1, 2, 1])

    sbx = Sobel_x(clip)
    sby = Sobel_y(clip)
    sbxx = Sobel_x(sbx)
    sbyy = Sobel_y(sby)
    sbxy = Sobel_y(sbx)

    with options.expr():
        sb2xx = sbxx * sbxx
        sb2yy = sbyy * sbyy
        sb2xy = sbxy * sbxy
        sbxxyy = sbxx * sbyy
        rootex = sb2xx + (sb2xy + sb2xy + sb2xy + sb2xy) - (sbxxyy + sbxxyy) + sb2yy
        root = Sqrt(rootex)
        ridgexp = (sbxx + sbyy) + root
        res = (0.5 * ridgexp).compute()

    return mvf.Depth(res, bits)
```

## Common sub-expression elimination
Common sub-expressions in `std.Expr` are eliminated. In the following example,
```python3
flt = (clip_a + clip_b * clip_b) * (clip_a + clip_b * clip_b)
```
`x y y * + x y y * + *` is translated to `x y dup * + dup *`.

## Simple plane extraction syntax
`clip.Y` can be used to extract the Y channel from a YUV clip. `clip.U`, `clip.V` can also be used to extract chrominance components. 

It is not legal to use `clip.Y` in an RGB clip.

## Code transformation
```python
options.start_recording("transformed_code.vpy")

# code to be recorded

options.end_recording()
```
Calls to VapourSynth functions will be written to the file `transformed_code.vpy`.

For example, 
```python3
with options.record("hqdering_mod.vpy"):
    src = core.std.BlankClip(width=1920, height=1080, format=vs.YUV420P8)
    flt = core.resize.Bicubic(src, 1280, 720, format=vs.YUV420P16)
    res = haf.HQDeringmod(flt).resize.Bicubic(format=vs.YUV420P10)
    res.set_output()
```

writes
```python3
import vapoursynth as vs
from vapoursynth import core

core.add_cache = True
core.num_threads = 8
core.max_cache_size = 4096

# output: 1920 x 1080, YUV420P8, 240 frames, 24/1 fps
clip0 = core.std.BlankClip(width=1920, height=1080, format=vs.PresetFormat.YUV420P8)

# width: 1920 -> 1280, height: 1080 -> 720, format: YUV420P8 -> YUV420P16
clip1 = core.resize.Bicubic(clip=clip0, width=1280, height=720, format=vs.PresetFormat.YUV420P16)

clip2 = core.std.Convolution(clip=clip1, matrix=[1, 2, 1, 2, 4, 2, 1, 2, 1], planes=[0])

clip3 = core.std.Convolution(clip=clip2, matrix=[1, 1, 1, 1, 1, 1, 1, 1, 1], planes=[0])

clip4 = core.ctmf.CTMF(clip=clip1, radius=2, planes=[0])

# output: 1280 x 720, YUV420P16, 240 frames, 24/1 fps
clip5 = core.std.Expr(clips=[clip1, clip3, clip4], expr=['x y - x z - * 0 < x x y - abs x z - abs < y z ? ?', '', ''])

clip6 = core.std.Median(clip=clip5, planes=[0])

clip7 = core.std.Convolution(clip=clip6, matrix=[1, 2, 1, 2, 4, 2, 1, 2, 1], planes=[0])

clip8 = core.std.MakeDiff(clipa=clip6, clipb=clip7, planes=[0])

clip9 = core.std.MakeDiff(clipa=clip1, clipb=clip5, planes=[0])

clip10 = core.rgvs.Repair(clip=clip8, repairclip=clip9, mode=[1, 0, 0])

# output: 1280 x 720, YUV420P16, 240 frames, 24/1 fps
clip11 = core.std.Expr(clips=[clip10, clip8], expr=['x 32768 - abs y 32768 - abs <= x y ?', '', ''])

clip12 = core.std.MergeDiff(clipa=clip5, clipb=clip11, planes=[0])

clip13 = core.rgvs.Repair(clip=clip1, repairclip=clip12, mode=[24, 0, 0])

# output: 1280 x 720, YUV420P16, 240 frames, 24/1 fps
clip14 = core.std.Expr(clips=[clip13, clip1], expr=['  x   y  >    x   y  -  abs  771.0 <=  x    x   y  -  abs  1542.0 >=  y    y    x   y  -  1542.0   x   y  -  abs  - * 0.0012970168612191958 * +  ? ?     x   y  -  abs  3084.0 <=  x    x   y  -  abs  6168.0 >=  y    y    x   y  -  6168.0   x   y  -  abs  - * 0.00032425421530479895 * +  ? ?  ? ', '', ''])

clip15 = core.std.Sobel(clip=clip1, planes=[0])

clip16 = core.std.Expr(clips=clip15, expr=['x 15420 < 0 x ?', ''])

clip17 = core.std.Median(clip=clip16, planes=[0])

clip18 = core.misc.Hysteresis(clipa=clip17, clipb=clip16, planes=[0])

clip19 = core.std.Maximum(clip=clip18, planes=[0], coordinates=[1, 1, 1, 1, 1, 1, 1, 1])

clip20 = core.std.Inflate(clip=clip19, planes=[0])

clip21 = core.std.Inflate(clip=clip18, planes=[0])

clip22 = core.std.Minimum(clip=clip21, planes=[0])

# output: 1280 x 720, YUV420P16, 240 frames, 24/1 fps
clip23 = core.std.Expr(clips=[clip20, clip22], expr=['x 65535 y - * 65535 /', ''])

clip24 = core.std.MaskedMerge(clipa=clip1, clipb=clip14, mask=clip23, planes=[0], first_plane=True)

# format: YUV420P16 -> YUV420P10
clip25 = core.resize.Bicubic(clip=clip24, format=vs.PresetFormat.YUV420P10)

clip25.set_output()
```


## Dynamic-method
Dynamically-created custom method.
```python3
# simple registration
core.RG = core.rgvs.RemoveGrain # 'name' must start with uppercase letter
core.GaussianBlur = lambda clip, sigma=1.0: core.tcanny.TCanny(clip, sigma=sigma, mode=-1)


# register all functions under 'std' namespace
namespace = core.std

func_dict = {func_name: getattr(namespace, func_name) for func_name in namespace.get_functions().keys()}
core.register_functions(**func_dict)


# usage
blur = clip.RG(4).GaussianBlur(0.5)
sharp_diff = clip.MakeDiff(blur)
sharp = clip.MergeDiff(sharp_diff)
```

## Known issues

[Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) objects with no proper definitions of `__repr__` method can not be exported currently.

```python3
# exporting haf.LSFmod()

clip22 = core.std.Lut(clip=clip21, function=<function LSFmod.<locals>.get_lut3 at 0x0000026C0DE022F0>)
```