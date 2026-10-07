## Steps

## Parameters

These parameters determine what kinds of patterns in the fluorescence channels are detected as foci, as well as how the stepwise plots are generated. They are also documented in the help entry for `src.quant.main`.

### `detection_threshold_method`  
Flag: `--detection-threshold-method`  
Default: `IQR_multiple`  
Type: `string`

What method to use to determine the intensity threshold for focus detection. `absolute` will use the value provided for `--absolute-detection-threshold`, and `IQR_multiple` will use the median plus a multiple of the interquartile range of the pixel intensities inside cell boundaries.

### `absolute_detection_threshold`  
Flag: `--absolute-detection-threshold`  
Default: `1.0`  
Type: `float`

What absolute intensity value a putative focus must surpass in order to be detected (arbitrary intensity units).

### `IQR_multiple`  
Flag: `--IQR-multiple`  
Default: `2.0`  
Type: `float`

Multiple of the IQR above the median fluorescence intensity inside the foreground (all cells) which a focus must surpass to qualify for detection (no units). Decrease this to detect dimmer foci.

### `min_sigma`  
Flag: `--detect-min-sigma`  
Default: `2.0`  
Type: `float`

Minimum Gaussian blur kernel standard deviation used for Laplacian of Gaussian foci detection (no units). Decrease this to detect smaller foci.

### `max_sigma`  
Flag: `--detect-max-sigma`  
Default: `3.8`  
Type: `float`

Maximum Gaussian blur kernel standard deviation used for Laplacian of Gaussian foci detection (no units). Increase this to detect larger foci.

### `num_sigma`  
Flag: `--detect-num-sigma`  
Default: `20`  
Type: `float`

Number of Gaussian blur kernel standard deviations used for Laplacian of Gaussian foci detection (no units). Increase this to differentiate foci more precisely as to their size.

### `overlap`  
Flag: `--overlap`  
Default: `0.75`  
Type: `float`

Maximum percent overlap between two foci before the smaller is discarded.

### `expand_by`  
Flag: `--expand-by`  
Default: `2`  
Type: `int`

Distance (in pixels) to expand each cell label in every direction by for the purpose of assigning foci to it. Increase this to detect foci further outside the edge of a cell label.

### `plot_crop_margin`  
Flag: `--plot-crop-margin`  
Default: `3`  
Type: `int`

Margin (in pixels) to show around the cell contour for the stepwise plots.

### `bg_sub_radius`  
Flag: `--bg-sub-radius`  
Default: `1.5`  
Type: `float`

Width (in pixels) of the kernel for background subtraction. Increase this to take into account further out pixels in assigning the background intensity for a given pixel.

### `denoise_radius`  
Flag: `--denoise-radius`  
Default: `2.0`  
Type: `float`

Width (in pixels) of the kernel for denoising. Increase this to smooth features on a larger scale in the denoising stage.

### `denoise_amount`  
Flag: `--denoise-amount`  
Default: `6.0`  
Type: `float`

Magnitude of the denoise operation (no units). Increase this to smooth noise features to a greater extent.

### `gaussian_sigma`  
Flag: `--gaussian-sigma`  
Default: `1.2`  
Type: `float`

Standard deviation of the Gaussian blur kernel (in pixels). Increase this to blur together features that are farther apart.
