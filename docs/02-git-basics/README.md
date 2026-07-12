# Git Basics

## Objective

Understand the basic Git workflow by learning how to initialize a repository, check repository status, stage changes, create commits, and view commit history.

---

# Git Workflow

```text
Create / Modify File
        │
        ▼
Working Directory
        │
   git status
        │
        ▼
   git add
        │
        ▼
Staging Area
        │
   git commit
        │
        ▼
Local Repository
        │
   git push
        │
        ▼
GitHub Repository
```

---

# 1. git init

## Purpose

Initializes a new Git repository.

## Syntax

```bash
git init
```

## Output

```text
Initialized empty Git repository in /home/srav/git-zero-to-hero/.git/
```

## Explanation

Creates the hidden `.git` directory that stores the repository history and configuration.

---

# 2. git status

## Purpose

Displays the current status of the repository.

## Syntax

```bash
git status
```

## Example Output

```text
On branch main

Changes not staged for commit:

modified: README.md
```

## Explanation

Shows:

- Current branch
- Modified files
- Staged files
- Untracked files

---

# 3. git add

## Purpose

Moves changes from the Working Directory to the Staging Area.

## Syntax

```bash
git add README.md
```

or

```bash
git add .
```

## Example Output

```text
Changes to be committed:

modified: README.md
```

## Explanation

Stages selected changes for the next commit.

---

# 4. git commit

## Purpose

Creates a snapshot of the staged changes.

## Syntax

```bash
git commit -m "Add initial README"
```

## Example Output

```text
[main 6e712aa] Add Git introduction documentation
```

## Explanation

Stores the staged changes permanently in the local repository.

---

# 5. git log

## Purpose

Displays commit history.

## Syntax

```bash
git log
```

## Example Output

```text
commit 6e712aa...
Author: Sravani
```

## Explanation

Shows:

- Commit ID
- Author
- Date
- Commit Message

---

# Key Learnings

- Initialized a Git repository.
- Checked repository status.
- Staged changes.
- Created commits.
- Viewed commit history.

---

# Interview Notes

## Q1. What does `git init` do?

Initializes an empty Git repository.

---

## Q2. What does `git status` display?

Displays the current state of the repository.

---

## Q3. What is the purpose of `git add`?

Moves selected changes from the Working Directory to the Staging Area.

---

## Q4. What does `git commit` do?

Creates a snapshot of the staged changes.

---

## Q5. What does `git log` show?

Displays the commit history of the repository.

---

# Next Step

The next chapter covers `git diff`, `git restore`, and how to inspect changes before committing.
