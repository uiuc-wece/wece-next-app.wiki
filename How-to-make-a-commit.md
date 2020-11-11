# Contents

* [Check Branch](#check-branch)
* [Check Current Directory](#check-current-directory)
* [Check Status](#check-status)
* [Staging Changes](#staging-changes)
* [Commit Changes](#commit-changes)
* [Push Branch](#push-branch)

# Check Branch
## Look at current branch
When you make changes, before you make a commit, check what branch you are on. If you're not sure what a branch is, look here: [[What is a branch?]](https://github.com/uiuc-wece/wece-next-app/wiki/Intro-to-Git#branch).

```bash
git branch
```

When you run this command, you will get a return that looks something like this:

```bash
  eyc3/setup_routes
  eyc3/setup_schemas
  eyc3/vercel_action_integration
* master
```

What this means is that I have 4 branches locally. And the `*` next to `master` means that I am on the master branch.

## Do not commit to master
You should never commit to master, because that will affect the master code, and therefore make changes to wece.ece.illinois.edu. Additionally, there are permissions on Github.com that will prevent you from making commits to master, so you don't need to worry about accidentally committing to it.

## Change to your branch
If you are on the master branch, go to your own branch from the list of branches by running `git checkout`. For example:

```bash
git checkout eyc3/setup_routes
```

If you have not created your own branch yet, follow the instructions at [[How to create a new branch and first commit]](https://github.com/uiuc-wece/wece-next-app/wiki/How-to-create-a-branch-(from-master)-and-make-a-pull-request#how-to-create-a-new-branch-from-master) instead of this guide.

# Check Current Directory
## Look at terminal prompt for current directory
Your terminal / command prompt should have a prefix that tells you what folder you are in. It looks something like this:

```bash
MGY442:~/git/wece-next-app eugeniachen$
```

or this:

```bash
C:\Users\eugeniachen\git\wece-next-app>
```

This is saying I am in the `wece-next-app` folder.

## Use pwd for current working directory
Alternatively, you can run:

```bash
pwd
```

This will tell you what your current working directory is. That will return something like this:

```bash
/Users/eugeniachen/git/wece-next-app
```

## Change directories
If you get something that doesn't end in `wece-next-app`, you are in the wrong directory. 

If you are in `wece-next-app/client` or `wece-next-app/api`, you need to go to the previous folder to get back to `wece-next-app`. Run this to get to the previous folder:

```bash
cd ../
```

If you are not in `wece-next-app` at all, you can check where you are by running this:

```bash
ls
```

`ls` stands for list and will show you all the files/folders in your current directory.

For example, it might return something like this:

```bash
html-css-workshop             wece-next-app
htmlhint-test                 wece-static-site
```

Then to go to one of the directories that is listed, you use `cd`, which means change directory. For example, to go to `wece-next-app` from the listed folders:

```bash
cd wece-next-app
```

# Check Status
When you are on the correct branch, you should now check the status to see what changes you have made.

```bash
git status
```

If you have not made any changes, it should say there is nothing to commit. You will get a message with something like the following:

```bash
On branch eyc3/setup_routes
Your branch is up to date with 'origin/eyc3/setup_routes'.

nothing to commit, working tree clean
```

If you have made changes, you should see what files have been changed in red text. It will that these are `Changes not staged for commit`. For example:

```bash
On branch eyc3/setup_routes
Your branch is up to date with 'origin/eyc3/setup_routes'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   api/routes/user.js
	modified:   client/pages/join.jsx

no changes added to commit (use "git add" and/or "git commit -a")
```

This says that I have modified two files: `api/routes/user.js` and `client/pages/join.jsx`. 

# Staging Changes
First, make sure you see your modified files from running `git status`. Then, you need to stage your changes for commit in order to commit to your branch. Staging just means adding a change to your commit.

## Stage one file
To stage the change, run `git add`. For example, to add the `user.js` file, I need to add that file path:

```bash
git add api/routes/user.js
```

Make sure to replace `api/routes/user.js` with the path to your file.

Now, run `git status` again.

```bash
git status
```

Now it should return something like this:

```bash
On branch eyc3/setup_routes
Your branch is up to date with 'origin/eyc3/setup_routes'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	modified:   api/routes/user.js

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   client/pages/join.jsx
```

This is telling us we have added the file `api/routes/user.js`. And it says this is a change to be committed.

It also tells us that the `client/pages/join.jsx` file has not been staged yet. If you also want to add this file to your commit, make sure to run `git add` for it as well.

## Stage all files
If you want to stage all the modified files, you can use this shortcut:

```bash
git add .
```

The `.` just means we are adding all the files.

# Commit Changes

Now, you can commit your changes to your branch. To commit, run this:

```bash
git commit -m "create file for new page"
```

* `git commit` means we are creating a commit to our branch
* `-m` means we are adding a message
* The text inside the quotes is the message for the commit. Add a short description of the changes you have made.


# Push Branch

The next step is to push your commit to your branch on Github.com. Run:

```bash
git push
```

You should see a message that has something like this at the end:

```bash
To https://github.com/uiuc-wece/wece-next-app.git
  53a7dcf..111fc14 eyc3/setup_routes -> eyc3/setup_routes
```

This means it has succeeded! 

If it says something like `Updates were rejected`, it means the push failed. In that case, follow the hints that are provided in the terminal / command prompt.

If you haven't created a pull request yet, follow the instructions here: [[How to create a pull request]](https://github.com/uiuc-wece/wece-next-app/wiki/How-to-create-a-branch-(from-master)-and-make-a-pull-request#how-to-create-a-pull-request).