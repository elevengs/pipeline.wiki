## Steps

1. Foci detection follows these steps, largely adapted from Claire's notebook.
   1. The fluorescence channel's background intensity is removed by subtracting it from the original fluorescence channel.
      1. The [rolling ball algorithm](https://scikit-image.org/docs/stable/api/skimage.restoration.html#skimage.restoration.rolling_ball) estimates background intensity.
   2. Then, the fluorescence channel is denoised by adding the difference between it and the result of applying Gaussian blur (see [filters.unsharp_mask](https://scikit-image.org/docs/stable/api/skimage.filters.html#skimage.filters.unsharp_mask)).
   3. Next, Gaussian blur is applied to smooth any smaller scale blobs out of existence.
      1. The original notebook used a standard deviation of 0.5 pixels for the blur kernel, meaning only features around 1 pixel in size would be blurred. This is functionally equivalent to no blur at all.
         1. I found that a standard deviation of 1.2 pixels was far more accurate, meaning features around 2.4 pixels are removed.
   4. The lower threshold for blob intensity can either be set manually or be calculated using a variant of the [1.5 IQR rule](https://online.stat.psu.edu/stat200/lesson/3/3.2).
      1. The foreground pixels (any pixels inside a cell) are counted up and their intensities in the final blurred fluorescence image ranked.
         1. The threshold is median + k × IQR, where k was determined by experimentation to be best set around 2.0.
      2. This is my addition based on my observation that it produces very accurate results and requires no manual selection of a threshold.
   5. Blob detection uses the [Laplacian of Gaussian](https://en.wikipedia.org/wiki/Blob_detection#The_Laplacian_of_Gaussian) algorithm as before in Claire's code.
      1. Blobs are assigned to cells by [dilating the labels without overlap](https://scikit-image.org/docs/stable/api/skimage.segmentation.html#skimage.segmentation.expand_labels) (i.e. expanding the cells in every direction, but choosing the closer cell for pixels which would be covered by multiple cells) and checking which cell they land on.
   6. The result of each step for the region around each cell can be visualized in a matplotlib plot which can be automatically generated.
      1. See [Sample Stepwise Plots](https://github.com/elevengs/pipeline/wiki/Sample-Stepwise-Plots).
   7. The resulting information is saved in three CSV files:
      1. `cells.csv`
         1. Cell-indexed information, like the ID, group, FOV path, and dimensions, and more.
      2. `cell_layers.csv`
         1. Cell-indexed & fluorescence layer-indexed quantitative data.
            1. Cell ID, layer name, group, FOV path, number of foci on this layer in this cell, etc.
      3. `foci.csv`
         1. Focus-indexed data.
             1. Cell ID, layer ID, intensity values, coordinates, dimensions, etc. This is probably what you're interested in.

## Parameters

These parameters determine what kinds of patterns in the fluorescence channels are detected as foci, as well as how the stepwise plots are generated. They are also documented in the help entry for `src.quant.main`.

### `detection_threshold_method`  
Flag: `--detection-threshold-method`  
Default: `IQR_multiple`  
Type: `string`

What method to use to determine the intensity threshold for focus detection. `absolute` will use the value provided for `--absolute-detection-threshold`, `IQR_multiple` will use the median plus a multiple of the interquartile range of the pixel intensities inside cell boundaries, and `yen` will use [Yen's thresholding algorithm](https://scikit-image.org/docs/dev/api2/skimage2.filters.threshold_yen.html).

### `detection_threshold_scope`  
Flag: `--detection-threshold-scope`  
Default: `fov`  
Type: `string`

What scope a detection threshold should have. `fov` will calculate the detection threshold as to a particular field of view, and `cell` will calculate it as to a particular cell.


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
