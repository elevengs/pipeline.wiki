## Goal

Representative maps aim to show the average shapes of cells of various lengths and how fluorescent foci are distributed on those cells. This is similar to the [Spideymaps](https://github.com/d-foust/spideymaps) representative cell plots (see [Sample Images](https://github.com/elevengs/pipeline/wiki/Representative-Map-Sample-Images)).

## Steps

In each group of fields of view, the identified cells are aggregated to form a set of "representative cells."

1. Cells in the group are [stratified](https://github.com/elevengs/pipeline/wiki/Representative-Maps#Stratification) (usually into four strata) based on cell length.
2. Each cell map is [normalized](https://github.com/elevengs/pipeline/wiki/Representative-Maps#Normalization).
3. A representative cell is created for each stratum as an ["average"](https://github.com/elevengs/pipeline/wiki/Representative-Maps#Averaging) of all of its cells.
4. For each fluorescence channel, the foci from the underlying cells are [plotted on the representative cell](https://github.com/elevengs/pipeline/wiki/Representative-Maps#Plotting-Foci).

### Stratification

The cells are sorted by their [midline](https://github.com/elevengs/pipeline/wiki/Cell-Mapping#midline) length. Then, they are stratified into a configurable number of strata; the default is four. Each stratum is processed separately.

### Normalization

In a given stratum, the median midline length is used as a reference; a scaling transformation is applied to each cell that aligns its midline length with the reference. Then, the cell is rotated such that the line segment between its poles aligns with the reference cell, and translated to the origin. 

### Averaging

The representative cell boundary is fitted as follows:
1. Take a series of values $\theta$ (by default 500 from $-\pi$ to $\pi$).
2. For each $\theta$, sample a point at angle $\theta$ with respect to each normalized constituent cell's centroid on its boundary. See [Cell Mapping](https://github.com/elevengs/pipeline/wiki/Cell-Mapping) for a further explanation of this coordinate.
3. Take the arithmetic mean of those points over all cells.
4. Fit a [basis spline](https://en.wikipedia.org/wiki/B-spline) to that series of points.

Then, from its boundary, [the normal cell mapping process](https://github.com/elevengs/pipeline/wiki/Cell-Mapping) is followed to compute the pole locations, midline, and coordinate system.

### Plotting Foci

The same linear transformation used to normalize each individual cell is applied to the location of that cell's foci, and the resulting points are plotted on the representative cell. This may produce foci outside of the representative cell boundary if, for example, one cell has an abnormally thick profile and the representative cell does not.

Finally, the same points are mirrored across the vertical and horizontal lines bisecting the representative cell because the orientation of each individual cell is arbitrary.

## Sample Image

<img width="498" height="788" alt="image" src="https://github.com/user-attachments/assets/53e5b162-f034-476f-b67f-c39a02a36145" />
