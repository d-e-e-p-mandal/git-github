# File Tracking Commands


### git add:

```bash
git add 
```
- Add specific file to staging area.
- No output. (*git status*)

---


### git add .
```bash
git add .
```
- add all new and modified files from current folder
- No output. (*git status*)

---

### git add -A

```bash
git add -A
```
- Add all changes (new, modified, deleted files).
- No output. (*git status*)

---

### git add -u:

```bash
git add -u
```
- Add only modified and deleted files (not new files).
- No output. (*git status*)

---

### git add -p

```bash
git add -p
```
- Add changes interactively section by section.

**Output:**
```
Stage this hunk [y,n,q,a,d,?]?
```

---

### git restore:

```bash
git restore file.txt
```
- Discard unstaged changes from a file.
- No output. (*git status*)

------

### git restore --staged:

```bash
git restore --staged file.txt
```
- No output. (*git status*)