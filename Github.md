This was our first time extensively working with GitHub, and we had to learn many commands from scratch, which proved to be a challenging experience at the beginning.

To assist others (and ourselves in the future), we’ve documented the commands we used most frequently to effectively manage and maintain this project. 

## Gitignore

For the gitignore we used a standardized file for Unity Projects which is commonly used and just needs to be placed at the root of your project: [Git-ignore-File](https://github.com/github/gitignore/blob/main/Unity.gitignore)

--- 
## Cloning a Repository
To create a local copy of a remote repository:
```bash
git clone <repositoryURL>
```

---

## Checking the Status of the Repository
To see the current status of your working directory, including staged, unstaged, and untracked changes:
```bash
git status
```

---
## Fetching Updates without Merging
To download changes from the remote repository without applying them to your working branch:
```bash
git fetch
```
---
## Fetch and integrate changes from a remote repository into your current branch
git pull-command (fetch and merge)
```bash
git pull <remote> <branch>
```
---


## Staging and Committing Changes
1. **Stage Changes**: Add specific files to the staging area:
   ```bash
   git add <file>
   ```
   Or add all changes:
   ```bash
   git add .
   ```

2. **Commit Changes**: Commit staged changes with a descriptive message:
   ```bash
   git commit -m "Your commit message here"
   ```

---

## Viewing the Commit History
To see the history of commits in the current branch:
```bash
git log
```
For a more compact view:
```bash
git log --oneline
```

---
## Uploading Commits to Remote Github Repository

Uploading your local repository changes to a remote repository synchronizes your local commits with the remote branch:

```bash
git push <remote> <branch>
```

---

## Undoing Changes
1. **Undo Unstaged Changes**: Revert modifications in a file:
   ```bash
   git checkout -- <file>
   ```
2. **Unstage Changes**: Remove a file from the staging area without deleting its modifications:
   ```bash
   git reset <file>
   ```
3. **Amend Last Commit**: Modify the last commit message or add new changes to it:
   ```bash
   git commit --amend
   ```

---


## Reverting Commits
To undo a specific commit while keeping the history intact:
```bash
git revert <commitHash>
```

---

## Comparing Changes
1. Compare working directory changes to the last commit:
   ```bash
   git diff
   ```
2. Compare changes between two branches:
   ```bash
   git diff <branch1> <branch2>
   ```

---

## Stashing Changes
To save your uncommitted changes temporarily:
```bash
git stash
```
To reapply the stashed changes:
```bash
git stash apply
```
To list stashes:
```bash
git stash list
```

---

## Resetting Changes
1. **Soft Reset** (keep changes in the working directory):
   ```bash
   git reset --soft <commitHash>
   ```
2. **Hard Reset** (discard all changes):
   ```bash
   git reset --hard <commitHash>
   ```
---
# Git Branches

As we are several people working in one project, we used branches to not mix up our work progresses. Each one of us was working seperately on one scene, so that in the end when merging there were as little as possible conflicts. 
This guide explains how to save and test intermediate results on branches and manage them effectively.

## Checking the Current Branch
To see which branch you are currently on:
```bash
git branch
```
---
## Creating a New Branch
To create your own branch:
```bash
git branch <branchName>
```
---
## Pushing a Branch to GitHub
To push your branch to GitHub:
```bash
git push origin <branchName>
```
---

## Switching Branches
To switch to a different branch:
```bash
git checkout <branchName>
```
---
## Testing a Branch (in the Cave)
1. Fetching the branch you want to test:
   ```bash
   git fetch
   ```
2. Display available branches:
   ```bash
   git branch -a
   ```
3. Checkout the branch you want to test:
   ```bash
   git checkout <testBranch>
   ```
You can now test the branch and also start the project in the Cave (if you have connected the Cave Computer with your Github Repo).  

4. Refreshing the test branch locally:
   ```bash
   git pull origin <testBranch>
   ```
5. Leaving the test branch (no changes you want to save):
   ```bash
   git checkout <master/differentBranch>
   ```

## Pulling Changes from Remote
To fetch and integrate changes from the remote repository into your local branch:
```bash
git pull origin <branchName>
```

---


## Merging a Test Branch into Master
To merge a test branch into the master branch:
1. Switch to the master branch:
   ```bash
   git checkout master
   ```
2. Merge the test branch:
   ```bash
   git merge <branchName>
   ```
3. Resolve any merge conflicts if necessary.

When merge conflicts occur, Git will indicate the files with conflicts. After resolving them:
4. Mark conflicts as resolved:
   ```bash
   git add <file>
   ```
5. Complete the merge:
   ```bash
   git commit
   ```

6. Push the changes to the remote master branch:
   ```bash
   git push origin master
   ```

## Deleting a Test Branch (Instead of Merging)
To delete a test branch without merging it:
1. Switch to the master branch:
   ```bash
   git checkout master
   ```
2. Delete the branch locally:
   - After merging:
     ```bash
     git branch -d <branchName>
     ```
   - Without merging (forced deletion):
     ```bash
     git branch -D <branchName>
     ```
3. Delete the branch on GitHub:
   ```bash
   git push origin --delete <branchName>
   ```





