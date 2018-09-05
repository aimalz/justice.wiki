## Ongoing Ideas

_Special thanks to David Hogg_

### Better metric

- make it chisquare of arclength
- arclength must be relative to reference to account for different noise levels, or arclength relative to sum of both originals, then inverse transformation for symmetry, relative to null of no-overlap

complete sine/cosine basis -- rotation into space will look like linear fit, penalize high amplitude on high frequency modes --> probability, prior on frequency or number of modes, that would be a posterior probability

linearly interpolate one and get probability of other under same model

minimize 2nd derivative/sharpness

try different noise levels

try crazy outlier points, try arclength over all droppings of single point

many bands -- share shift but stretch will differ, can make a prior

### Regularization

- always looking at 3 year segment centered on overlap so never penalized by too long, enforce that there is overlap
- prior to make product of stretches = 1

chunks?

trigger time? probably not provided

regularizing erros: probably happens in space of variance, should be sensitive to shift in y, stretch in y, just need ratio of initial and final y values and initial variances

### Clustering

check symmetry requirements of distance metrics for clustering, i.e. tSNE needs convexity and symmetry

hierarchical clustering by combining best fits, reverse merger tree "active learning", both way branching is logN so we can visually monitor as we add new things

need a way to split out again, add one new thing, check against everything elses