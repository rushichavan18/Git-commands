# Git-commands

# Git Commands — Quick Reference for My `scripts` Repo

This file is for **future me** 😄  
When I see a command, I should instantly know **what it does** and **why I use it**.

---

## 🧩 Basic Shell Commands (around Git)

### `cd scripts/`
Change into the `scripts` directory.  
**Why:** This is the folder where my Git repository and shell scripts live.

### `cd .git/`
Enter the hidden `.git` directory.  
**Why:** To explore internal Git data (HEAD, objects, refs) while learning Git internals. Not needed in daily workflow.

### `cd`
Go to the home directory.  
**Why:** Quick way to return “home” from anywhere in the filesystem.

### `ls`, `ls -l`, `ls -a`
List files in the current directory.  
- `ls` → basic list  
- `ls -l` → detailed (permissions, owner, size, time)  
- `ls -a` → also show hidden files (like `.git`)  
**Why:** See which files and folders exist and check their details.

### `clear`
Clear the terminal screen.  
**Why:** Clean up the terminal when it becomes cluttered.

### `rm file`
Delete a file (example: `rm md`, `rm README`).  
**Why:** Remove files I no longer need.

---

## 🧱 Git Setup & Repo Initialization

### `git --version`
Show installed Git version.  
**Why:** Confirm that Git is installed and working.

### `git init`
Initialize a new Git repository in the current folder.  
**Why:** Start tracking this directory with Git (creates `.git/`).

### `cat HEAD` (inside `.git`)
Show the content of the `HEAD` file.  
**Why:** See which branch `HEAD` is pointing to (usually `refs/heads/master` or `main`).

---

## 📊 Checking Repository Status and History

### `git status`
Show the current state of the working directory and staging area.  
**Why:** To check:
- which files are untracked  
- which files are staged  
- which files are modified  

I should run this often while working.

### `git log`
Show full commit history.  
**Why:** See what commits were made, by whom, and when.

### `git log --oneline`
Show a compact commit history (one line per commit).  
**Why:** Quick and clean view of history, useful before merging or debugging.

---

## 📥 Staging & Committing Changes

### `git add 3_idiots.sh`
Stage a specific file.  
**Why:** Mark this file’s changes to be included in the next commit.

### `git add .`
Stage **all** new and modified files in the current directory.  
**Why:** Quickly stage everything I changed (use carefully).

### `git commit -m "message"`
Create a commit with a message.  
**Why:** Save a snapshot of staged changes with a clear explanation, e.g.  
- `"added 3_idiots script"`  
- `"added shell scripts"`  
- `"added readme"`

---

## 🔁 Undoing / Restoring

### `rm 3_idiots.sh`
Remove the file from the working directory.  
**Why:** Simulate accidental deletion or intentionally delete a tracked file.

### `git restore 3_idiots.sh`
Restore the file from the last committed version.  
**Why:** Undo accidental delete or unwanted changes to a tracked file.

---

## 👤 Git Configuration (Identity)

### `git config --global user.name "yourname"`
Set the global Git username.  
**Why:** So all my commits are tagged with my name.

### `git config --global user.email "you@example.com"`
Set the global Git email.  
**Why:** Used by Git hosting platforms (like GitHub) to associate commits with my account.

---

## 📄 README File Management

### `touch README.md`
Create an empty `README.md` file.  
**Why:** Add project documentation and notes for myself and others.

---

## 🌿 Branching & Switching

### `git branch`
List all branches and show the current branch (marked with `*`).  
**Why:** See what branches exist (e.g. `master`, `dev`, `staging`).

### `git checkout -b dev`
Create a new branch called `dev` and switch to it.  
**Why:** Start working on new features without touching the `master` branch.

### `git checkout master`
Switch to the `master` branch.  
**Why:** Go back to the main stable branch.

### `git switch master` / `git switch dev`
Switch to branches using the newer `switch` command.  
**Why:** A cleaner and more modern way to change branches.

### `git checkout -b staging`
Create a new `staging` branch and switch to it.  
**Why:** Use it as an intermediate branch for testing before merging to `master`.

---

## 🌱 Working on Dev Branch

### `vim from_dev.txt`
Create/edit a file in the `dev` branch.  
**Why:** Add changes that belong only to the `dev` branch initially.

### `git add from_dev.txt`
Stage the new `from_dev.txt` file.  
**Why:** Prepare it to be included in the next commit on `dev`.

### `git commit -m "added dev file"`
Commit the new dev branch file.  
**Why:** Save `dev`-specific work with a meaningful message.

---

## 🔀 Merging Branches

### `git checkout master`
Switch to the `master` branch where I want to bring changes.  
**Why:** The branch **into** which I merge must be checked out.

### `git merge dev`
Merge the `dev` branch into `master`.  
**Why:** Bring completed and tested features from `dev` into `master`.

### `cat from_dev.txt` (on master)
View the content of `from_dev.txt` on `master`.  
**Why:** Confirm the merge brought in the new file from `dev`.

---

## 🌐 Remotes & GitHub

### `git remote -v`
Show all configured remotes and their URLs.  
**Why:** Check which GitHub repo this local repo is connected to.

### `git remote add origin https://github.com/username/scripts.git`
Add a remote named `origin`.  
**Why:** Link the local repo to a remote GitHub repository.

### `git remote set-url origin <url>`
Change the remote URL.  
**Why:** Fix the remote address or switch from HTTPS to SSH/token.

### `git push origin master`
Push the `master` branch to the remote `origin`.  
**Why:** Upload my commits to GitHub so they are backed up and shareable.

### `git clone git@github.com:User/Repo.git`
Clone a remote repo using SSH.  
**Why:** Download a copy of someone’s (or my) repository to work locally.

---

## 🔑 SSH Keys (for GitHub)

### `ssh-keygen`
Generate a new SSH key pair.  
**Why:** Set up passwordless, secure authentication with GitHub or remote servers.

### `cd .ssh` + `cat id_ed25519.pub`
Go to the `.ssh` directory and display the public key.  
**Why:** Copy this key to GitHub → SSH Keys to enable SSH-based Git operations.

---

## 🛠 SSH Configuration

### `cat /etc/ssh/sshd_config`
Show the SSH server’s configuration file.  
**Why:** Check how SSH is set up (port, login rules, key auth, etc).

### `cat /etc/ssh/sshd_config | grep -i ssh`
Filter the SSH config for lines containing “ssh”.  
**Why:** Quickly find SSH-related configuration options.

---

## 🧠 Mini Mental Model

- `git init` → Start tracking this project  
- `git status` → See what’s going on  
- `git add` → Select what to include  
- `git commit` → Save a version with a message  
- `git branch` / `switch` / `checkout` → Manage parallel lines of work  
- `git merge` → Combine work back into main  
- `git remote` / `push` / `clone` → Sync with GitHub  
- `ssh-keygen` → Let GitHub trust this machine  

---


Git Command Flowchart
a) Mermaid Flowchart (for GitHub / tools that support it)

If you add this to a markdown file (like another section in README), GitHub will render it:

flowchart LR
    A[Start project folder] --> B[git init]
    B --> C[git status]
    C --> D[git add <files>]
    D --> E[git commit -m "message"]
    E --> F[git branch dev]
    F --> G[git checkout dev]
    G --> H[Edit files<br/>vim from_dev.txt]
    H --> I[git add from_dev.txt]
    I --> J[git commit -m "added dev file"]
    J --> K[git checkout master]
    K --> L[git merge dev]
    L --> M[git remote add origin <url>]
    M --> N[git push origin master]

==============

b) Simple Text Flow (if Mermaid doesn’t render)
1. Create repo
   - git init
   - git status

2. First commit
   - git add <files>
   - git commit -m "initial commit"

3. Create and work on feature branch
   - git branch dev
   - git checkout dev
   - (edit files, e.g. vim from_dev.txt)
   - git add from_dev.txt
   - git commit -m "added dev file"

4. Merge back to master
   - git checkout master
   - git merge dev

5. Connect to GitHub and push
   - git remote add origin <github-url>
   - git push origin master
===========

