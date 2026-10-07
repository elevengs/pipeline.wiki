# Cell mapping

To get the position of a focus relative to its parent cell from absolute image coordinates, each cell is mapped as follows.

## Cell outline and poles

The pipeline fits basis splines to the contour of the cell mask. This outline is used to estimate the locations of the cell poles with a simple heuristic: the poles are the two points on the outline, opposite each other, that are separated by the greatest straight-line distance.

## Midline

The cell midline is computed from the two estimated poles and the cell outline:

1. A ray is drawn from the cell centroid to the estimated pole.
2. For many angles $\theta$ between $0$ and $\pi$, the ray is rotated about the centroid by $\theta$, both clockwise and counterclockwise. This produces two rays, one pointing above the pole and one below.
3. The midpoint between the two points where those rays intersect the cell outline is taken to be on the midline.
4. The resulting series of points is fit with a basis spline.

<img width="900" height="384" alt="diagram" src="https://github.com/user-attachments/assets/72f8faee-e466-46a0-bb3c-285599155810" />

*Diagram illustrating how the midline is identified.*

## Focus coordinates

The midline is used to describe the location of each focus with two coordinates:

- $l'$: the longitudinal position along the midline, following the [`colicoords`](https://doi.org/10.1371/journal.pone.0217524) system (Smit et al., 2019).
- $r$: the orthogonal distance from the midline.

### Polarity

The sign of $l'$ is arbitrary. To define a similar coordinate with uniform meaning, the polarity of each cell is defined as the sign of the mean $l'$ across the foci in that cell. Each $l'$ is multiplied by this value, yielding $l$.

For a cell with only one focus, the positive $l$ direction points toward the pole containing that focus.