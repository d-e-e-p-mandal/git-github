## Set UserName & Email

### Global:

```bash
git config --global user.name "Deep Mandal"
```
- No Output.

```bash
git config --global user.email "deep@gmail.com"
```
- No Output.

**Check UserName and Email:**

```bash
git config --global user.name
```

```bash
git config --global user.email
```

-----------------

### Local:
```bash
git config --local user.name "Deep Office"
```
- No Output.

```bash
git config --local user.email "office@company.com"
```
- No Output.

**Check UserName and Email:**

```bash
git config --local user.name
```

```bash
git config --local user.email
```

-----------

### System: 
- system may require `admin/sudo` permission.(Mac/Linx)

```bash
git config --system user.name "System User"
```
- No Output.

```bash
git config --system user.email "system@gmail.com"
```
- No Output.

**Check UserName and Email:**
```bash
git config --system user.name
```

```bash
git config --system user.email
```

|Type  |  Scope|
|---|---|
--local | Current project only
--global | Current user all projects
--system | Entire computer all users

### Check Current project User:

```bash
git config user.name
```

```bash
git config user.email
```

--------------

## git config --list:
```bash
git config --list
```

**Output:**
```
credential.helper=osxkeychain
init.defaultbranch=main
user.name=“Deep
user.email=deepmandal9091@gmail.com
color.ui=auto
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
core.ignorecase=true
core.precomposeunicode=true
remote.origin.url=https://github.com/d-e-e-p-mandal/Git-GIthub.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.main.remote=origin
```

-------------

### git config --show-origin --list:
```bash
git config --show-origin --list
```

**Output:**
```
file:/Applications/Xcode.app/Contents/Developer/usr/share/git-core/gitconfig    credential.helper=osxkeychain
file:/Applications/Xcode.app/Contents/Developer/usr/share/git-core/gitconfig    init.defaultbranch=main
file:/Users/deepmandal/.gitconfig       user.name=“Deep
file:/Users/deepmandal/.gitconfig       user.email=deepmandal9091@gmail.com
file:/Users/deepmandal/.gitconfig       color.ui=auto
file:.git/config        core.repositoryformatversion=0
file:.git/config        core.filemode=true
file:.git/config        core.bare=false
file:.git/config        core.logallrefupdates=true
file:.git/config        core.ignorecase=true
file:.git/config        core.precomposeunicode=true
file:.git/config        remote.origin.url=https://github.com/d-e-e-p-mandal/Git-GIthub.git
file:.git/config        remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
file:.git/config        branch.main.remote=origin
```

--------

### git config --unset user.name:

```bash
git config --unset user.name
```
- No Output.

```bash
git config --unset user.email
```
- No Output.