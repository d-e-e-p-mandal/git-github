# Repository Creation Commands:

## git init:
- Create a new Git repository in current folder.

```bash
git init
```

**Output:**
```
Initialized empty Git repository in /project/.git/
```

-------

## git init -b main:
- Create repository with branch name main.

```bash
git init -b main
```

Output:
```
Initialized empty Git repository in /project/.git/
```

---------

## git init --bare:
- Repository will contain only Git data (commits, branches, history)
- No project files to edit.

```bash
git init --bare
```

Output:
```
Initialized empty Git repository in /project/.git/
```

## git clone:
- Copy remote repository to local system.

```bash
git clone https://github.com/user/project.git
```

Output:
```
Cloning into 'project'...
remote: Enumerating objects: 20, done.
Receiving objects: 100% (20/20), done.
```

---------

## git clone --bare:
- Repository will contain only Git data (commits, branches, history)
- No project files to edit.

```bash
git clone --bare https://github.com/user/project.git
```

Output:
```
Cloning into bare repository 'project.git'...
```

## git clone --mirror:
- Full exact backup of repository

```bash
git clone --mirror https://github.com/user/project.git
```

Output:
```
Cloning into bare repository 'project.git'...
```

------------------

## git clone --depth 1:
- Clone only latest commit history.

```bash
git clone --depth 1 https://github.com/user/project.git
```

**Output:**
```
Cloning into 'project'...
```

-------------

## git clone -b main:
- Clone specific branch repository.

```bash
git clone -b main https://github.com/user/project.git
```

Output:
```
Cloning into 'project'...
```