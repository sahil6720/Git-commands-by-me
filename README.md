# Git Command Reference

A practical guide to Git commands for everyday development, branch management, remote collaboration, and project setup.

## Table of Contents

- [Repository Setup](#repository-setup)
- [Tracking and Committing Changes](#tracking-and-committing-changes)
- [Branch Management](#branch-management)
- [Merging and Rebasing](#merging-and-rebasing)
- [Stashing Changes](#stashing-changes)
- [Remote Repositories](#remote-repositories)
- [Undoing Changes](#undoing-changes)
- [Files and Tags](#files-and-tags)
- [Inspecting History](#inspecting-history)
- [Complete New Project Workflow](#complete-new-project-workflow)
- [Daily Workflow](#daily-workflow)

## Repository Setup

| Command | Purpose |
| --- | --- |
| `git init` | Initialize a new local repository. |
| `git clone <url>` | Copy an existing repository to your computer. |
| `git status` | View the working tree and staging area status. |

## Tracking and Committing Changes

| Command | Purpose |
| --- | --- |
| `git add .` | Stage changes in the current directory and its subdirectories. |
| `git add -A` | Stage additions, modifications, and deletions across the repository. |
| `git add <file>` | Stage a specific file. |
| `git add "*.js"` | Stage matching JavaScript files. |
| `git commit -m "message"` | Commit staged changes. |
| `git commit -am "message"` | Stage changes to tracked files and commit them. New untracked files are excluded. |
| `git commit --amend` | Replace the latest commit using the current staged changes and an editable message. |

Quote file patterns to let Git interpret them. Amending a published commit rewrites its history.

## Branch Management

| Command | Purpose |
| --- | --- |
| `git branch` | List local branches. |
| `git branch <name>` | Create a branch. |
| `git switch <branch>` | Switch to an existing branch. |
| `git switch -c <branch>` | Create and switch to a branch. |
| `git checkout <branch>` | Switch branches using the older command. |
| `git checkout -b <branch>` | Create and switch to a branch. |
| `git branch -d <branch>` | Delete a fully merged branch. |
| `git branch -D <branch>` | Force-delete a local branch, even if unmerged. |
| `git branch -M main` | Rename the current branch to main, overwriting an existing branch of that name if necessary. |

## Merging and Rebasing

| Command | Purpose |
| --- | --- |
| `git merge <branch>` | Merge the specified branch into the current branch. |
| `git rebase main` | Replay the current branch's commits on top of main. |

Rebasing rewrites commit history. Coordinate with collaborators before rebasing shared branches.

## Stashing Changes

| Command | Purpose |
| --- | --- |
| `git stash` | Temporarily save tracked working tree and staged changes. |
| `git stash pop` | Apply the latest stash and remove it if successful. |
| `git stash list` | List saved stashes. |

Use `git stash -u` to include untracked files.

## Remote Repositories

| Command | Purpose |
| --- | --- |
| `git remote add origin <url>` | Add a remote named origin. |
| `git remote -v` | Display remote URLs. |
| `git push` | Push commits according to the configured upstream and push settings. |
| `git push -u origin main` | Push main and set its upstream branch. |
| `git push origin main` | Push the local main branch to origin. |
| `git fetch` | Download remote updates without merging them. |
| `git pull` | Fetch and integrate changes into the current branch. |
| `git pull origin main` | Fetch origin/main and integrate it into the current branch. |
| `git push --force` | Force-update remote history. Use with extreme care. |

For intentional history rewrites, prefer `git push --force-with-lease` to reduce the risk of overwriting unexpected remote changes.

## Undoing Changes

| Command | Purpose |
| --- | --- |
| `git reset --soft HEAD~1` | Undo the last commit while keeping its changes staged. |
| `git reset --hard HEAD~1` | Move back one commit and discard tracked changes in the index and working tree. |
| `git restore <file>` | Discard unstaged changes in a tracked file. |
| `git restore --staged <file>` | Unstage a file while keeping its working tree changes. |
| `git revert <commit>` | Create a new commit that reverses an earlier commit. |
| `git clean -fd` | Remove untracked files and directories. |

**Caution:** Hard resets, restores, forced branch deletion, and cleaning can discard work. Preview cleanup with `git clean -nd` before running it. For shared commits, `git revert` preserves history.

## Files and Tags

| Command | Purpose |
| --- | --- |
| `git rm <file>` | Remove a tracked file and stage its deletion. |
| `git mv <old> <new>` | Move or rename a tracked file and stage the change. |
| `git tag` | List tags. |
| `git tag v1.0` | Create a lightweight tag on the current commit. |
| `git push origin --tags` | Push all local tags to origin. |

## Inspecting History

| Command | Purpose |
| --- | --- |
| `git log` | Display commit history. |
| `git log --oneline` | Display a concise commit history. |
| `git diff` | Show unstaged changes to tracked files. |
| `git diff --staged` | Show changes staged for the next commit. |
| `git show <commit>` | Show details and changes for a commit. |
| `git reflog` | Show local reference movements, including recent HEAD changes. |
| `git cherry-pick <commit>` | Apply a commit's changes to the current branch as a new commit. |

## Complete New Project Workflow

Run these commands in your project directory. Replace `<url>` with the URL of your remote repository.

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <url>
git push -u origin main
```

This workflow assumes the remote repository is empty. If it already contains commits, clone it first or reconcile the histories before pushing.

## Daily Workflow

```bash
git pull
git status
git add .
git commit -m "Describe the changes"
git push
```

Review changes with `git diff` and `git diff --staged` before committing. Keep credentials and other sensitive files out of the repository using `.gitignore`.

