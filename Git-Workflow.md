Thank you so much for being interested in contributing to this project! In this document, we explain our recommended usage of git within the VGC project.

Apache 2.0 License
------------------

Before contributing, remember: the VGC Codebase is released under the Apache 2.0 License, and any contribution is implicitly under the terms and conditions of this license. For legal reasons, we will ask you to add your real, full name and email address to the COPYRIGHT file as a separate commit just before merging your first pull request. Anonymous contributions will not be accepted.

Branching Model
---------------

For now, VGC is in a very early alpha stage, so we keep it extremely simple: we only have one branch, called `master`.
We enforce this branch to have a simple, linear history, so it looks like this:

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-01.png]]

(Note: early commits may not have linear history, as we only enforced starting Dec 8, 2018)

At some point in the future, there should be a feature freeze for VGC 2020. We will create a release branch
called `2020`. Bug fixes targeting VGC 2020 should still happen in the `master` branch, and be cherry-picked for integration to the `2020`, using a [trunk-based](https://trunkbaseddevelopment.com/branch-for-release/) branching model.

Fork VGC, Get Local Copy, and Set Upstream
-------------------------------------------

The first step to contribute is to create a GitHub account (if you do not have one already), and fork this repository:

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-03.png]]

If your username is `alice`, this should have created a fork at `github.com/alice/vgc`. Open a terminal and clone this repository on your local machine:

```
git clone https://github.com/alice/vgc.git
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

Finally, you can push your changes to your `origin` remote repo:

```
git push --set-upstream origin gh49
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-08.png]]

The option `--set-upstream` (or `-u` for short) is only needed the first time you push from a new local branch, in order to tell git to create and track a new remote branch. For convenience, you can add the [following alias](https://stackoverflow.com/a/57375651/1951907) to your `.gitconfig`, so that you can more simply type `git push-upstream` instead of `git push --set-upstream origin gh49`:

```
[alias]
    push-upstream = !git push --set-upstream origin $(git symbolic-ref --short HEAD)
```



Code Review
-----------

Now, go to https://github.com/vgc/vgc, and open a pull request from this branch:

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-09.png]]

A project member, let's call him `bob`, should start reviewing your changes. He will typically bring your changes in his local machine for inspecting and testing the code, like so:

```
~bob$ git remote add alice git@github.com:alice/vgc.git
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

And push them to you GitHub fork:

```
git push
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-12.png]]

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

You can now safely sync with upstream to get the squashed commit:

```
git checkout master
git fetch upstream
git merge --ff-only upstream/master
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-16.png]]

Push it to your GitHub fork:
```
git push
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-17.png]]

And delete your temporary `gh49` branches:

```
git push origin --delete gh49
git branch -D gh49
```

[[https://github.com/vgc/wiki-images/blob/master/git-workflow/git-workflow-images-18.png]]

Congratulations, you're all done! Thank you again so much for your contribution :)

Note: once the pull request has been merged, you can automate all the remaining steps presented above by simply calling `git finalize gh49` after adding this to your `.gitconfig`:

```
[alias]
    pull-upstream = !git checkout master && git fetch upstream && git merge --ff-only upstream/master && git push
    finalize = !git pull-upstream && git push origin --delete $1 && git branch -D
```

(the missing `$1` at the end is intentional, because the argument provided is still appended after substitution takes place, see: https://stackoverflow.com/a/25915221)