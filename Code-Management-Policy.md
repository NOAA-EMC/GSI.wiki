## Code Management Policy

This document updates the standards and procedures for managing changes to the authoritative NOAA-EMC/GSI repository.

The basic steps are as follows:
1. Create a GitHub issue associated with the development. Document development in the github issue (see 3i below).  Basic information about forking and cloning is available via the [NOAA-EMC/GSI github wiki](https://github.com/NOAA-EMC/GSI/wiki).
2. Create and prepare a [Pull Request (PR)](https://github.com/NOAA-EMC/GSI/pulls) for the proposed changes.
3. Every PR request will need to be assigned & managed by a “_Handling Reviewer_” from a designated pool of authoritative reviewers. The actual reviews will need to be performed by two peers.
    1. All PRs need complete documentation in GitHub Issues.
    2. All PRs will need to have regression tests run and documented.
    3. New capabilities should come with new regression tests as part of the PR, else they run the risk of not being maintained correctly in future PRs.
    4. Code updates need to follow established coding standards – this includes GSI coding standards as well as those for transition to operations (EE2).
    5. Once two reviewers are satisfied, the automated GCC/Intel build checks pass successfully on GitHub Actions, and the Handling Reviewer agrees, PR will be merged into develop. Notification will be sent out by updating the PR.

Generally speaking, PRs will be handled in the order they are received. Prioritization may be necessary to facilitate required changes for operational implementations. Decisions on priorities and other disputes will be handled by the group of Handling Reviewers. 

Developers are encouraged to consider pushing ahead with smaller and more frequent updates to make the reviews easier. PRs may be rejected at the discretion of the Handling Reviewer for reasons including but not limited to size/scope being too large, or changes that do not follow current conventions.

Developers are encouraged to submit smaller and more frequent updates (PRs) to make the reviews easier. PRs may be rejected at the discretion of the Handling Reviewer for reasons including but not limited to size/scope being too large, or changes that do not follow current conventions, etc.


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
