`muvs` is an experimental interface to VapourSynth. It features
* [Infix expression for `std.Expr`](#Infix-expression)
* [Simple plane extraction syntax](#Simple-plane-extraction-syntax)
* [Code transformation](#Code-transformation)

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

# custom modules
import havsfunc as haf
import mvsfunc as mvf
import muvsfunc as muf

pollute(haf, mvf, muf) # ** required to modify their symbol tables
```

## Infix expression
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
them = Conditional(clp < remove, clp - (clp - remove) * darkstr, clp - (clp - remove) * darkstr)
```

Note that `them` is not computed eagerly. 

If that is desired, `.compute()` method can be used
```python3
them = them.compute(planes=0)
```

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
    res = haf.HQDeringmod(src)
    res.set_output()
```

writes
```python3
import vapoursynth as vs
from vapoursynth import core

# output: 1920 x 1080, YUV420P8, 240 frames, 24/1 fps
clip0 = core.std.BlankClip(width=1920, height=1080, format=vs.PresetFormat.YUV420P8)

clip1 = core.std.Convolution(clip=clip0, matrix=[1, 2, 1, 2, 4, 2, 1, 2, 1], planes=[0])

clip2 = core.std.Convolution(clip=clip1, matrix=[1, 1, 1, 1, 1, 1, 1, 1, 1], planes=[0])

clip3 = core.ctmf.CTMF(clip=clip0, radius=2, planes=[0])

# output: 1920 x 1080, YUV420P8, 240 frames, 24/1 fps
clip4 = core.std.Expr(clips=[clip0, clip2, clip3], expr=['x y - x z - * 0 < x x y - abs x z - abs < y z ? ?', '', ''])

clip5 = core.std.Median(clip=clip4, planes=[0])

clip6 = core.std.Convolution(clip=clip5, matrix=[1, 2, 1, 2, 4, 2, 1, 2, 1], planes=[0])

clip7 = core.std.MakeDiff(clipa=clip5, clipb=clip6, planes=[0])

clip8 = core.std.MakeDiff(clipa=clip0, clipb=clip4, planes=[0])

clip9 = core.rgvs.Repair(clip=clip7, repairclip=clip8, mode=[1, 0, 0])

# output: 1920 x 1080, YUV420P8, 240 frames, 24/1 fps
clip10 = core.std.Expr(clips=[clip9, clip7], expr=['x 128 - abs y 128 - abs <= x y ?', '', ''])

clip11 = core.std.MergeDiff(clipa=clip4, clipb=clip10, planes=[0])

clip12 = core.rgvs.Repair(clip=clip0, repairclip=clip11, mode=[24, 0, 0])

# output: 1920 x 1080, YUV420P8, 240 frames, 24/1 fps
clip13 = core.std.Expr(clips=[clip12, clip0], expr=['  x   y  >    x   y  -  abs  3.0 <=  x    x   y  -  abs  6.0 >=  y    y    x   y  -  6.0   x   y  -  abs  - * 0.3333333333333333 * +  ? ?     x   y  -  abs  12.0 <=  x    x   y  -  abs  24.0 >=  y    y    x   y  -  24.0   x   y  -  abs  - * 0.08333333333333333 * +  ? ?  ? ', '', ''])

clip14 = core.std.Sobel(clip=clip0, planes=[0])

clip15 = core.std.Expr(clips=clip14, expr=['x 60 < 0 x ?', ''])

clip16 = core.std.Median(clip=clip15, planes=[0])

clip17 = core.misc.Hysteresis(clipa=clip16, clipb=clip15, planes=[0])

clip18 = core.std.Maximum(clip=clip17, planes=[0], coordinates=[1, 1, 1, 1, 1, 1, 1, 1])

clip19 = core.std.Inflate(clip=clip18, planes=[0])

clip20 = core.std.Inflate(clip=clip17, planes=[0])

clip21 = core.std.Minimum(clip=clip20, planes=[0])

# output: 1920 x 1080, YUV420P8, 240 frames, 24/1 fps
clip22 = core.std.Expr(clips=[clip19, clip21], expr=['x 255 y - * 255 /', ''])

clip23 = core.std.MaskedMerge(clipa=clip0, clipb=clip13, mask=clip22, planes=[0], first_plane=True)

clip23.set_output()
```

[Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) objects can not be exported currently.

```python3
# exporting haf.LSFmod()

clip22 = core.std.Lut(clip=clip21, function=<function LSFmod.<locals>.get_lut3 at 0x0000026C0DE022F0>)
```
