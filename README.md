# Git Command Cheat Sheet (Top 50 Commands)

A curated list of the most commonly used Git commands — grouped, explained, and formatted for quick reference.

## Table of Contents

- [Setup & Configuration](#setup-and-configuration)
- [Creating & Cloning Repos](#creating-and-cloning-repos)
- [Basic Snapshotting](#basic-snapshotting)
- [Branches](#branches)
- [Remote Repositories](#remote-repositories)
- [Stashing](#stashing)
- [Viewing History & Info](#viewing-history-and-info)
- [Undoing Changes](#undoing-changes)
- [Merging & Rebasing](#merging-and-rebasing)
- [Tags & Releases](#tags-and-releases)
- [Clean Up](#clean-up)
- [Bonus: Helpful Shortcuts](#bonus-helpful-shortcuts)

---

# Setup and Configuration
- Set Username  
    ```bash
    git config --global user.name "Your Name"
    ```
    Sets your Git username.

- Set Email  
    ```bash
    git config --global user.email "you@example.com"
    ```
    Used for commit attribution.

- View All Configurations  
    ```bash
    git config --list
    ```
    Shows all active Git settings.

---

# Creating and Cloning Repos
- Initialise a repository  
    ```bash
    git init
    ```
    Creates a new local Git repository.

- Clone a repository  
    ```bash
    git clone <repo-url>
    ```
    Downloads a full copy of a remote repository.

---

# Basic Snapshotting
- Check file status  
    ```bash
    git status
    ```
    Shows changed, staged, or untracked files.

- Add a single file  
    ```bash
    git add filename
    ```

- Add all files  
    ```bash
    git add .
    ```

- Commit staged changes  
    ```bash
    git commit -m "Commit message"
    ```

- Commit with all tracked changes auto-staged  
    ```bash
    git commit -am "Message"
    ```

---

# Branches
- Show all branches  
    ```bash
    git branch
    ```

- Create branch  
    ```bash
    git branch new-branch
    ```

- Switch branch  
    ```bash
    git checkout branch-name
    ```

- Create and switch  
    ```bash
    git checkout -b new-branch
    ```

- Delete branch  
    ```bash
    git branch -d branch-name
    ```

---

# Remote Repositories
- Add a remote  
    ```bash
    git remote add origin <url>
    ```

- View remotes  
    ```bash
    git remote -v
    ```

- Push to remote (first push)  
    ```bash
    git push -u origin main
    ```

- Push changes  
    ```bash
    git push
    ```

- Pull latest changes  
    ```bash
    git pull
    ```

---

# Stashing
- Stash current changes  
    ```bash
    git stash
    ```
    Temporarily saves changes.

- Apply most recent stash  
    ```bash
    git stash apply
    ```

- List stashes  
    ```bash
    git stash list
    ```

- Drop a stash  
    ```bash
    git stash drop
    ```

---

# Viewing History and Info
- View commit history  
    ```bash
    git log
    ```

- One-line log  
    ```bash
    git log --oneline
    ```

- Log with graph  
    ```bash
    git log --oneline --graph --decorate
    ```

- Show differences (unstaged)  
    ```bash
    git diff
    ```

- Show staged differences  
    ```bash
    git diff --staged
    ```

- Show commit details  
    ```bash
    git show <commit-id>
    ```

---

# Undoing Changes
- Restore file to last commit  
    ```bash
    git restore filename
    ```

- Unstage a file  
    ```bash
    git restore --staged filename
    ```

- Reset HEAD back one commit (keep changes)  
    ```bash
    git reset HEAD~1
    ```

- Hard reset (delete changes)  
    ```bash
    git reset --hard HEAD~1
    ```

- Revert a commit safely  
    ```bash
    git revert <commit-id>
    ```
    Creates a new commit that undoes the target commit.

---

# Merging and Rebasing
- Merge a branch  
    ```bash
    git merge branch-name
    ```

- Start an interactive rebase  
    ```bash
    git rebase -i HEAD~3
    ```

- Continue rebase after conflict  
    ```bash
    git rebase --continue
    ```

- Abort rebase  
    ```bash
    git rebase --abort
    ```

- View merge conflicts  
    ```bash
    git diff --name-only --diff-filter=U
    ```

---

# Tags and Releases
- Create a tag  
    ```bash
    git tag v1.0.0
    ```

- Create an annotated tag  
    ```bash
    git tag -a v1.0.0 -m "Release message"
    ```

- Push tags  
    ```bash
    git push --tags
    ```

---

# Clean Up
- Remove untracked files  
    ```bash
    git clean -f
    ```

- Remove untracked directories  
    ```bash
    git clean -fd
    ```

- View what will be removed  
    ```bash
    git clean -n
    ```

- Prune stale remote-tracking branches  
    ```bash
    git fetch --prune
    ```

---

# Bonus: Helpful Shortcuts
- Show last commit  
    ```bash
    git show
    ```

- Amend last commit message  
    ```bash
    git commit --amend
    ```

- See what branch you’re on  
    ```bash
    git rev-parse --abbrev-ref HEAD
    ```

---