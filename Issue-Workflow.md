Hello dev team!

# Get an Issue
1. Click on the Projects tab, then click on the project to work on.
2. Pick out an issue and drag it to the **In progress** column.
3. Click on the issue title, then click **assign yourself** under Assignees.
4. Make a note of the issue number and title.

# Set up the Work Branch
1. Head over to a command prompt, and move into the `tiny-waste` project folder.
2. Checkout the branch `master` and get it up-to-date with the remote repository at Github.
```
$ git checkout master && git pull
```
3. Do the same for the `develop` branch.
```
$ git checkout develop && git pull
```
4. Merge the `master` branch into the `develop` branch, then push that merge to Github.
```
$ git merge master && git push
```
5. Create a new branch off of `develop`. Use the issue number and title.
```
$ git checkout -b 1-meta-description-missing develop
```
6. Confirm the new work branch is checked out.
```
$ git branch
```