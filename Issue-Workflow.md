![Rosie the Riveter](https://rosebeerhorst.files.wordpress.com/2011/10/194-519we-can-do-it-rosie-the-riveter-posters.jpg)

# Get an Issue
1. Click on the Projects tab, then click on the project to work on.
2. Pick out an issue and drag it to the **In progress** column.
3. Click on the issue title, then click **assign yourself** under Assignees.
4. Make a note of the issue number and title.

# Set up the Work Branch
1. Head over to a command prompt, and move into the `tiny-waste` project folder.
```
$ cd ~/Sites/tiny-waste
```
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
# Do Work!
1. Code, code, code. Commit early. Commit often. Repeat the following steps as necessary.
2. Take a look at the code changes thus far.
```
$ git status .
$ git diff
```
3. Add the changed files to be committed.
```
$ git add .
```
4. Make the commit with an appropriate message including the issue number.
```
$ git commit -m "#1 - Write whatever message in the imperative mood."
```
# Prepare for Code Review
1. Push the work branch to the remote repository at Github.
```
$ git checkout 1-meta-description-missing
$ git push -u origin 1-meta-description-missing
```
2. 