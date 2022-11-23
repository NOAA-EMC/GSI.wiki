## Code Management Policy

* It is expected that all updates submitted for inclusion in NOAA-EMC/GSI develop follow code standards, include documentation, and be properly tested and evaluated.  Guidelines are given below in _How to make changes to the GSI_
* All submissions are expected to be relative to the current trunk.
* When multiple changes are submitted at the same time, a decision as to what change goes in first will be made following the Code Management Policy, and the other submissions will be returned for update to the revised trunk.
* All submissions must be run through the GSI/EnKF regression test scripts. 
* For changes impacting the results for standard (operational) configurations, further testing (including parallel assimilation cycles) will be required. These requirements will be on a case by case basis.

## How to make changes to the GSI code.

This document outlines the process required to make changes to the NOAA-EMC/GSI develop.  T

### Step 1: Create a ticket
Once a new task has been identified, go to https://github.com/NOAA-EMC/GSI/issues and open a new issue.

Fill in the form fields as appropriate.  Assign the issue to yourself or the lead developer for the work outlined in the issue.

### Step 2: Create a forked branch to contain your changes.
If the forked git branch associated with the issue does not exist, create it in your fork of NOAA-EMC/GSI.  Add a comment to the issue with a link to this branch.  Include the issue number, _XXX_, as _(#XXX)_ in commits to the branch.   This ensures the issue tracks all changes to the forked branch.
   
As you work on the issue the authoritative NOAA-EMC/GSI develop will likely change.  Please  keep your forked branch(es) in sync with the authoritative NOAA-EMC/GSI develop.   Include in the issue documentation of significant changes to the code and tests performed.  This serves both as a convenient reference for you (like an online notebook) and as a way of giving visibility of what you are doing to other interested parties.  Figures and other documents may be attached to the issue and referenced.

Changes committed to the forked branch need to follow [GSI Code Standards](https://github.com/NOAA-EMC/GSI/wiki/GSI-Code-Standards).

### Step 3: Test your changes
Before a pull request (PR) is opened the changes need to be tested.  All changes have to be tested, at minimum, with the regression scripts which are found in the regression/ directory of your branch. The regression test results should be documented in issue.

If the results from the new branch are not bit identical with the authoritative NOAA-EMC/GSI develop, reasons for the differences must be documented and the differences confirmed to be acceptable.  Confirmation of acceptability may require additional tests and documentation.   

### Step 4: Review
Open a new [PR](https://github.com/NOAA-EMC/GSI/pulls) to request review and, pending approval, merger of your changes into NOAA-EMC/GSI develop.  Please identity the associated issue in the PR.  This should be done both in the text of the PR as well as linking the issue via the Development setting on the right hand side of the PR.

Reviewers are assigned on the right hand side of the PR.  As a courtesy please ask a potential reviewer if (s)he is available to review your issue before assigning them.

The reviewer’s job is to look at the changes that were made to the branch to ensure the code does what is expected and that the coding standards are adhered to.  The reviewer should also ensure that all required tests have been done and documented.   If the reviewer has any questions or requires further tests these comments are made in the review.   The developer responds.  The reviewer examines updates in response to review comments.  This interaction continues until reviewer and develop agree upon the changes.  All merge requests require the approval of at least one reviewer.

### Step 5: Merger into authoritative NOAA-EMC/GSI repository
Once a PR is reviewed it enters the queue of approved PRs.   PRs are processed based on receipt and priority.   Receipt simply means that older approved PRs are processed before newer approved PRs.   Some PRs contain high priority development which must be merged into NOAA-EMC/GSI to support implementation.   Such PRs will be acted upon in a manner consistent with their priority.
