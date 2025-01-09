This was our first proper time working with Github, thus we had to get to know many of the commands from scratch which was quite challenging at first.
In case it is needed, following you will find our most used commands to properly maintain this project.

# Gitignore

For the gitignore we used a standardized file for Unity Projects which is commonly used and just needs to be placed at the root of your project: [Git-ignore-File](https://github.com/github/gitignore/blob/main/Unity.gitignore)

# Git commit ... 


# Git Branches

As we are several people working in one project, we used branches to not mix up our work progresses. Each one of us was working seperately on one scene, so that in the end when merging there were as little as possible conflicts. 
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


