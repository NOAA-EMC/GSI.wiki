**NOTES:**  
* At present NOAA-EMC/GSI regression tests are _only available on Hera_.
* The current suite of 19 regression tests is under review and _will be updated_ at a later date


To use ctest to run the regression tests:

1. Build and install the head of the branch into which you want to merge.  This is usually NOAA-EMC/GSI develop
2. Build and install the head of the branch containing your changes.
3. cd into `build/regression` in the working copy of your built and installed branch.  Open `regression_var.out` in an editor.  Replace `/scratch1/NCEPDEV/da/Michael.Lueken/svn1/install/bin` with the path to your installation of develop.  Save your changes.
4. cd up one level into build (`cd ..`).   `ctest -N` lists all available ctests.   Currently 19 tests are available.  To run all 19 tests, execute `ctest -j19`.    This concurrently launches all 19 ctests.

Each ctest consists of four runs for the indicated configuration
1. high mpi task & thread count for update
2. low mpi task & thread count for update
3. high mpi task & thread count for control
4. low mpi task & thread count for control

`Failed` or `Passed` will be echoed to the screen as ctests complete.   Once all ctests complete a summary report for each test will be written to the path specified by variable `noscrub` in `regression/regression_var.sh`
