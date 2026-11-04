## Steps

1. For each group, each focus is plotted as a point on a scatter plot: the x-coordinate is the [polarized distance from the midline](https://github.com/elevengs/pipeline/wiki/Cell-Mapping#polarity) and the y-coordinate is the length of the cell (from short cells on the top to longer cells on the bottom).
2. Black lines are drawn to mark where a focus would lie outside the boundary of a cell. 
3. A dashed black line is drawn down the middle of the plot, i.e. where a mid-cell focus would appear.
4. Foci are colored according to the spatial probability density at their location using [Gaussian kernel probability density estimation](https://github.com/scipy/scipy/blob/v1.18.0/scipy/stats/_kde.py#L38-L742).

## Sample Image

<img width="872" height="500" alt="image" src="https://github.com/user-attachments/assets/6a6dfa28-d03e-490e-a269-7980489000bb" />
