This was our first proper time working with Github, thus we had to get to know many of the commands from scratch which was quite challenging at first.
In case it is needed, following you will find our most used commands to properly maintain this project.

As we are several people working in one project, we used branches to not mix up our work progresses. Each one of us was working seperately on one scene, so that in the end when merging there were as little as possible conflicts. 

# Git Branches

This guide explains how to save and test intermediate results on branches and manage them effectively.

## Checking the Current Branch
To see which branch you are currently on:
```bash
git branch
```

## Creating a New Branch
To create your own branch:
```bash
git branch <branchName>
```

## Pushing a Branch to GitHub
To push your branch to GitHub:
```bash
git push origin <branchName>
```

## Switching Branches
To switch to a different branch:
```bash
git checkout <branchName>
```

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
4. Push the changes to the remote master branch:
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


