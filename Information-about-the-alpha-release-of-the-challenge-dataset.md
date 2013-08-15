As described in the handbook, the dataset being released in August 2013 is an "alpha release".  Thorough validation of this set of simulations will take place over the next ~2 months before the release of the full, final dataset.  

The basic caveat that these simulations may have minor issues and bugs; while we will be carrying out validation, we would welcome participants to raise any problems/issues they find!

Aside from this basic caveat, here is a list of known issues:

1. As described in the handbook, each branch contains 10 fields, each with 20 "subfields".  These subfields are really just convenient ways to divide up the galaxies in some region, and hence they correspond to the same shear field and PSF.  However, just in this alpha release, there is a different PSF for each subfield.  This will be rectified in the final release of simulated data.

2. For the case of constant shear and constant PSF, methods that apply a weight to each galaxy may find they systematically apply different weights based on whether a galaxy is along the PSF ellipticity or orthogonal to it.  As a result, shape noise is imperfectly canceled, giving rise to spurious ellipticity along the direction of the PSF ellipticity that is due to selection bias rather than a true failure to remove the PSF ellipticity from the galaxy shapes (this is a known issue, e.g., see Miller et al. 2013). For the final release of simulations, we will (a) provide some quantification of this effect, which will be most important for schemes that weight aggressively based on S/N, and (b) allow participants to submit shear catalogs with weights rather than just a single shear for the field, which means that we can force the weights to be identical for 90-degree rotated galaxy pairs, removing this selection bias.
