# Commit Command:

### git commit:

```bash
git commit
```
- Create a commit and open editor for commit message.

**Output:**
```
[main abc1234] Initial commit
 2 files changed, 20 insertions(+)
```

---

### git commit -m:

- `m` stand message.

```bash
git commit -m "abc file add"
```
- Create a commit with message in command line.

**Output:**
```
[main abc1234] Initial commit
 2 files changed, 20 insertions(+)
```

### git commit -a -m:

```bash
git commit -a -m "Updated files"
```
- Commit all tracked modified files directly.

**Output:**
```
[main def5678] Updated files
 3 files changed, 15 insertions(+)
```

### git commit --amend

```bash
git commit --amend
```
- Edit the last commit message or add staged changes to it.

**Output:**
```
[main ghi9012] Updated last commit
```

---

### git commit --amend -m:

```bash
git commit --amend -m "Corrected commit message"
```
- Replace the last commit message directly.

**Output:**
```
[main ghi9012] Corrected commit message
```