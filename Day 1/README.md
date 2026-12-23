# Day 1: Git Basics

A simple, beginner-friendly guide to Git for students and freshers. No prior Git experience needed.

**Practice project used in this guide:** `my-first-project` (`index.html`, `notes.txt`, `style.css`).

> **Note:** Windows outputs (`git --version`, `where.exe git`, `git init -b main`, `git status`, `git add`, `git commit`, `git diff`, `git log`, `git config`) were tested with **Git 2.56.1.windows.1**; illustrative edited examples and Linux outputs are labelled as **sample outputs**.

---

## Table of Contents

- [1. What is a Version Control System (VCS)?](#1-what-is-a-version-control-system-vcs)
- [2. Types of Version Control Systems](#2-types-of-version-control-systems)
- [3. What is Git?](#3-what-is-git)
- [4. How Git Works: The Three Areas](#4-how-git-works-the-three-areas)
- [5. Install Git and Verify](#5-install-git-and-verify)
- [6. First-Time Git Configuration](#6-first-time-git-configuration)
- [7. Start a Repository](#7-start-a-repository)
- [8. Basic Daily Commands (status, add, commit, log, diff)](#8-basic-daily-commands-status-add-commit-log-diff)
- [Hands-On Lab: my-first-project](#hands-on-lab-my-first-project)
- [Cheat Sheet](#cheat-sheet)
- [Glossary](#glossary)
- [Practice Tasks](#practice-tasks)
- [What's Next: Day 2](#whats-next-day-2)

---

## 1. What is a Version Control System (VCS)?

### Definition
A **Version Control System (VCS)** is a tool that saves changes to your files over time.
You can see old versions, compare changes, and go back if something breaks.

### What
When a folder is tracked by a VCS, it is called a **repository** (or **repo**). Each saved checkpoint is a **version** (snapshot) storing:
- What changed
- Who changed it
- When and why it changed

### Why
Without a VCS, people create messy copies like `index_final.html`, `index_final2.html`, and `index_NEW.html`. That causes:
- Lost work when someone overwrites a file
- Confusion about which file is the latest
- No way to see what broke yesterday

### Where it is used
- Developers (code, websites, apps)
- DevOps and Cloud engineers (scripts, configs)
- Testers and data engineers (tests, analysis files)
- Writers and students (docs, notes, college projects)

### How
1. Put your project in a folder (`my-first-project`).
2. Start tracking it with a VCS.
3. Edit files (`index.html`).
4. Save a version with a short note.
5. Repeat — and restore an older version anytime.

### Real-life example
- **School project:** Four friends edit `report.docx` by email. Someone deletes Chapter 3 by mistake. With a VCS, everyone works on one file and can restore Chapter 3 in seconds.
- **Software team:** One teammate edits `index.html`, another edits `style.css`. Both changes are saved separately with names, dates, and messages.

### Commands
No commands yet. You will install Git in **Topic 5**.

### Common mistakes and fixes
- **Mistake:** Using `Ctrl+Z` (Undo) as version control. **Fix:** Undo forgets history when you close the app. Use a VCS for permanent history.
- **Mistake:** Keeping folders named `backup1`, `backup2`. **Fix:** Keep one folder and let the VCS save history.

### Questions and Answers

**Basic**
1. **Q: What does VCS stand for?**
   **A:** Version Control System — a tool that tracks file changes over time.
2. **Q: What is a repository (repo)?**
   **A:** A project folder tracked by a VCS.
3. **Q: Why not just rename files like `final_v2.html`?**
   **A:** Manual copies get messy and confusing. A VCS keeps one clean file name and stores all old versions.

**Intermediate**
4. **Q: What details does a VCS record for each saved version?**
   **A:** The changes, a unique ID, author name/email, date/time, and a short message.
5. **Q: How is a VCS better than Google Drive or a USB backup?**
   **A:** Backups only copy files. A VCS tracks line-by-line edits, shows who changed what, and helps teams edit together.
6. **Q: Is a VCS useful for a solo student project?**
   **A:** Yes. Even alone, you can undo mistakes and remember what changed last week.

**Advanced**
7. **Q: Scenario: The website worked yesterday and broke today. How does a VCS help?**
   **A:** Check the history log, compare changes since yesterday, find the exact broken line, and restore it.
8. **Q: Scenario: A manager says, "We are only two people, we don't need a VCS." What do you say?**
   **A:** Two people can still overwrite each other's files. A VCS takes minutes to set up and protects your work from day one.
9. **Q: Scenario: Are huge videos best stored in a standard VCS?**
   **A:** No. Standard VCS works best for text files (code, HTML, configs). Large videos make repos slow, so use cloud storage or Git LFS.

---

## 2. Types of Version Control Systems

### Definition
There are three types of VCS: **Local**, **Centralized**, and **Distributed**.
They differ in *where* the history lives and *how* teams share work.

### What

**1. Local VCS** — History is saved only on **your computer** (example: RCS).
```text
[ Your Computer ]
  Working Files ---> Local History DB (v1, v2, v3)
```

**2. Centralized VCS (CVCS)** — Full history lives on **one central server** (examples: **SVN**, **CVS**, **Perforce**).
```text
          [ Central Server: Full History ]
             /           |            \
        [Dev A]       [Dev B]       [Dev C]
        (files)       (files)       (files)
```

**3. Distributed VCS (DVCS)** — **Every developer** gets a full copy of the entire history (examples: **Git**, **Mercurial**).
```text
        [ Remote Server: Full History ]
           /           |            \
  [Dev A: Full]  [Dev B: Full]  [Dev C: Full]
```

#### Comparison Table

| Feature | Local VCS | Centralized VCS | Distributed VCS |
| :--- | :--- | :--- | :--- |
| **Where history is stored** | Your computer only | One central server | Every developer's computer + usually a shared server |
| **Offline work** | Yes | No / very limited | Yes (commit, log, diff offline) |
| **Speed** | Fast | Slower (uses network) | Very fast (works locally) |
| **Risk of data loss** | High (laptop dies = history gone) | High if server fails without backup | Very low (every laptop is a backup) |
| **Examples** | RCS | SVN, CVS, Perforce | Git, Mercurial |

### Why
- Local VCS cannot share work easily and loses everything if your laptop breaks.
- Centralized VCS has a **single point of failure** — if the central server goes down, nobody can save versions.
- Distributed VCS solves both: fast, offline-friendly, and safe backups on every computer.

### Where it is used
- **Local:** Rarely used directly today.
- **Centralized (SVN, Perforce):** Some older companies and big game studios (for large art files).
- **Distributed (Git, Mercurial):** Almost all modern software, web, cloud, and DevOps teams.

### How
1. Solo or normal software team? Pick **Distributed (Git)**.
2. Huge binary game files needing strict file locking? Some studios pick **Centralized (Perforce)**.

### Real-life example
- **Shared recipe:**
  - *Local:* One notebook in Grandma's kitchen. If it gets wet, all recipes are gone.
  - *Centralized:* One master binder at the library. If the library closes, nobody can add updates.
  - *Distributed:* Every cousin has a full copy at home and syncs updates later.
- **Software team:** On a flight with no Wi-Fi, Git lets developers save commits and view history offline. With SVN, they would be stuck until landing.

### Commands
No commands yet. You will install Git in **Topic 5**.

### Common mistakes and fixes
- **Mistake:** Thinking Git has no central place to share. **Fix:** Teams still pick one shared server (like GitHub) as the official copy.
- **Mistake:** Mixing up "Distributed VCS" and "Git". **Fix:** DVCS is the *type*; Git is a *tool* of that type.

### Questions and Answers

**Basic**
1. **Q: Name the three types of VCS.**
   **A:** Local, Centralized, and Distributed.
2. **Q: Give examples of Centralized and Distributed VCS.**
   **A:** Centralized: SVN, CVS, Perforce. Distributed: Git, Mercurial.
3. **Q: Which type of VCS is Git?**
   **A:** Distributed VCS (DVCS).

**Intermediate**
4. **Q: What is a "single point of failure" in a Centralized VCS?**
   **A:** All history sits on one server. If it crashes, everyone stops working and data can be lost.
5. **Q: Why is Git faster than SVN for daily tasks?**
   **A:** Git runs commits, logs, and diffs on your local disk instead of over the internet.
6. **Q: Can you commit offline in Git? What about SVN?**
   **A:** Yes in Git. Usually no in SVN because it needs the central server.

**Advanced**
7. **Q: Scenario: Your team's GitHub server crashes completely. Is the history lost?**
   **A:** No, as long as one developer has an up-to-date local copy with full history.
8. **Q: Scenario: Why do some game studios still choose Perforce over Git?**
   **A:** Perforce handles massive binary assets (textures, 3D models) and file locking more easily than copying huge histories to every laptop.
9. **Q: Scenario: If everyone has a full copy in Git, which copy is "official"?**
   **A:** Teams agree to treat one shared remote repo (on GitHub, GitLab, or Bitbucket) as the official source of truth.

---

## 3. What is Git?

### Definition
**Git** is a free, open-source **Distributed Version Control System**.
It was created in **2005 by Linus Torvalds** to track the Linux kernel code.

### What
**Short history:** In 2005, Linux lost free access to its old VCS (BitKeeper). Linus Torvalds built Git to be fast, simple, distributed, safe from corruption, and great at parallel work (**branches**).

**Main features:**
- **Distributed:** Full history on your laptop.
- **Fast:** Most commands finish in milliseconds.
- **Safe:** Every commit gets a unique fingerprint (**hash**, like `9d76ed6`) to detect corruption.
- **Branching:** Try new ideas without breaking main code.
- **Staging area:** Pick exactly which changes to save next.
- **Free & cross-platform:** Works on Windows, Linux, and macOS.

#### Git vs GitHub vs GitLab vs Bitbucket

| Feature | Git | GitHub | GitLab | Bitbucket |
| :--- | :--- | :--- | :--- | :--- |
| **What it is** | VCS tool on your PC | Cloud hosting website | Cloud/self-hosted DevOps platform | Cloud/self-hosted hosting website |
| **Owner** | Open-source | Microsoft | GitLab Inc. | Atlassian |
| **Needs internet?** | No | Yes | Yes | Yes |
| **Best known for** | Local tracking & commits | Open source & GitHub Actions | Built-in CI/CD & self-hosting | Jira & Confluence integration |

> **Easy trick:** **Git** is your **camera** (takes photos locally). **GitHub / GitLab / Bitbucket** are **photo-sharing websites**.

### Why
Without Git, large teams cannot easily combine work from many people, experiment safely, or protect history from accidental corruption.

### Where it is used
Software engineering, DevOps/Cloud, QA automation, data science, open-source projects, and student portfolios.

### How
1. Install Git (Topic 5).
2. Configure your name and email (Topic 6).
3. Start a repo (Topic 7).
4. Use daily commands to track and save changes (Topic 8).
5. Later (Day 2), share your repo online on GitHub, GitLab, or Bitbucket.

### Real-life example
- **Game save points:** Git is the save system on your console (works offline). GitHub is uploading your save to the cloud so friends can see it.
- **Software team:** Aarav commits `index.html` locally with Git, then uploads it to GitHub/GitLab/Bitbucket so teammates can review it.

### Commands
No commands yet. You will install Git in **Topic 5**.

### Common mistakes and fixes
- **Mistake:** Saying "I pushed to Git" instead of "GitHub". **Fix:** Commit with **Git**; push to **GitHub / GitLab / Bitbucket**.
- **Mistake:** Thinking you need a GitHub account to learn Git. **Fix:** Day 1 works 100% locally with no account or internet.

### Questions and Answers

**Basic**
1. **Q: Who created Git and when?**
   **A:** Linus Torvalds in 2005.
2. **Q: Is Git the same as GitHub?**
   **A:** No. Git is the tool on your computer; GitHub is a website that hosts Git repos.
3. **Q: Is Git free?**
   **A:** Yes, free and open-source.

**Intermediate**
4. **Q: Why was Git created?**
   **A:** Linux needed a free, fast, distributed replacement after losing free access to BitKeeper in 2005.
5. **Q: Name two alternatives to GitHub.**
   **A:** GitLab and Bitbucket.
6. **Q: How does Git detect corrupted history?**
   **A:** It assigns every object a unique hash (checksum). Any accidental change breaks the hash match.

**Advanced**
7. **Q: Scenario: A company bans public GitHub.com. Can it still use Git?**
   **A:** Yes — locally, on a private server, or with self-hosted GitLab / GitHub Enterprise / Bitbucket Data Center.
8. **Q: Scenario: A student signs up on GitHub.com, runs `git --version`, and gets an error. Why?**
   **A:** Signing up on the website does not install Git on the laptop. They must install Git locally first.
9. **Q: Scenario: A team already uses Jira. Which hosting platform integrates most naturally?**
   **A:** Bitbucket, because both are made by Atlassian (though GitHub and GitLab also integrate with Jira).

---

## 4. How Git Works: The Three Areas

### Definition
Git uses **three local areas**: **Working Directory**, **Staging Area (Index)**, and **Local Repository**.
Changes move step by step from your editable files → staging area → saved history.

### What

```text
+-------------------+   git add    +----------------+  git commit  +------------------+
| Working Directory | -----------> |  Staging Area  | -----------> | Local Repository |
| (editable files)  |              |    (Index)     |              |   (.git folder)  |
+-------------------+              +----------------+              +------------------+
                                                                            |
                                                          (Day 2 preview)   v
                                                                   [ Remote Repository ]
                                                                    (GitHub / GitLab)
```

1. **Working Directory:** Your normal folder (`my-first-project`) where you edit files.
2. **Staging Area (Index):** A waiting room (`.git/index`) holding *only* what goes into your next commit.
3. **Local Repository:** Permanent commit history inside the hidden `.git` folder.
*(Day 2 preview: A **Remote Repository** is a copy stored online on GitHub, GitLab, or Bitbucket.)*

#### The 4 File States

| State | Meaning | Example |
| :--- | :--- | :--- |
| **Untracked** | New file Git has never tracked yet | Brand-new `notes.txt` |
| **Modified** | Tracked file you edited, not staged yet | Edited `index.html` after commit |
| **Staged** | Marked with `git add`, ready for next commit | After `git add index.html` |
| **Committed** | Safely saved in Local Repository | After `git commit -m "..."` |

```text
New file --> Untracked --(git add)--> Staged --(git commit)--> Committed
                                        ^                          |
                                        +--(git add)-- Modified <--+ (edit file)
```

### Why
Without a Staging Area, you would be forced to commit everything at once — mixing finished fixes with half-done experiments.

### Where it is used
Every single Git workflow, solo or team, uses these three areas before every commit.

### How
1. Edit files in the **Working Directory**.
2. Stage the exact files you want with `git add` (**Staging Area**).
3. Save them permanently with `git commit` (**Local Repository**).

### Real-life example
- **Packing a moving box:** House = **Working Directory**. Open box = **Staging Area** (pack only kitchen cups). Sealed, labeled box = **Local Repository** (`git commit`).
- **Software team:** Aarav edits `index.html` (ready) and `style.css` (half-done). He stages and commits only `index.html` and finishes `style.css` later.

### Commands
See **Topic 8** for full examples of `git add` and `git commit`.

### Common mistakes and fixes
- **Mistake:** Thinking `Ctrl+S` commits files. **Fix:** `Ctrl+S` only saves in the Working Directory. Run `git add` then `git commit`.
- **Mistake:** Editing a file *after* `git add` and expecting the new edit to be committed. **Fix:** Run `git add` again to stage the newest version.

### Questions and Answers

**Basic**
1. **Q: Name Git's three local areas.**
   **A:** Working Directory, Staging Area (Index), and Local Repository.
2. **Q: Which command moves files to the Staging Area?**
   **A:** `git add`.
3. **Q: Which command moves staged changes into the Local Repository?**
   **A:** `git commit`.

**Intermediate**
4. **Q: Difference between `untracked` and `modified`?**
   **A:** Untracked = brand-new file never committed. Modified = tracked file edited since the last commit.
5. **Q: Why does Git have a Staging Area?**
   **A:** So you can group only related, finished edits into each commit.
6. **Q: What is another name for the Staging Area, and which file stores it?**
   **A:** The **Index**, stored in `.git/index`.

**Advanced**
7. **Q: Scenario: You edit `index.html`, run `git add index.html`, fix a typo in it, and immediately run `git commit -m "Update"`. Is the typo fix saved?**
   **A:** No. `git commit` saves only what was staged when you ran `git add`. Stage it again (`git add index.html`) and commit (or `--amend`).
8. **Q: Scenario: A file appears as both *staged* and *modified* in `git status`. How?**
   **A:** You ran `git add` (version A staged), then edited the file again without staging (version B in Working Directory).
9. **Q: Scenario: Where does a Remote Repository sit in this flow?**
   **A:** Outside your laptop (e.g., GitHub/GitLab). You commit locally first, then sync with `git push` / `git pull` (Day 2).

---

## 5. Install Git and Verify

### Definition
Install the Git program on your OS, then check its **version** and **file path** to confirm your terminal can find it.

### What
A **package manager** (`winget`, `apt`, `dnf`, `yum`) installs software from your terminal.
Two common Linux words:
- **`sudo`**: Runs a command as administrator ("SuperUser DO").
- **`-y`**: Automatically answers "yes" to install prompts. *(Use carefully on upgrades/removals.)*

### Why
Without Git installed and on your system `PATH`, running `git` fails with `not recognized` or `command not found`.

### Where it is used
- **Windows:** Student and office laptops.
- **Ubuntu:** Dev laptops, WSL, cloud servers.
- **Amazon Linux 2023 / 2:** AWS EC2 cloud servers.
- **RHEL 8+:** Enterprise and bank servers.

### How
1. Check if Git exists (`git --version`).
2. Update the package list (on Linux).
3. Install Git.
4. Verify (`git --version`).
5. Check the path (`where.exe git` on Windows, `which git` on Linux).

### Real-life example
- **School project:** Every student installs the same word processor before editing the group report.
- **Software team:** A DevOps fresher installs Git on a Windows laptop and verifies it on Ubuntu and AWS EC2 servers on Day 1.

### Commands

#### Windows

**Option A: Official Installer (`git-scm.com`)**
1. Download the 64-bit installer from **https://git-scm.com/download/win**.
2. Run it and keep defaults — pick **VS Code** or **Nano** as editor if you like, keep **"Git from the command line and also from 3rd-party software"**, and keep **Windows-style checkout / Unix-style commit** (`core.autocrlf=true`).
3. Close and reopen PowerShell.

**Option B: Install with `winget`**

```powershell
# 1. Check if Git exists
git --version

# 2. Install Git (winget refreshes its list automatically)
winget install --id Git.Git -e --source winget

# 3. Close and reopen PowerShell, then verify version and path
git --version
where.exe git
```
- Syntax: `winget install --id Git.Git -e --source winget` (`winget` = Windows package manager; `install` = install app; `--id` = exact package ID; `-e` = exact match; `--source` = catalog source).
- Meaning of `where.exe git`: Prints full path to `git.exe` (use `.exe` because plain `where` is a different command in PowerShell).

Sample output (`winget`):
```text
Found Git [Git.Git] Version 2.x.x
Successfully verified installer hash
Successfully installed
```
Verified output on Windows (Git 2.56.1.windows.1):
```text
git version 2.56.1.windows.1
C:\Program Files\Git\bin\git.exe
C:\Program Files\Git\cmd\git.exe
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `--id` | Installs exact package ID | `--id Git.Git` | Avoid installing the wrong app |
| `-e` | Exact match | `-e` | Always pair with `--id` |
| `--source` | Picks the catalog source | `--source winget` | Install from official `winget` source |

*(Warning: Only install trusted IDs like `Git.Git`.)*

*Common Windows errors & fixes:*
- **`'git' is not recognized`**: Close and reopen PowerShell. If still failing, rerun installer and select adding Git to `PATH`.
- **`'winget' is not recognized`**: Use Option A (installer from `git-scm.com`).

---

#### Amazon Linux 2023 (`dnf`) and Amazon Linux 2 (`yum`)

**Amazon Linux 2023 (`dnf`):**
```bash
git --version
sudo dnf update -y
sudo dnf install git -y
git --version
which git
```
**Amazon Linux 2 (`yum`):**
```bash
git --version
sudo yum update -y
sudo yum install git -y
git --version
which git
```
- Syntax: `sudo dnf install git -y` (or `yum` on AL2) — `sudo` = admin permission; `dnf`/`yum` = package manager; `install` = download & install; `git` = package; `-y` = auto-confirm. `which git` = prints binary path.

Sample output:
```text
Installed:
  git-2.x.x-1.amzn2023.x86_64
Complete!
git version 2.x.x
/usr/bin/git
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-y` | Auto-answers "yes" | `sudo dnf install git -y` | Non-interactive installs |

*(Warning: `sudo dnf update -y` / `sudo yum update -y` upgrades existing packages immediately without asking.)*

*Common Amazon Linux errors & fixes:*
- **Need superuser privileges**: You forgot `sudo`. Add `sudo` at the start.
- **Unable to find a match / network timeout**: Check EC2 internet access, then run `sudo dnf makecache` (AL2023) or `sudo yum clean all && sudo yum makecache` (AL2).

---

#### Ubuntu (`apt`)

```bash
git --version
sudo apt update
sudo apt install git -y
git --version
which git
```
- Syntax: `sudo apt update` refreshes the package list (does **not** upgrade apps). `sudo apt install git -y` installs Git.

Sample output:
```text
Setting up git (1:2.x.x-1ubuntu1) ...
git version 2.x.x
/usr/bin/git
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-y` | Auto-answers "yes" | `sudo apt install git -y` | Skip confirmation prompt |

*(Optional: For the newest upstream Git on Ubuntu, add `ppa:git-core/ppa` first.)*

*Common Ubuntu errors & fixes:*
- **`E: Unable to locate package git`**: Run `sudo apt update` first, then install again.
- **`Could not get lock /var/lib/dpkg/lock-frontend`**: Another updater is running. Wait 30–60 seconds and retry.

---

#### Red Hat Enterprise Linux 8 and Later (`dnf`)

```bash
git --version
sudo dnf check-update
sudo dnf install git -y
git --version
which git
```
- Syntax: `sudo dnf check-update` safely refreshes metadata and lists updates; `sudo dnf install git -y` installs Git from AppStream.

Sample output:
```text
Installed:
  git-2.x.x-1.el9.x86_64
Complete!
git version 2.x.x
/usr/bin/git
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-y` | Auto-answers "yes" | `sudo dnf install git -y` | Non-interactive install |

*Common RHEL errors & fixes:*
- **`This system is not registered with an entitlement server`**: Register with `sudo subscription-manager register` (or ask your admin).
- **`Unable to find a match: git`**: Check enabled repos with `sudo dnf repolist` and make sure AppStream is enabled.

### Common mistakes and fixes
- **Mistake:** Not restarting PowerShell after installing on Windows. **Fix:** Close and reopen the terminal.
- **Mistake:** Using `apt` on Amazon Linux/RHEL or `dnf` on Ubuntu. **Fix:** Ubuntu=`apt`, AL2023/RHEL 8+=`dnf`, AL2=`yum`.
- **Mistake:** Typing `where git` in PowerShell. **Fix:** Type `where.exe git`.

### Questions and Answers

**Basic**
1. **Q: Which command checks if Git is installed on any OS?**
   **A:** `git --version`.
2. **Q: What does `sudo` do?**
   **A:** Runs a command with administrator (root) permission on Linux.
3. **Q: What does `-y` do during install?**
   **A:** Auto-answers "yes" to confirmation prompts.

**Intermediate**
4. **Q: Match each OS to its package manager: Ubuntu, AL2023, AL2, RHEL 9.**
   **A:** Ubuntu=`apt`, AL2023=`dnf`, AL2=`yum`, RHEL 9=`dnf`.
5. **Q: Why run `sudo apt update` before installing on Ubuntu?**
   **A:** It downloads the latest package list so `apt` can find Git.
6. **Q: How do you check Git's path on Windows vs Linux?**
   **A:** Windows: `where.exe git`. Linux: `which git`.

**Advanced**
7. **Q: Scenario: You installed Git on Windows, ran `git --version` in the same old PowerShell window, and it failed. Why?**
   **A:** Old windows don't reload `PATH`. Open a new PowerShell window and try again.
8. **Q: Scenario: RHEL 9 says "not registered with an entitlement server." What now?**
   **A:** Register with `sudo subscription-manager register` (or configure your company mirror), then install Git.
9. **Q: Scenario: On AL2, why check `git --version` before running `git init -b main`?**
   **A:** Older AL2 repos can install Git below **2.28.0**, where `-b` does not exist yet.

---
## 6. First-Time Git Configuration

### Definition
**Git configuration** sets your name, email, and preferred defaults once after installing Git.
Settings work at three levels: **system**, **global**, and **local**.

### What
**Key settings:**
- **`user.name` / `user.email`**: Your identity saved on every commit.
- **`init.defaultBranch`**: First branch name for new repos (commonly `main`; requires **Git 2.28.0+**).
- **`core.editor`**: Editor Git opens for commit messages (`code --wait` on Windows with VS Code, or `nano` on Linux).
- **`core.autocrlf`**: Handles Windows (`CRLF`) vs Linux (`LF`) line endings:
  - **Windows:** `true`
  - **Linux:** `input`
- **Aliases:** Short nicknames for long commands (example: `git st` → `git status`).

#### Config Levels (Most Specific Wins!)

| Level | Flag | Affects | File Location | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **Local** | `--local` | One repo only | `<repo>/.git/config` | **1st (wins!)** |
| **Global** | `--global` | All your repos | Linux: `~/.gitconfig` \| Win: `C:\Users\<Name>\.gitconfig` | 2nd |
| **System** | `--system` | All users on PC | Linux: `/etc/gitconfig` \| Win: `C:\Program Files\Git\etc\gitconfig` | 3rd |

### Why
Without config:
- Your first commit fails (`Author identity unknown`).
- Git may open Vim (hard for beginners to exit).
- Mixed line endings make `git diff` look messy across Windows and Linux.

### Where it is used
- Once per new laptop (`--global`).
- Per repo when using a separate work email (`--local`).
- Shared servers configured by admins (`--system`).

### How
1. Set `user.name` and `user.email`.
2. Set `init.defaultBranch`, `core.editor`, and `core.autocrlf`.
3. Optionally add a shortcut alias.
4. Check everything with `git config --list --show-origin`.

### Real-life example
- **School project:** You write your name on every assignment so the teacher knows it's yours (`--global`). For one club project, you write your club email (`--local` overrides `--global`).
- **Software team:** Aarav keeps his personal email globally and sets his company email with `--local` inside the work repo.

### Commands

- **Syntax:** `git config [--system|--global|--local] <key> "<value>"`
- **Meaning:** `git config` = read/write settings; `--global` = your user file; `<key>` = setting name; `"<value>"` = value (use quotes if it has spaces).

```bash
# Set global defaults (use "code --wait" + true on Windows; "nano" + input on Linux)
git config --global user.name "Aarav Sharma"
git config --global user.email "aarav.sharma@example.com"
git config --global init.defaultBranch main
git config --global core.editor "nano"
git config --global core.autocrlf input
git config --global alias.st status

# View all settings + which file each came from
git config --list --show-origin

# Read one setting
git config --get user.name

# Remove a setting
git config --global --unset alias.st

# Open official config manual (press 'q' to quit on Linux)
git help config
```

Verified output on Windows (`git config --list --show-origin --local` and `git config --get user.name`):
```text
file:.git/config	core.repositoryformatversion=0
file:.git/config	core.filemode=false
file:.git/config	core.bare=false
file:.git/config	core.logallrefupdates=true
file:.git/config	core.symlinks=false
file:.git/config	core.ignorecase=true
file:.git/config	user.name=Aarav Sharma
file:.git/config	user.email=aarav.sharma@example.com

Aarav Sharma
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `--system` | Machine-wide settings | `git config --system --list` | Admin setup for all users |
| `--global` | Your user settings | `git config --global user.name "Aarav"` | First-time personal setup |
| `--local` | Current repo only | `git config --local user.email "a@work.com"` | Project-specific override |
| `--list` | Show all settings | `git config --list` | Inspect current config |
| `--show-origin` | Show source file path | `git config --list --show-origin` | Find which level overrides a value |
| `--get` | Print one setting | `git config --get user.name` | Quick single-value check |
| `--unset` | Delete a setting | `git config --global --unset alias.st` | Remove a typo or unused alias |

*(Warning: `--unset` immediately removes the key from the chosen config file — check `--local` vs `--global` first.)*

### Common mistakes and fixes
- **Mistake:** No quotes around a name with spaces. **Fix:** Write `"Aarav Sharma"`.
- **Mistake:** Running `--local` outside a Git repo. **Fix:** `cd` into a repo first, or use `--global`.
- **Mistake:** Stuck inside Vim. **Fix:** Press `Esc`, type `:q!`, hit `Enter`. Then set `core.editor` to `nano` or `code --wait`.

### Questions and Answers

**Basic**
1. **Q: Which two settings are required before your first commit?**
   **A:** `user.name` and `user.email`.
2. **Q: What is a Git alias?**
   **A:** A short custom command, like `git st` for `git status`.
3. **Q: How do you list all Git settings?**
   **A:** `git config --list` (add `--show-origin` to see file paths).

**Intermediate**
4. **Q: Which config level wins if all three set `user.email`?**
   **A:** `--local` wins, then `--global`, then `--system`.
5. **Q: What value should `core.autocrlf` have on Windows vs Linux?**
   **A:** `true` on Windows, `input` on Linux.
6. **Q: What minimum Git version supports `init.defaultBranch`?**
   **A:** Git **2.28.0** or later.

**Advanced**
7. **Q: Scenario: Your commits in one repo show an old email even though you updated `--global`. Fix?**
   **A:** Run `git config --list --show-origin` to spot the override in `.git/config`, then run `git config --local --unset user.email` (or update it locally).
8. **Q: Scenario: You set `core.editor "code --wait"` on a Linux server without VS Code. What happens?**
   **A:** Committing without `-m` fails to launch `code`. Fix with `git config --global core.editor "nano"`.
9. **Q: Scenario: You accidentally set `usr.name` (typo). How do you clean it up?**
   **A:** Remove it with `git config --global --unset usr.name`, then set `user.name`.

---

## 7. Start a Repository

### Definition
Use **`git init`** to start a brand-new Git repository inside a local folder.
It creates a hidden **`.git` folder** that stores all project history and settings.

### What
**Inside the `.git` folder:**
```text
.git/
├── HEAD      # Current branch pointer (e.g. refs/heads/main)
├── config    # Local repo settings (--local)
├── objects/  # All saved files and commits
├── refs/     # Branch and tag pointers
├── hooks/    # Optional automation scripts
└── info/     # Local repo metadata
```
*(After your first `git add`, `.git/index` appears — that is the Staging Area!)*

> **WARNING: Never delete `.git/`.** Your files stay on disk, **but all commit history and branches are permanently lost.**

### Why
Without `git init`, Git does not track your folder and prints: `fatal: not a git repository (or any of the parent directories): .git`.

### Where it is used
- Starting a new personal, college, or practice project (`my-first-project`).
- Turning an existing folder on your computer into a Git-tracked project.

### How
1. Create a folder (`mkdir my-first-project`).
2. Move into it (`cd my-first-project`).
3. Run `git init -b main` (or `git init` on Git older than 2.28).
4. Confirm `.git` was created (`ls -la` on Linux/Git Bash, or `Get-ChildItem -Force` on PowerShell).

### Real-life example
- **School project:** You take a fresh empty binder, label it `my-first-project`, and put a divider inside to hold all future drafts (`git init`).
- **Software team:** A developer starts a new microservice folder locally, initializes Git with `git init -b main`, and begins committing the first files.

### Commands

#### `git init`
- **Syntax:** `git init [-b <branch-name>]`
- **Meaning:** `git` = Git program; `init` = creates a new `.git` repo in the current folder; `-b main` = names the first branch `main` (**requires Git 2.28.0+**).

```bash
mkdir my-first-project
cd my-first-project
git init -b main
```
Verified output on Windows (Git 2.56.1.windows.1):
```text
Initialized empty Git repository in .../my-first-project/.git/
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-b <name>` | Sets initial branch name (**Git 2.28+**) | `git init -b main` | New repo starting on `main` |
| `--bare` | Repo without working files | `git init --bare` | Shared central server repo |

*(Note: Running `git init` in an already-initialized repo is safe and does not erase history.)*

### Common mistakes and fixes
- **Mistake:** Running `git init` in your Home folder or Desktop. **Fix:** Always `cd` into `my-first-project` first.
- **Mistake:** Deleting the hidden `.git` folder to "clean up." **Fix:** Never delete `.git/` — it holds your entire project history.
- **Mistake:** Using `git init -b main` on Git older than 2.28. **Fix:** Check `git --version`; if older than 2.28, run `git init` without `-b`.

### Questions and Answers

**Basic**
1. **Q: Which command creates a new Git repository?**
   **A:** `git init` (or `git init -b main` on Git 2.28+).
2. **Q: Which hidden folder does `git init` create?**
   **A:** The `.git` folder.
3. **Q: Can you run `git status` before running `git init`?**
   **A:** No — Git shows `fatal: not a git repository`.

**Intermediate**
4. **Q: What happens if you delete the `.git` folder?**
   **A:** Working files stay, **but all history, branches, and local config are lost forever.**
5. **Q: Minimum Git version for `git init -b main`?**
   **A:** Git **2.28.0** (on older Git, run `git init` without `-b`).
6. **Q: Name three items inside `.git/` and what they store.**
   **A:** `HEAD` (current branch), `objects/` (saved files & commits), and `config` (local settings).

**Advanced**
7. **Q: Scenario: You accidentally ran `git init` in your Home folder (`~`). Why is that risky?**
   **A:** Git starts treating every folder on your computer as part of one giant repo. Confirm with `pwd` and carefully remove only that mistaken `.git` folder.
8. **Q: Scenario: Is running `git init` inside an existing project safe?**
   **A:** Yes — it only reinitializes missing defaults and does not delete existing commits or files.
9. **Q: Scenario: Why shouldn't you run `git init` inside a subfolder of another Git repo?**
   **A:** Nested `.git` folders confuse the outer repo and break normal file tracking.

---

## 8. Basic Daily Commands (status, add, commit, log, diff)

### Definition
These five commands are your daily Git workflow:
**`status`** (check), **`diff`** (compare), **`add`** (stage), **`commit`** (save), and **`log`** (history).

### What
- `git status`: What changed?
- `git add`: Put selected changes in the Staging Area.
- `git commit`: Save staged changes permanently.
- `git log`: View past commits.
- `git diff`: Read exact line changes.

### Why
Without these checks, you can accidentally commit wrong files, miss edits, or fill history with useless messages like `"fix"`.

### Where it is used
Used dozens of times every day by developers, DevOps engineers, testers, and writers.

### How
1. `git status` → see changed files.
2. `git diff` → review edits.
3. `git add <file>` → stage what you want.
4. `git diff --staged` → double-check staged edits.
5. `git commit -m "Clear message"` → save snapshot.
6. `git log --oneline` → confirm history.

### Real-life example
- **School project:** Check desk (`status`) → read edits (`diff`) → pack final pages (`add`) → staple with a clear title (`commit`) → check list of past packets (`log`).
- **Software team:** Aarav checks `git diff` on `index.html`, stages it, and commits `"Add homepage heading and Day 1 intro"`.

### Commands

#### 1. `git status`
- **Syntax:** `git status [-s] [-b]`
- **Meaning:** Shows branch name and file states (safe, read-only).

```bash
git status
git status -s -b
```
Sample output (`git status -s -b`):
```text
## main
 M index.html
?? notes.txt
```

**Short codes (`XY file` — left column = Staging Area, right column = Working Directory):**
- `??` Untracked | `A ` New file staged | `M ` Modified & staged | ` M` Modified, not staged | `MM` Staged AND edited again | `D `/` D` Deleted (staged/unstaged) | `## main` Branch name

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-s` | Short compact output | `git status -s` | Quick glance |
| `-b` | Show branch name in short mode | `git status -s -b` | Best fast status check |

---

#### 2. `git add`
- **Syntax:** `git add <file | . | -A | -u | -p>`
- **Meaning:** Moves changes from Working Directory to Staging Area.

```bash
git add index.html                  # One file
git add index.html notes.txt        # Several files
git add .                           # Current folder & subfolders
git add -A                          # Whole repo (new, modified, deleted)
git add -u                          # Tracked files ONLY (no new files)
git add -p                          # Choose chunks interactively (y/n/s/q)
```
Sample output (`git add index.html`, then `git status -s -b`):
```text
## No commits yet on main
A  index.html
?? notes.txt
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `.` | New/modified/deleted in current folder | `git add .` | Stage everything in this folder |
| `-A` | New/modified/deleted in **whole repo** | `git add -A` | Stage entire repo from anywhere |
| `-u` | Modified/deleted **tracked** files only | `git add -u` | Skip new untracked scratch files |
| `-p` | Interactive chunk-by-chunk staging | `git add -p` | Split two edits in one file into separate commits |

*(Warning: Always check `git status` before `git add .` or `-A` so you don't accidentally stage unwanted or private files.)*

---

#### 3. `git commit`
- **Syntax:** `git commit [-m "msg"] [-a] [-am "msg"] [--amend] [-v]`
- **Meaning:** Saves staged changes permanently into `.git` history.

```bash
git commit -m "Add homepage heading and Day 1 intro"
git commit -a                              # Tracked edits only; opens editor
git commit -am "Update intro line"         # Tracked edits only + inline message
git commit -v                              # Opens editor showing full diff
git commit --amend -m "Corrected message"  # Replaces latest UNPUSHED commit
```
Verified output on Windows (first commit / root commit):
```text
[main (root-commit) 686d2a8] Add homepage heading and Day 1 intro
 1 file changed, 2 insertions(+)
 create mode 100644 index.html
```

**Two important rules:**
1. **`-a` / `-am` does NOT include new untracked files** — always run `git add` for new files first.
2. **Never `--amend` a commit you already pushed** to a shared branch — it replaces the commit hash and rewrites shared history!

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-m "msg"` | Inline commit message | `git commit -m "Add style.css"` | Short clear messages |
| `-a` | Auto-stage **tracked** changes only | `git commit -a` | Quick commit of existing files |
| `-am "msg"` | Combine `-a` and `-m` | `git commit -am "Fix typo"` | Fast tracked-only commit |
| `--amend` | Replace latest commit (**changes hash!**) | `git commit --amend -m "Fix msg"` | Fix latest **unpushed** commit |
| `-v` | Show staged diff inside commit editor | `git commit -v` | Writing careful messages |

---

#### 4. `git log`
- **Syntax:** `git log [--oneline] [--graph] [--all] [-n <num>] [-p] [--stat] [--author="..."] [--since="..."] [--grep="..."]`
- **Meaning:** Shows commit history, newest first (safe, read-only; press `q` to quit pager).

```bash
git log --oneline --graph --all
git log --stat -n 2
git log -p -n 1
git log --author="Aarav" --oneline
git log --since="yesterday" --oneline
git log --grep="style" --oneline
```
Sample output (`git log --oneline --graph --all`):
```text
* 9d76ed6 Add basic page styling in style.css
* 57e8a8e Add project notes and practice line
* 686d2a8 Add homepage heading and Day 1 intro
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `--oneline` | One short line per commit | `git log --oneline` | Quick overview |
| `--graph` | ASCII branch lines | `git log --graph --oneline` | Visualize branches |
| `--all` | Show all branches | `git log --all --oneline` | Full repo picture |
| `-n <num>` | Last `<num>` commits | `git log -n 5` | Limit long output |
| `-p` | Show full line diff | `git log -p -n 1` | Read exact changes |
| `--stat` | File + line-count summary | `git log --stat -n 2` | See touched files |
| `--author` | Filter by author | `--author="Aarav"` | Find one person's work |
| `--since` | Filter by date | `--since="yesterday"` | Recent activity |
| `--grep` | Search commit message | `--grep="style"` | Find commit by keyword |

---

#### 5. `git diff`
- **Syntax:** `git diff [--staged] [HEAD] [<c1> <c2>] [--stat] [--name-only]`
- **Meaning:** Shows exact line changes (safe, read-only).

```bash
git diff                           # Unstaged (Working Dir vs Staging)
git diff --staged                  # Staged (Staging vs Last Commit)
git diff HEAD                      # All uncommitted changes
git diff 686d2a8 57e8a8e           # Between two commits
git diff 686d2a8 57e8a8e --stat    # Summary counts only
git diff HEAD~2 HEAD --name-only   # Changed file names only
```
Verified output on Windows (plain `git diff`):
```text
diff --git a/index.html b/index.html
index 6545ff1..33da296 100644
--- a/index.html
+++ b/index.html
@@ -1,2 +1,3 @@
 <h1>Welcome to My First Project</h1>
 <p>Learning Git Day 1.</p>
+<p>Practicing git add and git commit.</p>
```

**How to read it:**
- `-` = removed line | `+` = added line | space = unchanged context
- `@@ -1,2 +1,3 @@` = old file starts at line 1 (2 lines shown); new file starts at line 1 (3 lines shown).

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| *(none)* | Working Dir vs Staging | `git diff` | Check unstaged edits |
| `--staged` | Staging vs Last Commit | `git diff --staged` | Check what next commit saves |
| `HEAD` | Working Dir vs Last Commit | `git diff HEAD` | All uncommitted edits |
| `<c1> <c2>` | Compare two commits | `git diff 686d2a8 57e8a8e` | Compare old versions |
| `--stat` | Summary counts only | `git diff --staged --stat` | Quick change size |
| `--name-only` | File names only | `git diff HEAD~2 HEAD --name-only` | List touched files |

---

#### How to Write a Good Commit Message
Keep it **under ~50 characters**, start with an **action verb** (*Add, Fix, Update, Remove*), and explain *what* changed.

| Bad ❌ | Good ✅ |
| :--- | :--- |
| `update` | `Update Day 1 intro in index.html` |
| `fix` | `Fix closing tag in index.html` |
| `done` | `Add basic page styling in style.css` |
| `final stuff` | `Add project notes in notes.txt` |

### Common mistakes and fixes
- **Mistake:** `git commit -am "msg"` misses a new file. **Fix:** Run `git add <new-file>` first.
- **Mistake:** `git diff` looks empty right after `git add`. **Fix:** Run `git diff --staged`.
- **Mistake:** Amending a pushed commit. **Fix:** Only use `--amend` on unpushed local commits.

### Questions and Answers

**Basic**
1. **Q: Which command shows untracked, modified, and staged files?**
   **A:** `git status` (or `git status -s -b`).
2. **Q: Difference between `git diff` and `git diff --staged`?**
   **A:** `git diff` shows unstaged edits; `git diff --staged` shows staged edits waiting to commit.
3. **Q: Which flag makes `git log` show one line per commit?**
   **A:** `--oneline`.

**Intermediate**
4. **Q: Does `git commit -am` include untracked files?**
   **A:** No — only already-tracked files.
5. **Q: In `git status -s`, what do `??`, ` M`, `M `, and `MM` mean?**
   **A:** `??` untracked, ` M` modified (unstaged), `M ` modified (staged), `MM` staged then edited again.
6. **Q: What does `@@ -1,2 +1,3 @@` mean?**
   **A:** Old version: starts at line 1 (2 lines). New version: starts at line 1 (3 lines).

**Advanced**
7. **Q: Scenario: You staged the wrong file (`notes.txt`). What do you do?**
   **A:** Run `git restore --staged notes.txt` (keeps the file on disk; older Git < 2.23: `git reset HEAD notes.txt`).
8. **Q: Scenario: You made a typo in your last *unpushed* commit message. Fix?**
   **A:** Run `git commit --amend -m "Correct message"`.
9. **Q: Scenario: Find commits since yesterday with `style` in the message and see touched files.**
   **A:** `git log --since="yesterday" --grep="style" --oneline --stat`.

---

## Hands-On Lab: `my-first-project`

Do these steps in order to build a real repo with **3 commits**:

1. **Check Git:**
   ```bash
   git --version
   which git    # Windows PowerShell: where.exe git
   ```
   *See:* Your Git version and path.

2. **Configure Git (if not done yet):**
   ```bash
   git config --global user.name "Aarav Sharma"
   git config --global user.email "aarav.sharma@example.com"
   git config --global init.defaultBranch main
   git config --global core.autocrlf input   # Windows: true
   ```

3. **Create folder & initialize:**
   ```bash
   mkdir my-first-project
   cd my-first-project
   git init -b main
   git status
   ```
   *See:* `Initialized empty Git repository...` and `On branch main / No commits yet`.

4. **Create 2 files:**
   - `index.html`: `<h1>Welcome to My First Project</h1>` and `<p>Learning Git Day 1.</p>`
   - `notes.txt`: `Day 1: Installed and configured Git.`

   Run `git status -s -b` → see `??` beside both files.

5. **Commit 1 (`index.html` only):**
   ```bash
   git add index.html
   git commit -m "Add homepage heading and Day 1 intro"
   ```
   *See:* `[main (root-commit) ...] Add homepage heading and Day 1 intro`.

6. **Edit `index.html`, inspect, and Commit 2:**
   Add `<p>Practicing git add and git commit.</p>` to `index.html`, then:
   ```bash
   git diff
   git add index.html notes.txt
   git diff --staged --stat
   git commit -m "Add project notes and practice line"
   ```
   *See:* `+` line in `git diff`, `2 files changed, 2 insertions(+)` in commit output.

7. **Create `style.css` and Commit 3:**
   Put `body { font-family: Arial, sans-serif; margin: 20px; }` in `style.css`, then:
   ```bash
   git add style.css
   git commit -m "Add basic page styling in style.css"
   ```

8. **View history:**
   ```bash
   git log --oneline --graph --all
   ```
   *See:* All 3 commits listed newest-first!

---

## Cheat Sheet

| Command | What it does |
| :--- | :--- |
| `git --version` | Check installed Git version |
| `where.exe git` / `which git` | Show Git path (Windows / Linux) |
| `sudo apt update && sudo apt install git -y` | Install Git on Ubuntu |
| `sudo dnf install git -y` | Install Git on AL2023 / RHEL 8+ |
| `sudo yum install git -y` | Install Git on AL2 |
| `winget install --id Git.Git -e --source winget` | Install Git on Windows |
| `git config --global user.name "Name"` | Set global name |
| `git config --global user.email "email"` | Set global email |
| `git config --global init.defaultBranch main` | Default branch `main` (Git 2.28+) |
| `git config --global core.editor "nano"` | Set editor (`code --wait` for VS Code) |
| `git config --global core.autocrlf true` / `input` | Line endings (Windows / Linux) |
| `git config --global alias.st status` | Add shortcut `git st` |
| `git config --list --show-origin` | List all settings + source files |
| `git config --get <key>` | Print one setting |
| `git config --global --unset <key>` | Delete a global setting |
| `git help config` | Open config manual |
| `git init` / `git init -b main` | Start a new repo (branch `main` needs 2.28+) |
| `git status` / `git status -s -b` | Check repo status / compact with branch |
| `git add <file>` / `.` / `-A` / `-u` / `-p` | Stage changes (single / folder / all / tracked / interactive) |
| `git commit -m "msg"` | Save staged changes |
| `git commit -am "msg"` | Auto-stage tracked edits + commit (no new files!) |
| `git commit -v` | Commit editor showing full diff |
| `git commit --amend -m "msg"` | Replace latest **unpushed** commit |
| `git log --oneline --graph --all` | Compact visual branch history |
| `git log -n 5` / `-p` / `--stat` | Limit / patch / summary |
| `git log --author / --since / --grep` | Filter commits |
| `git diff` / `--staged` / `HEAD` / `<c1> <c2>` | Compare unstaged / staged / all / two commits |
| `git diff --stat` / `--name-only` | Diff summary / file names only |
| `git restore --staged <file>` | Unstage a file safely |

---

## Glossary

- **Alias:** Shortcut for a long Git command.
- **Branch:** Parallel line of work in a repo (default is often `main`).
- **Commit:** Permanently saved snapshot of staged changes.
- **CRLF / LF:** Windows (`\r\n`) vs Linux (`\n`) line endings.
- **Diff:** Line-by-line comparison between two file versions.
- **DVCS:** Distributed VCS — every laptop keeps full history (e.g., Git).
- **`.git` folder:** Hidden folder storing all history, branches, config, and index.
- **Hash:** Unique ID (like `9d76ed6`) for each commit.
- **`HEAD`:** Pointer to the current branch/latest commit.
- **Index:** Another name for the Staging Area (`.git/index`).
- **Local Repository:** Saved history inside `.git` on your laptop.
- **Package Manager:** Tool to install software (`winget`, `apt`, `dnf`, `yum`).
- **PATH:** List of folders your terminal searches for commands.
- **Remote Repository:** Repo copy hosted online (GitHub, GitLab, Bitbucket).
- **Repository (Repo):** Folder tracked by Git.
- **Root Commit:** Very first commit in a repo.
- **Staging Area:** Waiting area holding changes chosen via `git add`.
- **`sudo`:** Linux command to run as admin.
- **Untracked:** New file Git has not tracked yet.
- **VCS:** Software that tracks file changes over time.
- **Working Directory:** Your normal visible project folder.

---

## Practice Tasks

Create a new folder `day1-practice` and try these 10 tasks (easy → hard):

1. *(Easy)* Check `git --version` and Git's install path (`where.exe git` or `which git`).
2. *(Easy)* List all your Git settings with `--show-origin`.
3. *(Easy)* Create `day1-practice` and run `git init -b main`.
4. *(Easy)* Add `about.txt` and `todo.txt`, then run `git status -s -b`.
5. *(Medium)* Stage and commit **only** `about.txt` with a short action-verb message.
6. *(Medium)* Stage and commit `todo.txt`, then run `git log --stat` to see what each commit touched.
7. *(Medium)* Edit `about.txt`, compare with `git diff`, stage it, then compare with `git diff --staged`.
8. *(Hard)* Add two edits to `about.txt` and use `git add -p` to commit only the first edit.
9. *(Hard)* Set `--local user.email "practice@example.com"` and compare `git config --get user.email` inside vs outside `day1-practice`.
10. *(Hard)* Make a commit with a typo in its message, fix it with `git commit --amend`, and inspect with `git log --oneline --graph --stat`.

---

## What's Next: Day 2

- **Branching & Merging:** `git branch`, `git switch`, `git merge`
- **Undoing Mistakes:** `git restore`, `git revert`, `git reset`
- **Remote Repos (GitHub/GitLab/Bitbucket):** `git remote`, `git push`, `git pull`, `git fetch`
- **Merge Conflicts:** How to fix overlapping edits calmly
