last edited May 18, 2022

# QUICK START

To use up EFSOI, you need to clone the forked global-workflow repository, then checkout the EFSOI branch, then run the usual sequence of scripts. This branch of global-workflow will clone a fork of GSI and checkout the EFSOI development branch. The forked global-workflow repository is merged with the Feb 2, 2022 release of global-workflow develop branch, to be used for development on Orion; the forked GSI repository is merged with the Jan. 25, 2022 release GSI master branch. Note that this post-dates the gfsda.v16.1.0 GSI tag that the official global-workflow uses. One current result of this is that the radiation and monitoring packages of GSI are not linked and are turned off in the vrfy task. This may be remedied by manually linking to a separate build of the gfsda.v16.1.0 GSI tag, but should be fixed in a future release. At the time of this writing EFSOI works on Orion, with WCOSS expected soon, and Hera possibly to come.

To set up the current global-workflow repository where EFSOI is being merged with v16, debugged and tested:

git clone --recursive https://github.com/AndrewEichmann-NOAA/global-workflow.git
cd global-workflow/
git checkout feature/EFSOI

and then checkout, build, and link global-workflow as usual.

Create the experiment as usual. I have been using 20-member ensembles for most testing and setting GFS to not run separately. 

In config.base, set

export  DO_EFSOI="YES"

Then run global-workflow/ush/rocoto/setup_workflow.py from the EFSOI build of global-workflow. This will set up the workflow with the extra EFSOI tasks. The experiment can be started as usual.

## WHAT SHOULD HAPPEN

During the first complete cycle, the gdaseupdfsoi task will run with the same priority as gdaseupd, leading to a parallel set of EFSOI-specific gdas tasks ending with post-processing. In the first complete cycle, the first 30-hour ensemble forecast is generated, and the gdasefsoi task will never run. During the second complete cycle, the forecast will be made again for 24 and 30 hours, and post-processed. The gdasefsoi task in this cycle will sit idle until the cycle 24 hours subsequent is active and creates the verifying analysis. The gdasefsoi task from the second complete cycle then runs, using the 24-hour forecast from that cycle and the 30-hour forecast from the previous cycle, creating the final observation sensitivity - osense - file. This is placed in the osense directory in COMROT. The process is repeated for the following cycles.

One result of this process is that the EFSOI-specific data, stored in efsoigdas directories similar to enkfgdas directories, has to be kept on disk for a longer time than the other data files, and can eat up space. Likewise the osense files are several hundred MB for each cycle.

Followup from Dec 2 EFSOI roadmap meeting and Dec 8 "technical particulars" meeting:

 