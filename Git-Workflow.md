Thank you so much for being interested in contributing to this project! In this document, we explain our recommended usage of git within the VGC project.

Apache 2.0 License
------------------

Before contributing, remember: the VGC Codebase is released under the Apache 2.0 License, and any contribution is implicitly under the terms and conditions of this license. For legal reasons, we will ask you to add your real, full name and email address to the COPYRIGHT file as a separate commit just before merging your first pull request. Anonymous contributions will not be accepted.

Git Aliases
-----------

We use three convenient aliases called `git sync-upstream`, `git publish` and `git finalize`. Add them to your `.gitconfig` to make your life easier:

```
[alias]
    branch-name = "!git rev-parse --abbrev-ref HEAD"
    sync-upstream = "!git checkout master && git fetch upstream && git merge --ff-only upstream/master && git push"
    publish-branch-force  = "!f() { git push -u origin $1; }; f"
    finalize-branch-force = "!f() { git sync-upstream && git push origin --delete $1 && git branch -D $1; }; f"
    publish-branch  = "!f() { [ $1 != 'master' ] && git publish-branch-force $1 || echo 'Error: cannot publish master branch.'; }; f"
    finalize-branch = "!f() { [ $1 != 'master' ] && git finalize-branch-force $1 || echo 'Error: cannot finalize master branch.'; }; f"
    publish  = "!git publish-branch $(git branch-name)"
    finalize = "!git finalize-branch $(git branch-name)"
```

Branching Model
---------------

For now, VGC is still in alpha stage, so we only have one branch, called `master`. This branch is also called the "alpha branch", and it has a simple, linear history:

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-01.png]]

At some point in the future, there will be a feature freeze for VGC 1.0, and we will create a "beta branch"
called `1.x`. Bug fixes targeting VGC 1.x should still happen in `master`, but be cherry-picked for integration to `1.x`, using a [trunk-based](https://trunkbaseddevelopment.com/branch-for-release/) branching model.

Fork VGC, Get Local Copy, and Set Upstream
-------------------------------------------

The first step to contribute is to create a GitHub account (if you do not have one already), and fork this repository:

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-03.png]]

If your username is `alice`, this should have created a fork at `github.com/alice/vgc`. Open a terminal and clone this repository on your local machine:

```
git clone --recurse-submodules https://github.com/alice/vgc.git
cd vgc
```

At this point, we have three copies of VGC: the central GitHub repo `github.com/vgc/vgc`, your GitHub fork `github.com/alice/vgc`, and your local copy, for example `/home/alice/vgc`:

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-04.png]]

Now, let's tell your local repo about the existence of the central repo, which we call `upstream`:

```
git remote add upstream https://github.com/vgc/vgc.git
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-05.png]]

You can check at any time which remote repos your local repo knows about:

```
$ git remote -v
origin  https://github.com/alice/vgc.git (fetch)
origin  https://github.com/alice/vgc.git (push)
upstream        https://github.com:vgc/vgc.git (fetch)
upstream        https://github.com:vgc/vgc.git (push)
```

Discuss with Project Members :)
-------------------------------

The first step is to identify a bug you would like to fix, or a feature you would like to implement. Go to https://github.com/vgc/vgc/issues and pick one! Create new issues as needed. Especially for features, it is **very** important to first discuss on the issue page the fact that you would like to work on this particular issue, and what changes do you envision. This makes the process much smoother and start building trust, which in turn makes it much more likely that your change will be accepted.

We take stability and user experience very seriously, therefore new features will be very strictly reviewed and accepted only when they meet the highest standard of quality and integrate nicely within the overall design. Be prepared to be asked a lot of changes, ranging from complicated refactoring to simple stylistic changes (function names, etc.). We know that this can be a bit frustrating and requires a lot of patience, however we will help you as much as we possibly can in this process.

Start Working on an Issue
-------------------------

Any bug fix or feature implementation must have a corresponding GitHub issue. Let's assume it's https://github.com/vgc/vgc/issues/49.

Create a new branch `gh49` (or `gh49a`, `gh49b`, etc. if you're planning to have several pull requests targeting the same issue) from `master` in your local repo:

```
git checkout master
git checkout -b gh49
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-06.png]]

(Note: low-risk changes such as fixing a typo, improving documentation, or improving code comments/formatting don't necessarily need a corresponding GitHub issue. In this case, use a branch name such as `typo/2019-09-02/there-their` to make name collisions unlikely. Allowed prefixes are: `typo|doc|comment|format`)

Edit some files and commit your changes.

```
[edit files]
git add -A
git commit -m "Improve something (#49)"
[edit files]
git add -A
git commit  -m "Improve something else (#49)"
git checkout -b gh49
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-07.png]]

Note that your commits will eventually be squashed, but separating into several commits can be useful for yourself and during code review. Please do not rebase or squash commits that you've already pushed to origin for code review: this would mess up the local copy of your reviewer, as well as the GitHub pull request page.

Finally, you can publish your changes to your origin repo:

```
git publish
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-08.png]]

This creates a new branch in the origin repo, and pushes your changes to this new branch. Note that `git publish` isn't an official git command, but a custom alias (see "Git Aliases" above). It is equivalent to the following:

```
git push --set-upstream origin <current-branch>
```

Code Review
-----------

Now, go to https://github.com/vgc/vgc, and open a pull request from this branch:

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-09.png]]

A project member, let's call him `bob`, should start reviewing your changes. He will typically bring your changes in his local machine for inspecting and testing the code, like so:

```
~bob$ git remote add alice https://github.com/alice/vgc
~bob$ git fetch alice
~bob$ git checkout -b gh49 alice/gh49
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-10.png]]

At this point, he may discuss the changes with you, and suggest a few improvements to the code before it can be accepted. You can then perform these modifications locally:

```
[edit files]
git add -A
git commit -m "Implement Bob's annoying suggestions (#49)"
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-11.png]]

And push them to your origin repo:

```
git push
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-12.png]]

(Note: you only need `publish` the first time, then `push`)

Your reviewer will then be able to get these new modifications and test again:

```
~bob$ git pull
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-13.png]]

Integrate the Pull Request into `master`
----------------------------------------

Once your code is perfect and ready to be integrated into the main VGC codebase, the reviewer will squash and merge you changes to master.

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-14.png]]

This creates a brand new commit in the master branch (unrelated to your previous commits as far as git is concerned), but contains the exact same changes:

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-15.png]]

You can now sync with upstream and delete your temporary `gh49` branches in one command:

```
git finalize
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-18.png]]

Note that `git finalize` isn't an official git command, but a custom alias (see "Git Aliases" above). It is equivalent to the following:

```
b=$(git rev-parse --abbrev-ref HEAD) # Get name of current feature branch
git checkout master                  # Go back to your master branch
git fetch upstream                   # Fetch merged commit from upstream 
git merge --ff-only upstream/master  # Add it to your local master branch
git push                             # Add it to your origin master branch
git push origin --delete $b          # Delete your origin feature branch
git branch -D $b                     # Delete your local feature branch
```

Congratulations, you're all done! Thank you for your contribution :)
