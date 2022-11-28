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
