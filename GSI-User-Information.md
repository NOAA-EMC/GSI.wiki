Welcome to the GSI wiki! Most of the necessary information for creating branches and running the regression tests will remain on Redmine until we are able to fully work within GitHub.  Please see the [VLab GSI wiki](https://vlab.noaa.gov/redmine/projects/comgsi/wiki) for lots of good information.

There are several differences between how things were done on VLab versus GitHub.  This wiki discusses GitHub specific changes.

# Forking the Official NOAA-EMC/GSI Repository

Only a handful of people have write access to the official repository.  All development will be done through personal forks.  To create a fork of NOAA-EMC/GSI, simply click the Fork button on the top right corner of the page.

Please see [GitHub's help guide for forking](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) for more information.

# Cloning your Personal Fork

Now that you have created your fork, it is time to clone your fork into your workspace.  The GSI still requires the fix submodules under github in order to run, so you will clone the fork using the `--recursive` option in order to fetch the contents of the fix submodules.

As an example, I use:

`git clone --recursive git@github.com:MichaelLueken-NOAA/GSI.git`

to clone my personal fork into my workspace.

# Compiling the GSI on various NOAA machines

Script `ush/build.sh` run cmake and make to build the GSI and EnKF executables.   To build the package
* `cd ush`
* `./build.sh`
 
The build creates directory build.   This is the directory from which ctests (regression tests) are executed.   Upon successful completion build.sh places the gsi and enkf executables in directory install/bin.   This directory is at the same level as ush.   

# Updating your Fork when the Official Repository is Updated

You fork is a separate entity from the official repository.  In order to update your fork with changes in the official repository, you will need to add a remote upstream to your local repository.  To do this:

1. Add a new upstream remote, pointing to the official NOAA-EMC/GSI repository, into your cloned fork.

    `git remote add upstream https://github.com/NOAA-EMC/GSI`

2. Use `git remote -v` to ensure that the new upstream is properly set.  Output should be similar to

>     [Michael.Lueken@v72a3 ush]$ git remote -v
>     origin  git@github.com:MichaelLueken-NOAA/GSI.git (fetch)
>     origin  git@github.com:MichaelLueken-NOAA/GSI.git (push)
>     upstream        https://github.com/NOAA-EMC/GSI (fetch)
>     upstream        https://github.com/NOAA-EMC/GSI (push)

3. Use `git remote update` to bring in the upstream (official) repository

    `git remote update`

4. If you aren't in develop, then checkout develop (or master)

    `git checkout develop`

5. Merge the upstream (official) develop to forked develop

    `git merge upstream/develop`

6. Ensure that your fix submodule is sync'd and updated

    `git submodule sync`

    `git submodule update`

7. Handle potential conflicts

8. Push updated forked develop (or master) to forked repository

    `git push origin develop`

9. Checkout and merge updated develop (or master) to personal branch

10. Push the personal branch back to the fork.

# Preparing a Pull Request (PR)

Pull requests should be prepared similar to how code was prepared for code review on VLab:

1. Create an issue (if you haven't done so already).  I will not accept changes that don't have an issue associated with them.

2. Do a squash merge of your changes into the develop (or master) of your forked repository

>         `git checkout develop`
>         `git merge --squash your_branch`

3. Commit and push

>         git commit -m "GitHub Issue NOAA-EMC/GSI#XX.  Insert commit message here."
>            where XX is your GitHub issue number
>         git push origin develop

4. Please create the PR using the forked develop

# How to rebase the develop branch into your active PR

When changes are merged to the NOAA-EMC/GSI develop branch that overlap with changes that you have made in your PR, you will need to rebase the develop branch into your work (to correct conflicts between the authoritative repo and your fork).  To do this:

1) git remote add upstream https://github.com/NOAA-EMC/GSI.git
2) git remote update
3) git rebase upstream/develop
4) Correct the conflicts that appear.
5) git rebase --continue
6) git commit --amend
7) git push origin develop --force
