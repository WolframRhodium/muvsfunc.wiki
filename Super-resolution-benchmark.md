# Super-resolution benchmark

## Experimental settings

_Testing Dataset_: 100 private anime images, 1920 x 1080

_SR Algorithms_: [Super-Resolution-Zoo (b575c32)](https://github.com/WolframRhodium/Super-Resolution-Zoo/tree/b575c32669b70cd031ae72f52bed396efb0ce171)

_Evaluation methods_: [PSNR](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio), [WaDIQaM (FR/NR, dataset="tid", top="weighted")](https://github.com/dmaniry/deepIQA/tree/51dece994d73f43dbd2ea44d3f2ef581014194ad)

A RGB high-resolution (HR) image is first downscaled by a factor of 2 using Catmull-Rom (`resize.Bicubic(filter_param_a=0, filter_param_b=0.5)`), then the low-resolution (LR) image is upscaled by a factor of 2 using a super-resolution algorithm (`patch_size=image.size`), resulting in a super-resolved (SR) image.

The `WaDIQaM_FR` and `PSNR` scores are evaluated between the cropped (`left=16, right=16, top=12, bottom=12`) HR-SR image pair. `PSNR` is evaluated in luma color space.

The `WaDIQaM_NR` score is evaluated on the cropped (`left=16, right=16, top=12, bottom=12`) SR image.

## Results

Algorithm | PSNR, higher is better (std) | WaDIQaM_FR, lower is better (std) | WaDIQaM_NR, lower is better (std)
:---------------------------:|:---------------:|:--------------:|:---------------:
 _Origin_                    | 100.000 (0.000) | 11.915 (1.253) | 37.828 (11.788)
 EDSR (baseline)             |  48.481 (3.230) | 11.934 (1.875) | 38.609 (11.782)
 CARN-Mobile                 |  47.025 (3.378) | 12.231 (2.222) | 38.706 (11.760)
 waifu2x (upconv7, noise=-1) |  45.466 (3.397) | 14.745 (3.074) | 40.570 (11.637)
 Catmull-Rom                 |  41.382 (4.344) | 21.855 (5.270) | 44.157 (10.887)

**Please note that the results may be _biased_** (model conversion may be wrong, the experiment setting is ideal, etc).
