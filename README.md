# Git & GitHub — Complete Operational Guide

> A structured reference manual for version control using Git and GitHub.

---

## Table of Contents

- [Core Architecture](#core-architecture)
- [Initial Setup](#initial-setup)
- [Create & Push a New Project](#create--push-a-new-project)
- [Daily Workflow](#daily-workflow)
- [Pull & Conflict Resolution](#pull--conflict-resolution)
- [Branching](#branching)
- [Versioning with Tags](#versioning-with-tags)
- [Releases](#releases)
- [Undo & Recovery](#undo--recovery)
- [History & Logs](#history--logs)
- [SSH Authentication](#ssh-authentication)
- [Pull Request Workflow](#pull-request-workflow)
- [Advanced Commands](#advanced-commands)
- [Repository Structure](#repository-structure)
- [Best Practices](#best-practices)
- [Official Resources](#official-resources)

---

## Core Architecture

Git operates across four areas:

```
Working Directory → Staging Area → Local Repository → Remote (GitHub)
```

| Area | Description |
|---|---|
| Working Directory | Where you edit files |
| Staging Area | Changes prepared for commit |
| Local Repository | Committed snapshots on your machine |
| Remote Repository | GitHub — shared and hosted |

**Flow:**
```
Edit → git add → git commit → git push → GitHub
GitHub → git pull → Local
```

---

## Initial Setup

Install Git: https://git-scm.com/downloads

```bash
# Configure identity (one-time)
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Verify configuration
git config --list
```

---

## Create & Push a New Project

```bash
# 1. Initialize Git in your project folder
git init

# 2. Stage all files
git add .

# 3. Initial commit
git commit -m "Initial commit"

# 4. Connect to GitHub (create the repo on GitHub first)
git remote add origin https://github.com/username/repo.git

# Verify remote connection
git remote -v

# 5. Push to GitHub
git branch -M main
git push -u origin main
```

---

## Daily Workflow

```bash
# Check status of changes
git status

# See file differences
git diff

# Stage a specific file
git add file.py

# Stage all changes
git add .

# Commit with a message
git commit -m "Describe what changed"

# Push to GitHub
git push origin main
```

---

## Pull & Conflict Resolution

Always pull before pushing to avoid conflicts.

```bash
# Sync with remote
git pull origin main
```

**If a conflict occurs:**

1. Open the conflicting file
2. Remove Git conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
3. Save your resolved version, then:

```bash
git add .
git commit -m "Resolve merge conflict"
git push origin main
```

**If push is rejected (`rejected — fetch first`):**

```bash
git pull origin main --rebase
git push origin main
```

---

## Branching

```bash
# Create and switch to a new branch
git checkout -b feature-login

# Switch back to main
git checkout main

# Push branch to GitHub
git push origin feature-login

# Merge branch into main (after review)
git checkout main
git merge feature-login
git push origin main
```

> **Pro tip:** Enterprise teams never push directly to `main`. Always use branches and Pull Requests.

---

## Versioning with Tags

```bash
# Create an annotated tag
git tag -a v1.0 -m "Release version 1.0"

# Push a specific tag
git push origin v1.0

# Push all tags at once
git push --tags
```

---

## Releases

### Simple Update (Quick)

```bash
git add .
git commit -m "Release v2.0 - major improvements"
git push origin main
```

### Professional Release (Recommended)

```bash
git add .
git commit -m "Prepare release v2.0"
git tag -a v2.0 -m "Version 2 release"
git push origin main
git push origin v2.0
```

### Create a GitHub Release Page

1. Go to your repository on GitHub
2. Click **Releases** → **Draft new release**
3. Select tag `v2.0`
4. Add release notes
5. Click **Publish release**

---

## Clone an Existing Repository

```bash
git clone https://github.com/username/repo.git
```

This creates a local folder with the full project and history.

---

## Undo & Recovery

```bash
# Undo last commit but keep changes staged
git reset --soft HEAD~1

# Undo last commit and discard changes entirely
git reset --hard HEAD~1

# Restore a specific file to its last committed state
git restore file.py
```

---

## History & Logs

```bash
# Full commit history
git log

# Compact one-line view
git log --oneline

# Visual branch graph
git log --graph --oneline --all
```

---

## SSH Authentication

SSH is more secure than HTTPS and removes the need to enter credentials.

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your@email.com"

# Test connection to GitHub
ssh -T git@github.com

# Switch remote URL to SSH
git remote set-url origin git@github.com:username/repo.git
```

Add your public key to GitHub: **Settings → SSH and GPG Keys → New SSH Key**

---

## Pull Request Workflow

Used in team environments to review code before merging.

1. Create a feature branch
2. Push branch to GitHub
3. Open a Pull Request on GitHub
4. Team reviews and approves
5. Merge into `main`

---

## Advanced Commands

```bash
# Fetch remote changes without merging
git fetch origin

# Rebase current branch onto main
git rebase main

# Temporarily save uncommitted changes
git stash

# Restore stashed changes
git stash pop
```

---

## Repository Structure

Recommended layout for professional projects:

```
project/
│
├── src/               # Source code
├── tests/             # Test files
├── .gitignore         # Files Git should ignore
├── README.md          # Project documentation
├── requirements.txt   # Dependencies
└── CHANGELOG.md       # Version history
```

### `.gitignore` Example (Python)

```
__pycache__/
*.pyc
venv/
.env
```

> Create `.gitignore` before your first commit.

---

## Professional Branching Strategy

```
main   → production-ready code
dev    → active development
feature/*, fix/*  → individual tasks
```

Tag every release (`v1.0`, `v2.0`) and maintain a `CHANGELOG.md`.

---

## Best Practices

- Commit small, logical changes
- Write clear, descriptive commit messages
- Always pull before you push
- Use branches for new features or fixes
- Tag all releases
- Never commit secrets, API keys, or passwords
- Use `.gitignore` from the start

---

## Official Resources

| Resource | URL |
|---|---|
| Git Official Docs | https://git-scm.com/docs |
| GitHub Docs | https://docs.github.com/en |
| Atlassian Git Tutorial | https://www.atlassian.com/git/tutorials |
| Pro Git Book (Free) | https://git-scm.com/book/en/v2 |
