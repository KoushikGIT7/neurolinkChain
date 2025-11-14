# Git Branch Commands - Exit from Remote Branch

## Current Status
You are on `main` branch tracking `origin/main`

## Option 1: Switch to a Different Branch

### Create and switch to a new local branch (no remote tracking)
```bash
git checkout -b new-branch-name
```

### Switch to an existing local branch
```bash
git checkout branch-name
```

### Switch to a branch and create it if it doesn't exist
```bash
git checkout -b feature-branch
```

## Option 2: Detach from Remote (Keep Working Locally)

### Remove upstream tracking from current branch
```bash
git branch --unset-upstream
```

This keeps you on `main` but removes the connection to `origin/main`. You can work locally without tracking the remote.

### Verify it worked
```bash
git branch -vv
# Should show: * main (no upstream)
```

## Option 3: Create a New Branch Without Remote Tracking

### Create a new branch from current position
```bash
git checkout -b local-work
```

This creates a new branch `local-work` that doesn't track any remote branch.

## Option 4: Work in Detached HEAD State

### Checkout a specific commit (detached HEAD)
```bash
git checkout <commit-hash>
```

This puts you in a detached HEAD state, not on any branch.

## Option 5: Remove Remote Connection Entirely

### Remove the remote repository
```bash
git remote remove origin
```

This completely removes the connection to the remote repository.

### Add it back later if needed
```bash
git remote add origin https://github.com/abhiraj78907/neuroLink.git
```

## Most Common Use Cases

### Work on a feature branch locally
```bash
git checkout -b feature/my-feature
# Work on your changes
git add .
git commit -m "Your changes"
```

### Work on main without pushing to remote
```bash
git branch --unset-upstream
# Now you can commit locally without affecting remote
```

### Create a backup branch before making changes
```bash
git checkout -b backup-branch
git checkout main
# Now make your changes on main
```

## Check Your Current Status

```bash
# See all branches and their tracking
git branch -vv

# See current branch
git branch

# See remote branches
git branch -r

# See all branches (local + remote)
git branch -a
```

## Reconnect to Remote Later

If you want to reconnect your branch to remote:
```bash
git branch --set-upstream-to=origin/main main
```

Or when pushing:
```bash
git push -u origin main
```


