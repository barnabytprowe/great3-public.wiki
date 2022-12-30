If you wish to run the GREAT3 metric evaluation code on your own submissions, you can do this using the script `metrics/evaluate.py` within the [great3-public](https://github.com/barnabytprowe/great3-public) repository.

This module contains the routines used to efficiently calculate the metrics on the GREAT3 server for each submission.  It is quite heavily documented, so hopefully you will be able to use and understand it without too much trouble. But please post on the [Issues pages](https://github.com/barnabytprowe/great3-public/issues?state=open) if you are having any problems.

For the functions used to directly evaluate the GREAT3 metrics, see `q_constant()` and `q_variable()`.

This code requires the GREAT3 metric evaluation truth data to have been fully unpacked into the directory specified by the path in `TRUTH_DIR`, which needs to be set by user as a module scope variable in `evaluate.py`.  Please do make sure you update `TRUTH_DIR` in `evaluate.py` to match the location of the truth data on your system.

The metric evaluation truth data is available for download as described in the [README in this repository](https://github.com/barnabytprowe/great3-public/blob/master/README.md) - the `truth` subdirectory in the download site.