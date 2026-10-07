To get the position of a focus relative to its parent cell from absolute image coordinates, each cell is "mapped." This is to say that certain features of the cell are computed and their locations determined, so that instead of having a simple mask, we have more detailed information about the cells.

## [Cell Outline](https://github.com/elevengs/pipeline/blob/master/src/quant/ezmaps/boundary.py) and [Poles](https://github.com/elevengs/pipeline/blob/master/src/quant/ezmaps/pole.py)

1. The pipeline fits [basis splines](https://en.wikipedia.org/wiki/B-spline) to the contour of the cell mask.
2. This outline is used to estimate the locations of the cell poles with a simple heuristic: the poles are the two points on the outline, opposite each other, that are separated by the greatest straight-line distance.

## [Midline](https://github.com/elevengs/pipeline/blob/master/src/quant/ezmaps/midline.py)

The cell midline is computed from the two estimated poles and the cell outline:

1. A ray is drawn from the cell [centroid](https://en.wikipedia.org/wiki/Centroid) to the estimated pole.
2. For many angles $\theta$ between $0$ and $\pi$, the ray is rotated about the centroid by $\theta$, both clockwise and counterclockwise. This produces two rays, one pointing above the pole and one below.
3. The midpoint between the two points where those rays intersect the cell outline is taken to be on the midline.
4. The resulting series of points is fit with a basis spline.

<img width="900" height="384" alt="diagram" src="https://github.com/user-attachments/assets/72f8faee-e466-46a0-bb3c-285599155810" />

*Diagram illustrating how the midline is identified.*

## [Focus Coordinates](https://github.com/elevengs/pipeline/blob/master/src/quant/ezmaps/find.py)

The midline is used to describe the location of each focus with two coordinates (the [`CellPoint` class](https://github.com/elevengs/pipeline/blob/master/src/quant/ezmaps/find.py#L5)):

- `midline_position_px`: the longitudinal position along the midline, following the [`colicoords`](https://doi.org/10.1371/journal.pone.0217524) system.
- `offset_from_midline_px`: the orthogonal distance from the midline.

### Polarity

The sign of `midline_position_px` is arbitrary. To define a similar coordinate with uniform meaning, the polarity of each cell is defined as the sign of the mean `midline_position_px` across the foci in that cell. Each `midline_position_px` is multiplied by this value, yielding `midline_position_pol_px`.

For a cell with only one focus, the positive `midline_position_pol_px` direction points toward the pole containing that focus.