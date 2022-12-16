To use ctest to run the regression tests:

1. Build and install the head of the branch into which you want to merge.  This is usually [NOAA-EMC/GSI develop](https://github.com/NOAA-EMC/GSI/tree/develop).  This is the _control_ for the regression tests.
2. Build and install the head of the branch containing your changes.  This is the _update_ for the regression tests.
3. cd into `build` in the working copy of the branch containing your changes.  `ctest -N` lists all available ctests.  Currently 13 tests are available.   To concurrently launch all 13 tests, execute `ctest -j13`.   To launch only global tests, execute `ctest -R global`.

Each ctest consists of four runs for the indicated configuration
1. high mpi task & thread count for _update_
2. low mpi task & thread count for _update_
3. high mpi task & thread count for _control_
4. low mpi task & thread count for _control_

`Failed` or `Passed` will be echoed to the screen as ctests complete.   Once all ctests complete a summary report for each test will be written to the path specified by variable `noscrub` in `regression/regression_var.sh`

**NOTES:**  
* At present NOAA-EMC/GSI global regression tests are only available on _Hera, Orion, and WCOSS2_.   Regional regression tests are only available on _Hera_.
* Regional regression tests are under review and will be updated at a later date