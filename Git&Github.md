# Git & GitHub Complete Guide (Beginner → Advanced)

This guide covers everything from **basic Git commands → branching → collaboration → advanced workflows → GitHub usage**

---

# What is Git?

Git is a **version control system** used to:

* Track code changes
* Collaborate with others
* Manage project history

---

# What is GitHub?

**GitHub** is a cloud platform to:

* Host Git repositories
* Collaborate via pull requests
* Manage CI/CD, issues, and projects

---

# Core Concepts

| Concept    | Meaning                       |
| ---------- | ----------------------------- |
| Repository | Project folder tracked by Git |
| Commit     | Snapshot of changes           |
| Branch     | Parallel version of code      |
| Merge      | Combine branches              |
| Remote     | Cloud repo (GitHub)           |

---

# 1. Setup Git

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

# 2. Initialize Repository

```bash
git init
git status
```

---

# 3. Add & Commit

```bash
git add .
git commit -m "Initial commit"
```

---

# 4. View History

```bash
git log
git log --oneline
```

---

# 5. Branching

```bash
git branch                # list branches
git branch feature-x      # create branch
git checkout feature-x    # switch branch
git checkout -b feature-y # create + switch
```

---

# 6. Merge

```bash
git checkout main
git merge feature-x
```

---

# 7. Merge Conflicts

When conflict occurs:

* Edit file manually
* Then:

```bash
git add .
git commit
```

---

# 8. Connect to GitHub

## Add remote

```bash
git remote add origin https://github.com/username/repo.git
```

## Push code

```bash
git push -u origin main
```

## Pull latest

```bash
git pull origin main
```

---

# 9. Push & Pull

```bash
git push
git pull
```

---

# 10. Clone Repository

```bash
git clone https://github.com/username/repo.git
```

---

# 11. Staging Area Concept

```bash
Working Directory → Staging Area → Repository
```

Commands:

```bash
git add file.txt
git commit -m "message"
```

---

# 12. Undo Changes

## Unstage file

```bash
git reset file.txt
```

## Undo commit (keep changes)

```bash
git reset --soft HEAD~1
```

## Hard reset

```bash
git reset --hard HEAD~1
```

---

# 13. Remove Files

```bash
git rm file.txt
git commit -m "remove file"
```

---

# 14. Tags (Versioning)

```bash
git tag v1.0
git push origin v1.0
```

---

# 15. SSH Setup (Recommended)

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

Add key to GitHub → Settings → SSH Keys

---

# 16. Rebase (Advanced)

```bash
git checkout feature
git rebase main
```

---

# 17. Cherry Pick

```bash
git cherry-pick <commit-hash>
```

---

# 18. Git Stash

```bash
git stash
git stash pop
```

---

# 19. Diff

```bash
git diff
git diff --staged
```

---

# 20. GitHub Workflow (Important)

1. Fork repo
2. Clone repo
3. Create branch
4. Make changes
5. Push branch
6. Create Pull Request (PR)

---

# 21. Pull Requests

* Code review
* Discussion
* Merge into main branch

---

# 22. GitHub Features

* Issues
* Actions (CI/CD)
* Projects
* Releases

---

# 23. GitHub Actions (CI/CD)

Example:

```yaml
name: CI

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install
      - run: npm test
```

---

# 24. .gitignore

```
node_modules
.env
dist
```

---

# 25. Advanced Commands

```bash
git reflog
git blame file.txt
git clean -fd
```

---

# 26. Cleanup

```bash
git branch -d feature-x
git remote remove origin
```

---

# Key Concepts Summary

| Concept | Meaning        |
| ------- | -------------- |
| Commit  | Snapshot       |
| Branch  | Parallel work  |
| Merge   | Combine code   |
| Rebase  | Linear history |
| Remote  | Cloud repo     |

---

# Real-world Workflow

For your projects:

* Feature branches for each service
* PR-based merging
* CI/CD via GitHub Actions
* Version tagging for releases

---

# One-line Summary

 Git = **Track and manage code history**
 GitHub = **Collaborate and deploy code**

---
