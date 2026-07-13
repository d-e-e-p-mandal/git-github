# Git Information & Repository Status Commands

### git status:
```bash
git status
```
**Purpose:**
- Shows current repository status. In other word, Shows current state of repository

**Displays:**
- Current branch
- Modified files
- New files
- Deleted files
- Files ready to commit

**Output:**
```
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        GIT COMMAND/001_git_introduction_cmd.md
        GIT COMMAND/002_git_config.md
        GIT COMMAND/003_repo_create_cmd.md
        GIT COMMAND/004_repository_information_cmd.md

nothing added to commit but untracked files present (use "git add" to track)
```

--------------

### git status -s
```bash
git status -s
```
**Purpose:**
- Short version of git status.

**Output:**
```
?? "GIT COMMAND/001_git_introduction_cmd.md"
?? "GIT COMMAND/002_git_config.md"
?? "GIT COMMAND/003_repo_create_cmd.md"
?? "GIT COMMAND/004_repository_information_cmd.md"
```

## Symbols

| Symbol | Meaning |
|----------|----------|
| M | Modified |
| A | Added |
| D | Deleted |
| ?? | Untracked |

----------------------

### git rev-parse

```bash
git rev-parse HEAD
```

**Purpose:**
```
Shows commit hash.
```

**Output:**
```
ab76b5023a6d5437a8987b6d68554ddbdd92a18c
```

--------------

### git rev-parse --abbrev-ref

```bash
git rev-parse --abbrev-ref HEAD
```

**Meaning:**
- Shows commit id or branch name


**Output:**
```bash
main
```

---------------

### git show-ref:

```bash
git show-ref
```

**Purpose:**
- Shows all Git references.
- Shows all branches and tags

**Displays:**
- Branches
- Tags
- Remote branches

**Output:**
```
ab76b5023a6d5437a8987b6d68554ddbdd92a18c refs/heads/main
ab76b5023a6d5437a8987b6d68554ddbdd92a18c refs/remotes/origin/HEAD
ab76b5023a6d5437a8987b6d68554ddbdd92a18c refs/remotes/origin/main
```

--------

### git symbolic-ref:
```bash
git symbolic-ref HEAD
```
**Purpose:**
- Shows current branch reference.
- Example of Meaning : HEAD points to: main branch

**Output:**
```
refs/heads/main
```

------

### git count-objects:
```bash
git count-objects
```

**Purpose:**
- Shows Git object statistics.

**Output:**
```
60 objects, 248 kilobytes
```

------------
### git count-objects -v:
```bash
git count-objects -v
```

**Purpose:**
- Shows Git repository storage information

**Output:**
```
count: 60
size: 248
in-pack: 6
packs: 1
size-pack: 2
prune-packable: 0
garbage: 0
size-garbage: 0
```

**Explanation:**

| Field | Meaning |
|----------|----------|
| count | Loose objects |
| size | Loose object size |
| in-pack | Packed objects |
| packs | Number of pack files |
| size-pack | Packed size |

---------------------------