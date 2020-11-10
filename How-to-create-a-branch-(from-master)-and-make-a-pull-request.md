# Contents
* [How to create a new branch (from master)](#how-to-create-a-new-branch-from-master)

    * [Step 1: get the latest version of master](#step-1-get-the-latest-version-of-master)

    * [Step 2: create a new branch](#step-2-create-a-new-branch)

    * [Step 3: make your first commit](#step-3-make-your-first-commit)

    * [Step 4: push your branch](#step-4-push-your-branch)

* [How to create a pull request](#how-to-create-a-pull-request)

    * [Step 1: open a new pull request](#step-1-open-a-new-pull-request)

    * [Step 2: write the pull request](#step-2-write-the-pull-request)

# How to create a new branch (from master)

## Step 1: get the latest version of master

First, go on the master branch and make sure you have the latest version.

1. Checkout master
```bash
git checkout master
```

2. Pull latest changes
```bash
git pull
```

## Step 2: create a new branch

Next, we will create your branch.
```bash
git checkout -b "netid/branch_name"
```

* `git checkout` means we are going to a different branch
* `-b` creates a new branch
* The branch name is the part in quotes. For the branch name, use your netid as an identifier for the team followed by a slash followed by what your branch is for. For example, if I were to create a branch for making a button component, I would name my branch `"eyc3/button_component"`. 

## Step 3: make your first commit

Once you create a new branch, you can make commits to it. If you are creating a new page, follow Step 1 of [Create a page](https://github.com/uiuc-wece/wece-next-app/wiki/Create-a-page). If you are creating a new component, follow Step 1 of [Create a component](https://github.com/uiuc-wece/wece-next-app/wiki/Create-a-component).

Now that we've made a change, we can commit this to our new branch. In your terminal, run this:
```bash
git status
```

This will show the changes you have made. You should see something like this:
```bash
git status
On branch eyc3/new_page
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	client/pages/new_page.jsx

nothing added to commit but untracked files present (use "git add" to track)
```

What this is telling us is that we have created a new file called `new_page.jsx`. It says that it is untracked. That means we haven't told git to add the changes from this file onto our branch. To track the file, run this:

```bash
git add client/pages/new_page.jsx
```

Make sure to replace `client/pages/new_page.jsx` with the path to your file.

Now, run `git status` again.

```bash
git status
```

Now it should return something like this:

```bash
On branch eyc3/new_page
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   client/pages/new_page.jsx
```

This is telling us we have added the new file `client/pages/new_page.jsx`. And it says this is a change to be committed.

Now, we can commit this change to our branch. To commit, run this:

```bash
git commit -m "create file for new page"
```

* `git commit` means we are creating a commit to our branch
* `-m` means we are adding a message
* The text inside the quotes is the message for the commit. Add a short description of the changes you have made.


## Step 4: push your branch

The next step is to push your branch to Github.com.

```bash
git push
```

After you run this, you will get an error message. It will look something like this:

```bash
fatal: The current branch eyc3/new_page has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin eyc3/new_page
```

What this means is that your branch (since it's new) doesn't exist on Github.com yet. To add it to our Github, we have to run the command provided. So, copy and paste that command it gives. In my case, it is `git push --set-upstream origin eyc3/new_page`. After running that, you should see something like this:

```bash
Total 0 (delta 0), reused 0 (delta 0)
remote:
remote: Create a pull request for 'eyc3/new_page' on GitHub by visiting:
remote:      https://github.com/uiuc-wece/wece-next-app/pull/new/eyc3/new_page
remote:
To https://github.com/uiuc-wece/wece-next-app.git
 * [new branch]        eyc3/new_page -> eyc3/new_page
Branch 'eyc3/new_page' set up to track remote branch 'eyc3/new_page' from 'origin'.
```

This means that your branch has been made and pushed onto Github!

# How to create a pull request

## Step 1: open a new pull request

Now, go to our **wece-next-app** Github. The link is: [https://github.com/uiuc-wece/wece-next-app](https://github.com/uiuc-wece/wece-next-app).

Click on the tab for **Pull requests**. 

![pull request tab](https://i.ibb.co/bs5b3vb/Screen-Shot-2020-11-07-at-1-36-20-PM.png)

Click on the green button that says **New pull request**. 

![new pull request](https://i.ibb.co/WHX44mf/Screen-Shot-2020-11-07-at-1-38-24-PM.png)

Make sure that the `base` is master. Change `compare` to your new branch.

![compare branches](https://i.ibb.co/Wz4KpP9/Screen-Shot-2020-11-07-at-1-40-03-PM.png)

Now, click on the green button that says **Create pull request**.

![Create pull request](https://i.ibb.co/GpT6Gkd/Screen-Shot-2020-11-07-at-1-42-19-PM.png)

## Step 2: write the pull request

Now you should see a screen similar to the one below:

![pull request](https://i.ibb.co/F4B9h1T/Screen-Shot-2020-11-07-at-1-44-22-PM.png)

First, add a name to the pull request. Name the pull request with a succinct description of the changes made. 

![name pull request](https://i.ibb.co/n3xp0zy/Screen-Shot-2020-11-07-at-1-46-05-PM.png)

Next, update the status of your pull request. Since we're still working on the new page (or component or other change), use the 🚧 emoji by typing: `:construction:`.

![status](https://i.ibb.co/m5T2pdv/Screen-Shot-2020-11-07-at-1-55-31-PM.png)

Now, add a short description of what you've done so far. You can edit this as you keep making more commits to your branch.

![description](https://i.ibb.co/7yk78Mr/Screen-Shot-2020-11-07-at-1-56-47-PM.png)

Finally, click the **Create pull request** button.

![create pull request](https://i.ibb.co/HptFR1g/Screen-Shot-2020-11-07-at-1-57-32-PM.png)

Now, your pull request is on Github! Others can see your changes and look at the files you've edited on your branch. All your changes will be tracked here without touching the production code on the master branch. To merge your changes into master, you will need at least one approving review.