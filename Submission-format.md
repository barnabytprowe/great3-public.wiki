This page describes the files to be uploaded to [the leaderboard website](http://great3.projects.phys.ucl.ac.uk/leaderboard) for scoring.  This is the automatic output of the script `presubmission_scripts/presubmission.py`, and no changes are necessary if you use that script.  If you wish to do your own analysis, though, this is the format you'll need to have your submission scored properly.  You can check whether you are consistent with this format using the script `presubmission_scripts/check_submission.py`.

### Constant-shear branches

For each branch individually, submit a single text file containing a three-column, whitespace-delimited catalog with columns as follows:

1. field number 
2. average g1 shear
3. average g2 shear

The catalog should contain all fields in the branch.  All lines beginning with '#' will be ignored as comments, and so can be used for headers etc.

### Variable-shear branches

For each branch individually, submit a single text file containing a whitespace-delimited catalog. This catalog must have at least four columns and no more than five columns, as follows:

1. field number 
2. bin angle (in degrees) for the correlation function
3. E-mode aperture mass
4. B-mode aperture mass 
5. [aperture mass error]

All fields for the branch should appear in this catalog (so you will have a number of lines in this catalog equal to [the number of bins per field] * [the number of fields in the branch]).  Note that we do not currently use the error statistic, so you may ignore or populate this column with zeros if you like.  We reserve the right to use it in the future.

The correlation function aperture masses should be analyzed at a set of angles from 0.02-10 degrees, in 15 logarithmically-spaced bins.  The center points of the bins (calculated as a simple mean of minimum and maximum angle) should therefore fall at the angles [0.0246, 0.0372, 0.0563, 0.0853, 0.1290, 0.1953, 0.2955, 0.4472, 0.6768, 1.0242, 1.5499, 2.3455, 3.5495, 5.3716, 8.1289].

All lines beginning with '#' will be ignored as comments, and so can be used for headers etc.