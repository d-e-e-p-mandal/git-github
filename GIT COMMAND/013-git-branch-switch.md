
# Branch Switching Commands

#### checkout : switch (recomended)
---


## Switch to a Local Branch

### git checkout
- switch to existing branch.
```bash
git checkout Branch-Name
```
---

### git checkout -b
- Use to create new branch and switch.
```bash
git checkout -b Branch-Name
```
---

### git checkout -
- Use to switch previous branch.
```bash
git checkout -
```
---


### git switch:
- switch to existing branch.
```bash
git switch Branch-Name
```
---

### git switch -c:
- Use to create new branch and switch.
```bash
git switch -c Branch-Name
```
----


## Switch to a Remote Branch

### Fetch latest remote branches
- Download latest branch information from remote.
```bash
git fetch origin
```

**Output:**
```
From https://github.com/user/project
 * [new branch] Branch-Name -> origin/Branch-Name
```
---

### Create local branch from remote branch and switch:
```bash
git checkout -b Branch-Name origin/Branch-Name
```

```bash
git switch -c Branch-Name origin/Branch-Name
```
---