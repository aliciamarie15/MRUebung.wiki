# GitHub Commands Guide

This guide provides an overview of the most commonly used GitHub commands to help you manage and maintain projects effectively.

---

## General Workflow Commands

### Cloning a Repository
To create a local copy of a remote repository:
```bash
git clone <repositoryURL>
```

### Checking Repository Status
To view the current status of your working directory:
```bash
git status
```

### Fetching Updates
To download changes from the remote repository without applying them:
```bash
git fetch
```

### Pulling Changes
To fetch and integrate changes from the remote repository into your current branch:
```bash
git pull <remote> <branch>
```

### Pushing Changes
To upload local commits to the remote repository:
```bash
git push <remote> <branch>
```

---

## Working with Changes

### Staging and Committing Changes
1. **Stage Changes**:
   ```bash
   git add <file>
   ```
   Or stage all changes:
   ```bash
   git add .
   ```
2. **Commit Changes**:
   ```bash
   git commit -m "Your commit message here"
   ```

### Undoing Changes
1. **Undo Unstaged Changes**:
   ```bash
   git checkout -- <file>
   ```
2. **Unstage Changes**:
   ```bash
   git reset <file>
   ```
3. **Amend Last Commit**:
   ```bash
   git commit --amend
   ```

### Resetting Changes
1. **Soft Reset** (keep changes in working directory):
   ```bash
   git reset --soft <commitHash>
   ```
2. **Hard Reset** (discard all changes):
   ```bash
   git reset --hard <commitHash>
   ```

### Stashing Changes
To temporarily save uncommitted changes:
```bash
git stash
```
Reapply stashed changes:
```bash
git stash apply
```
List all stashes:
```bash
git stash list
```

---

## Viewing and Comparing

### Viewing Commit History
1. Full commit history:
   ```bash
   git log
   ```
2. Compact view:
   ```bash
   git log --oneline
   ```

### Comparing Changes
1. Compare working directory changes to the last commit:
   ```bash
   git diff
   ```
2. Compare changes between two branches:
   ```bash
   git diff <branch1> <branch2>
   ```

---

## Working with Branches

### Managing Branches
1. **Check Current Branch**:
   ```bash
   git branch
   ```
2. **Create a New Branch**:
   ```bash
   git branch <branchName>
   ```
3. **Switch Branches**:
   ```bash
   git checkout <branchName>
   ```
4. **Push a Branch**:
   ```bash
   git push origin <branchName>
   ```

### Merging Branches
To merge a branch into the current branch:
```bash
git merge <branchName>
```

#### Resolving Merge Conflicts
When conflicts occur:
1. Edit conflicted files to resolve issues.
2. Stage resolved files:
   ```bash
   git add <file>
   ```
3. Complete the merge:
   ```bash
   git commit
   ```

### Deleting Branches
1. **Delete a Local Branch**:
   ```bash
   git branch -d <branchName>
   ```
   Forced deletion:
   ```bash
   git branch -D <branchName>
   ```
2. **Delete a Remote Branch**:
   ```bash
   git push origin --delete <branchName>
   ```

---

## Additional Tips

### Using a `.gitignore` File
For Unity projects, use the standardized `.gitignore` file: [Unity .gitignore](https://github.com/github/gitignore/blob/main/Unity.gitignore)

Place the file at the root of your project to prevent unwanted files from being tracked.

---

By following these commands and workflows, you can manage your GitHub projects efficiently and avoid common pitfalls.





