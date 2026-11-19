These options change the appearance or generation process of the plots output by the [finalize](https://github.com/elevengs/pipeline/wiki/Finalize-%E2%80%90-Command-Line-Guide) function.

### `lengthwise_scatter_intensity_colorbar_min`  
Flag: `--lengthwise-scatter-intensity-colorbar-min`  
Default: `None`  
Type: `float`

Minimum focus intensity shown on the color bar in the length–location intensity plot (arbitrary units). `None` uses the 1st percentile of the plotted focus intensities.

### `lengthwise_scatter_intensity_colorbar_max`  
Flag: `--lengthwise-scatter-intensity-colorbar-max`  
Default: `None`  
Type: `float`

Maximum focus intensity shown on the color bar in the length–location intensity plot (arbitrary units). `None` uses the 99th percentile of the plotted focus intensities.

### `lengthwise_scatter_kde_colorbar_min`  
Flag: `--lengthwise-scatter-kde-colorbar-min`  
Default: `0.0`  
Type: `float`

Minimum probability density shown on the color bar in the length–location density plot.

### `lengthwise_scatter_kde_colorbar_max`  
Flag: `--lengthwise-scatter-kde-colorbar-max`  
Default: `4.0`  
Type: `float`

Maximum probability density shown on the color bar in the length–location density plot.

### `lengthwise_scatter_num_foci_colorbar_min`  
Flag: `--lengthwise-scatter-num-foci-colorbar-min`  
Default: `1`  
Type: `int`

Minimum focus count shown on the color bar in the length–location focus-count plot.

### `lengthwise_scatter_num_foci_colorbar_max`  
Flag: `--lengthwise-scatter-num-foci-colorbar-max`  
Default: `None`  
Type: `int`

Maximum focus count shown on the color bar in the length–location focus-count plot.

### `lengthwise_scatter_intensity_y_min`  
Flag: `--lengthwise-scatter-intensity-y-min`  
Default: `0.8`  
Type: `float`

Minimum cell length shown in the length–location plot colored by focus intensity (μm). Must be less than `lengthwise_scatter_intensity_y_max`.

### `lengthwise_scatter_intensity_y_max`  
Flag: `--lengthwise-scatter-intensity-y-max`  
Default: `2.1`  
Type: `float`

Maximum cell length shown in the length–location plot colored by focus intensity (μm).

### `lengthwise_scatter_kde_y_min`  
Flag: `--lengthwise-scatter-kde-y-min`  
Default: `0.8`  
Type: `float`

Minimum cell length shown in the length–location plot colored by probability density (μm). Must be less than `lengthwise_scatter_kde_y_max`.

### `lengthwise_scatter_kde_y_max`  
Flag: `--lengthwise-scatter-kde-y-max`  
Default: `2.1`  
Type: `float`

Maximum cell length shown in the length–location plot colored by probability density (μm).

### `lengthwise_scatter_num_foci_y_min`  
Flag: `--lengthwise-scatter-num-foci-y-min`  
Default: `0.8`  
Type: `float`

Minimum cell length shown in the length–location plot colored by focus count (μm). Must be less than `lengthwise_scatter_num_foci_y_max`.

### `lengthwise_scatter_num_foci_y_max`  
Flag: `--lengthwise-scatter-num-foci-y-max`  
Default: `2.1`  
Type: `float`

Maximum cell length shown in the length–location plot colored by focus count (μm).

### `rep_foci_colorbar_min`  
Flag: `--rep-foci-colorbar-min`  
Default: `0.0`  
Type: `float`

Minimum probability density shown on the color bar in the representative-cell foci plot. 

### `rep_foci_colorbar_max`  
Flag: `--rep-foci-colorbar-max`  
Default: `4.0`  
Type: `float`

Maximum probability density shown on the color bar in the representative-cell foci plot.

### `rep_foci_symmetrize`  
Flag: `--rep-foci-symmetrize`  
Default: `xy`  
Type: `string`

Which coordinate directions to mirror when combining foci on representative cells. `"x"` mirrors the first coordinate, `"y"` mirrors the second, and `"xy"` applies both mirror operations. Use an empty string (`""`) to disable mirroring.

### `rep_foci_n_strata`  
Flag: `--rep-foci-n-strata`  
Default: `4`  
Type: `int`

Number of length bins shown in the representative-cell foci plot. Must be at least 1; fewer groups are used if there are fewer cells.

### `rep_foci_scalebar_size_um`  
Flag: `--rep-foci-scalebar-size-um`  
Default: `1.0`  
Type: `float`

Length of the scalebar beneath the representative-cell foci plot (μm). Must be positive.

### `rep_foci_average_method`  
Flag: `--rep-foci-average-method`  
Default: `tukey_biweight_location`  
Type: `string`

Method used to average the aligned cell boundaries into representative cell geometry for the foci plot. `mean` uses the arithmetic mean - `tukey_biweight_location` uses a robust estimate that reduces the influence of outlying boundary coordinates. 

### `rep_intensity_colorbar_min`  
Flag: `--rep-intensity-colorbar-min`  
Default: `None`  
Type: `float`

Minimum fluorescence intensity shown on the color bar in the representative-cell intensity plot (arbitrary units). `None` uses the lowest finite intensity across the length strata.

### `rep_intensity_colorbar_max`  
Flag: `--rep-intensity-colorbar-max`  
Default: `None`  
Type: `float`

Maximum fluorescence intensity shown on the color bar in the representative-cell intensity plot (arbitrary units). `None` uses the highest finite intensity across the length strata.

### `rep_intensity_symmetrize`  
Flag: `--rep-intensity-symmetrize`  
Default: `xy`  
Type: `string`

Which coordinate directions to mirror when combining fluorescence intensity on representative cells. `"x"` mirrors the first coordinate, `"y"` mirrors the second, and `"xy"` applies both mirror operations. Use an empty string (`""`) to disable mirroring.

### `rep_intensity_n_strata`  
Flag: `--rep-intensity-n-strata`  
Default: `4`  
Type: `int`

Number of length bins shown in the representative-cell fluorescence intensity plot. Must be at least 1; fewer groups are used if there are fewer cells.

### `rep_intensity_scalebar_size_um`  
Flag: `--rep-intensity-scalebar-size-um`  
Default: `1.0`  
Type: `float`

Length of the scalebar beneath the representative-cell fluorescence intensity plot (μm). Must be positive.

### `rep_intensity_average_method`  
Flag: `--rep-intensity-average-method`  
Default: `tukey_biweight_location`  
Type: `string`

Method used to average the aligned cell boundaries into representative cell geometry for the fluorescence intensity plot. `mean` uses the arithmetic mean - `tukey_biweight_location` uses a robust estimate that reduces the influence of outlying boundary coordinates.

