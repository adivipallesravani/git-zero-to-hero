# Introduction to Git

## Objective

Understand what Git is, why version control is required, and how Git manages changes in a software project.

---

## What is Git?

Git is a distributed version control system used to track changes in files over time. It enables developers to maintain version history, collaborate efficiently, and restore previous versions when required.

---

## Why do we need Git?

Without Git:

- Changes cannot be tracked easily.
- Recovering previous versions is difficult.
- Team collaboration becomes challenging.
- File history is lost.

With Git:

- Tracks every change.
- Maintains complete version history.
- Supports collaboration.
- Allows restoring previous versions.

---

## Git Architecture

```text
Working Directory
        │
        │ git add
        ▼
Staging Area
        │
        │ git commit
        ▼
Local Repository
        │
        │ git push
        ▼
Remote Repository (GitHub)
```

---

## Components

### Working Directory

The working directory contains the files currently being created or modified.

---

### Staging Area

The staging area contains changes selected for the next commit using `git add`.

---

### Local Repository

The local repository stores commits on the developer's machine.

---

### Remote Repository

The remote repository stores the project on platforms like GitHub for backup and collaboration.

---

## Key Learnings

- Understood version control.
- Learned Git architecture.
- Understood the Working Directory.
- Learned the purpose of the Staging Area.
- Understood Local and Remote repositories.

---

## Interview Notes

### Q1. What is Git?

Git is a distributed version control system that tracks file changes and maintains version history.

---

### Q2. What is Version Control?

Version control is the process of tracking and managing changes to files over time.

---

### Q3. What is the difference between Git and GitHub?

Git is a version control system.

GitHub is a cloud platform that hosts Git repositories.

---

### Q4. What is the Working Directory?

The Working Directory contains the files currently being edited.

---

### Q5. What is the Staging Area?

The Staging Area contains changes selected for the next commit.

---

### Q6. What is the Local Repository?

The Local Repository stores commits on the developer's machine.

---

### Q7. What is the Remote Repository?

The Remote Repository stores the Git repository on platforms such as GitHub.

---

## Next Step

The next chapter explains `git init`, `git status`, `git add`, and `git commit` in detail.
