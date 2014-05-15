***NOTE THIS PAGE IS STILL UNDER CONSTRUCTION, AWAITING THE RELEASE OF THE GREAT3 SIMULATION CODE AND METRIC EVALUATION SCRIPTS TO THE PUBLIC.  ONCE THIS IS DONE, THIS WARNING WILL BE REMOVED***

If you wish to run the GREAT3 metric evaluation code on your own submissions, you can do this using the script `metrics/evaluate.py` within the [great3-public](https://github.com/barnabytprowe/great3-public) repository.

This module contains the routines used to efficiently calculate the metrics on the GREAT3 server for each submission.  It is quite heavily documented, so hopefully you will be able to use and understand it without too much trouble. But please post on the [Issues pages](https://github.com/barnabytprowe/great3-public/issues?state=open) if you are having any problems.

For the functions used to directly evaluate the GREAT3 metrics, see `q_constant(...)` and `q_variable()`.

This code requires the GREAT3 metric evaluation truth data to have been fully unpacked into the directory specified by the path in `TRUTH_DIR`, which needs to be set by user as a module scope variable in `evaluate.py`.  Please do make sure you update `TRUTH_DIR` in `evaluate.py` to match the location of the truth data on your system.

The metric evaluation truth data is available for download as an archive from the [GREAT3 Leaderboard Data download page](http://great3.projects.phys.ucl.ac.uk/leaderboard/data), along with a README describing its contents.  Links to these files are also given below:

* [great3_metric_evaluation_truth_readme.txt](http://great3.projects.phys.ucl.ac.uk/leaderboard/data/public/great3_metric_evaluation_truth_readme.txt) Description of the GREAT3 metric evaluation truth catalogs
* [great3_metric_evaluation_truth.tar](http://great3.projects.phys.ucl.ac.uk/leaderboard/data/public/great3_metric_evaluation_truth.tar) Archive of GREAT3 truth tables required to run the metric calculator.