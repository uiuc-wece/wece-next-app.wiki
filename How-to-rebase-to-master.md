# Contents
* [What does rebase mean?](#what-does-rebase-mean)
* [How to rebase](#how-to-rebase)
    * [Update the master branch](#update-the-master-branch)
    * [Rebase your feature branch](#rebase-your-feature-branch)
    * [What to do if there are rebase errors](#what-to-do-if-there-are-rebase-errors)
    * [Pushing the rebased branch](#pushing-the-rebased-branch)

# What does rebase mean?
Rebasing is the process of moving or combining a sequence of commits to a new base commit. If you are on your own branch (originally made from the master branch), the base commit is the latest commit on master at the time of creating your branch.

Below is an image that demonstrates the idea:
![rebase branch](https://wac-cdn.atlassian.com/dam/jcr:e4a40899-636b-4988-9774-eaa8a440575b/02.svg?cdnVersion=1328)

In this example, the master branch is the blue box with an arrow pointing to the latest white commit (where the commits are the circles). 

The old feature branch (before rebasing) is based off of the first white commit on the master branch. It has two commits.

The new feature branch has two new commits that are taken from the old feature branch, and the base is now at the current master branch. Aka the branch is stemmed at the latest version of master instead of the first commit of master.

# How to rebase
## Update the master branch
First, you need to pull the latest changes from the master branch.

To do that, you need to go onto the master branch.

```bash
git checkout master
```

Next, pull the latest changes.

```bash
git pull
```

## Rebase your feature branch
Now, you can go back to your feature branch. For example:
```bash
git checkout jchint2/blog_post_layout
```

To rebase onto master, you run this command:
```bash
git rebase master
```

If it succeeded, you will get a message similar to this:
```bash
First, rewinding head to replay your work on top of it...
Applying: added a file for the blog layout
```

What it's doing is applying your commits from your feature branch on top of the latest master branch, but saving it to your feature branch. In this case, the only commit was `added a file for the blog layout`, so that is the only commit being applied.

## What to do if there are rebase errors
If your feature branch has changes that conflict with the master branch, you will get an error message instead. It will look something like this:

```bash
error: could not apply fa39187... something to add to patch A

When you have resolved this problem, run "git rebase --continue".
If you prefer to skip this patch, run "git rebase --skip" instead.
To check out the original branch and stop rebasing, run "git rebase --abort".
Could not apply fa39187f3c3dfd2ab5faa38ac01cf3de7ce2e841... Change fake file
```

Here, Git is telling you which commit is causing the conflict (`fa39187`). You're given three choices:

* You can run `git rebase --abort` to completely undo the rebase. Git will return you to your branch's state as it was before git rebase was called.
* You can run `git rebase --skip` to completely skip the commit. That means that none of the changes introduced by the problematic commit will be included. You shouldn't use this option as it will undo changes made by your feature branch.
* You can fix the conflict.

To fix the conflict, open up VSCode and navigate to the Source Control tab on the left panel. It looks something like below:

![VSCode Source Control](https://code.visualstudio.com/assets/docs/editor/versioncontrol/overview.png)

There will be some files under the **`MERGE CHANGES`** header. When you open up those files, they will look something like this:

![merge conflict](https://code.visualstudio.com/assets/docs/editor/versioncontrol/merge-conflict.png)

Make sure to look closely and choose either `Accept Current Change` or `Accept Incoming Change`. 

Once the merge conflicts are resolved (there are no more of these sections highlighted in green and blue), check the status again.

```bash
git status
```

Now it should say those merge conflict files have been modified. To resolve those conflicts, mark them as resolved using `git add`.

```bash
git add .
```

Next, continue the rebase:

```
git rebase --continue
```

Once all conflicts are resolved, continue to the last step.

## Pushing the rebased branch
Git will prevent you from running a normal `git push` because the commit history has been altered. You will need to run a forced push that ignores these warnings. Run the following:

```bash
git push --force
```

Now you should get a success message similar to the following:

```bash
Counting objects: 5, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 446 bytes | 446.00 KiB/s, done.
Total 5 (delta 3), reused 1 (delta 0)
remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
To https://github.com/uiuc-wece/wece-next-app.git
 + ebbe1227...fc9fe416 jchint2/blog_post_layout -> jchint2/blog_post_layout (forced update)
```