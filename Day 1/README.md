# 🐙 Day 1: Git Basics — Beginner to Practical Trainer Notes

A simple, clear, step-by-step guide to Git for students and freshers. No prior Git experience needed.

> **Practice project used throughout:** `my-first-project` (`index.html`, `notes.txt`, `style.css`)
>
> **Note on outputs:** Windows outputs (`git --version`, `where.exe git`, `git init -b main`, `git status`, `git add`, `git commit`, `git diff`, `git log`, `git config`) were verified with **Git 2.56.1.windows.1**. Linux commands follow official install docs; Linux and edited illustrative outputs are labelled as **Sample output**.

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
- [What's Next: Preview of Day 2](#whats-next-preview-of-day-2)

---

## 1. What is a Version Control System (VCS)?

### Definition
A **Version Control System (VCS)** is a tool that records changes made to files over time.
It helps you see **what** changed, **who** changed it, **when** it changed, and **why**.
You can compare versions and restore an earlier working version anytime.

### What
- A **repository (repo)** is a project folder tracked by a VCS.
- A **version (snapshot)** is one saved checkpoint of your files.
- Instead of `index_final.html`, `index_final2.html`, and `index_NEW.html`, you keep **one clean file** (`index.html`), and the VCS remembers every past version.

### Why
Without a VCS, you can lose work, overwrite teammates' edits, or forget what broke yesterday.

With a VCS, you get:
1. **History:** Keep a permanent record of every change.
2. **Rollback:** Return to an earlier working version quickly.
3. **Team collaboration:** Multiple people can work on the same project safely.
4. **Accountability:** See who changed a line and when.
5. **Branching:** Build a new feature without breaking working code.
6. **Code review:** Review changes before combining them with the main project.

### Where it is used
- **Software developers:** Websites, mobile apps, and backend code.
- **DevOps and Cloud engineers:** Scripts, server configs, and automation files.
- **QA / Test engineers:** Automated test scripts.
- **Writers and students:** Documentation, study notes, and college projects.

### How
1. Create a project folder (`my-first-project`).
2. Start tracking it with a VCS.
3. Edit your files (`index.html`).
4. Save a version with a short note explaining the change.
5. Repeat — and inspect or restore older versions whenever needed.

### Real-life example
- **School project:** You and three friends edit a report by email. Someone accidentally deletes Chapter 3 and saves over the file. With a VCS, everyone works on one file and can restore Chapter 3 in seconds.
- **Everyday analogy:** Think of Google Docs version history, built specifically for code and project folders.
- **Software team:** You build `my-first-project`. Today you add a homepage heading in `index.html`. Tomorrow you change its layout and break it. With a VCS, you compare the two versions and restore yesterday's working line.

### Commands
No terminal commands are needed for this concept topic. You will install Git in **Topic 5**.

### Common mistakes and fixes
- **Thinking `Ctrl+Z` (Undo) is version control:** Undo forgets history once you close the editor. Use a VCS for permanent saved history.
- **Making folders like `backup1`, `backup2`:** Keep one project folder and let the VCS store all past versions cleanly.

### Questions and Answers

**Basic**
1. **Q: What does VCS stand for?**
   **A:** Version Control System — a tool that tracks changes to files over time.
2. **Q: What is a repository (repo)?**
   **A:** A project folder tracked by a VCS, including its history.
3. **Q: Why should we stop naming files `project_final_v2.html`?**
   **A:** Manual copies become messy and confusing. A VCS keeps one clean filename and remembers every version.

**Intermediate**
4. **Q: What information does a VCS record for each saved version?**
   **A:** The file changes, a unique ID, author name and email, date/time, and a short message.
5. **Q: How is a VCS different from copying files to Google Drive or a USB drive?**
   **A:** Backups only store copies. A VCS tracks line-by-line edits, shows who changed what, and supports teamwork.
6. **Q: Is a VCS useful if you work alone?**
   **A:** Yes — you can still inspect history, remember why you made a change, and undo mistakes safely.

**Advanced**
7. **Q: Scenario: A website worked yesterday and broke today. How does a VCS solve this?**
   **A:** Check the history log, compare changes since yesterday, find the exact broken edit, and restore the working version.
8. **Q: Scenario: A manager says, "We are only two people, we don't need a VCS yet." How do you respond?**
   **A:** Two people can still overwrite each other's files. Setting up a VCS takes minutes and prevents lost work from day one.
9. **Q: Scenario: Are huge video files a good fit for a standard VCS?**
   **A:** No. Standard VCS tools work best for text files (code, HTML, configs). Large binaries slow repos down, so store them in cloud storage or Git LFS.

---

## 2. Types of Version Control Systems

### Definition
There are three main types of Version Control Systems: **Local**, **Centralized**, and **Distributed**.
They differ in **where** project history is stored and **how** people share updates.

### What

#### A. Local Version Control System (LVCS)
Version history is stored on **one computer only**. Sharing and teamwork are not built in.

```text
+----------------------------------+
|          Your Computer           |
|  Working Files ---> History DB   |
|  (index.html)      (v1, v2, v3)  |
+----------------------------------+
```
- **Examples:** RCS (Revision Control System).
- **Advantages:** Simple, works offline, history stays on the same machine.
- **Limitations:** Hard to collaborate; a disk failure loses history without a separate backup.

#### B. Centralized Version Control System (CVCS)
A **single central server** stores the repository history. Developers connect to it to get files and submit changes.

```text
       +----------------------------+
       |      Central Server        |
       |   (Full History: v1..v99)  |
       +-------------+--------------+
           /         |         \
      +--------+ +--------+ +--------+
      | Dev A  | | Dev B  | | Dev C  |
      | files  | | files  | | files  |
      +--------+ +--------+ +--------+
```
- **Examples:** Apache Subversion (SVN), CVS, Perforce.
- **Advantages:** One central source of truth; easy admin access control.
- **Limitations:** Needs server/network access; the server is a **single point of failure** if not backed up.

#### C. Distributed Version Control System (DVCS)
**Every developer** has a full copy of the repository history on their own computer. Developers commit locally, then exchange updates with remote repositories.

```text
       +----------------------------+
       |       Remote Server        |
       |   (Full History: v1..v99)  |
       +-------------+--------------+
           /         |         \
     +----------+ +----------+ +----------+
     |  Dev A   | |  Dev B   | |  Dev C   |
     | Full DB  | | Full DB  | | Full DB  |
     +----------+ +----------+ +----------+
```
- **Examples:** **Git**, Mercurial.
- **Advantages:** Local commits, works offline, fast, multiple full backups, flexible branching.
- **Limitations:** Teams need a clear workflow; careless merges or force pushes can disrupt shared work.

#### Comparison Table

| Feature | Local VCS | Centralized VCS (CVCS) | Distributed VCS (DVCS) |
| :--- | :--- | :--- | :--- |
| **Where history is stored** | Your computer only | One central server | Every developer's computer (+ usually a remote server) |
| **Offline work** | Yes | Usually limited / No | Yes (commits, logs, diffs offline) |
| **Speed** | Fast | Slower (network needed) | Very fast (works locally) |
| **Risk of data loss** | High (laptop dies = gone) | High if server fails without backup | Very low (every laptop holds full history) |
| **Examples** | RCS | SVN, CVS, Perforce | Git, Mercurial |

### Why
- Local VCS cannot easily support teams and risks losing all history on one machine.
- Centralized VCS depends heavily on one central server staying online and healthy.
- Distributed VCS gives every team member speed, offline work, and built-in history backup.

### Where it is used
- **Local VCS:** Rarely used directly in modern teams.
- **Centralized VCS:** Legacy enterprise systems and game studios with giant binary art files (Perforce).
- **Distributed VCS:** Almost all modern software, web, cloud, and DevOps teams (Git).

### How
1. Choose **Distributed VCS (Git)** for normal code, scripts, websites, and team collaboration.
2. Some studios with massive binary assets choose **Centralized VCS (Perforce)** for strict file locking.

### Real-life example
- **Shared recipe:**
  - *Local:* One handwritten notebook in Grandma's kitchen. If ruined, history is lost.
  - *Centralized:* One master binder at the town library. If the library closes, nobody can save updates.
  - *Distributed:* Every cousin keeps a full copy at home, tests edits offline, and syncs later.
- **Software team:** On a flight without Wi-Fi, Git lets developers save commits and inspect history offline. With SVN, they must wait for a server connection.

### Commands
No terminal commands yet. You will install Git in **Topic 5**.

### Common mistakes and fixes
- **Thinking Distributed means "no official copy":** Teams still pick one shared server (like GitHub) as the official copy.
- **Confusing "Distributed VCS" with "Git":** DVCS is the *category*; Git is a *tool* inside that category.

### Questions and Answers

**Basic**
1. **Q: What are the three types of VCS?**
   **A:** Local, Centralized (CVCS), and Distributed (DVCS).
2. **Q: Give two examples each of Centralized and Distributed VCS.**
   **A:** Centralized: SVN, CVS, Perforce. Distributed: Git, Mercurial.
3. **Q: Which type of VCS is Git?**
   **A:** Distributed Version Control System (DVCS).

**Intermediate**
4. **Q: What is the "single point of failure" problem in a Centralized VCS?**
   **A:** Because all history sits on one server, if it crashes or goes offline, nobody can commit — and data can be lost without backups.
5. **Q: Why is Git faster than SVN for daily commands?**
   **A:** Commits, logs, and diffs run on your local disk instead of waiting on a network server.
6. **Q: Can you make commits offline in SVN vs Git?**
   **A:** Usually no in SVN; yes in Git.

**Advanced**
7. **Q: Scenario: Your team's central Git server crashes. Is the project history lost?**
   **A:** No, as long as one developer has an up-to-date local copy containing the full history.
8. **Q: Scenario: Why do some game studios still pick Perforce instead of Git?**
   **A:** Perforce handles multi-gigabyte binary assets and exclusive file locking more easily than copying huge histories to every laptop.
9. **Q: Scenario: If every developer has a full copy in Git, how does the team know which version is official?**
   **A:** By agreement, teams treat one shared remote repository (on GitHub, GitLab, or Bitbucket) as the official source of truth.

---

## 3. What is Git?

### Definition
**Git** is a free, open-source **Distributed Version Control System** used to track changes in source code and other files.
It was created in **2005 by Linus Torvalds** (the creator of Linux).

### What

#### Short History
In 2005, the Linux kernel project lost free access to its earlier VCS (BitKeeper). Linus Torvalds built Git to be fast, simple, distributed, resistant to corruption, and great at parallel **branching**.

#### Key Features
- **Distributed:** Every developer gets the full project history locally.
- **Fast:** Most operations run locally in milliseconds.
- **Safe integrity:** Every commit gets a unique fingerprint (**hash**, such as `9d76ed6`) that catches accidental corruption.
- **Branches:** Work on features or bug fixes without touching stable code.
- **Staging area:** Choose exactly which edits go into your next commit.
- **Free & cross-platform:** Runs on Windows, Linux, and macOS.

#### Git vs GitHub vs GitLab vs Bitbucket

| Feature | Git | GitHub | GitLab | Bitbucket |
| :--- | :--- | :--- | :--- | :--- |
| **What it is** | Version control software | Cloud hosting platform | Cloud & self-hosted DevOps platform | Cloud & enterprise hosting platform |
| **Owner** | Open-source | Microsoft | GitLab Inc. | Atlassian |
| **Where it runs** | Locally or on servers | Web / Enterprise Server | Web / Self-hosted | Web / Data Center |
| **Needs internet?** | No (local work) | Yes | Yes | Yes |
| **Best known for** | Commits, diffs, branches, history | Open source, Pull Requests, Actions | Built-in CI/CD & self-hosting | Jira & Confluence integration |

> **Easy memory trick:** **Git** is your **camera** (takes snapshots locally). **GitHub, GitLab, and Bitbucket** are **photo-sharing websites**.

### Why
Without Git, teams struggle to combine parallel work, test risky ideas safely, or verify that saved history has not been altered.

### Where it is used
- Software, web, mobile, and data engineering teams.
- DevOps, SRE, and Cloud teams.
- Open-source projects and student portfolios.

### How
1. Install Git on your computer (**Topic 5**).
2. Configure your name and email (**Topic 6**).
3. Initialize a local repository (**Topic 7**).
4. Track and save changes with daily commands (**Topic 8**).
5. Later (**Day 2**), connect to a remote platform like GitHub, GitLab, or Bitbucket.

### Real-life example
- **Game save points:** Git is the save system built into your console (works offline). GitHub is uploading that save to the cloud so friends can review it.
- **Software team:** Aarav commits `index.html` locally using Git, then shares it later on GitHub, GitLab, or Bitbucket for code review.

### Commands
No terminal commands yet. You will install Git in **Topic 5**.

### Common mistakes and fixes
- **Saying "I pushed to Git":** Say "I committed with **Git**" (local) and "I pushed to **GitHub / GitLab / Bitbucket**" (online platform).
- **Thinking you need a GitHub account to start:** Everything in Day 1 runs locally with zero internet or accounts.

### Questions and Answers

**Basic**
1. **Q: Who created Git and in what year?**
   **A:** Linus Torvalds in 2005.
2. **Q: Is Git the same as GitHub?**
   **A:** No. Git is the local VCS tool; GitHub is a website that hosts Git repositories and adds collaboration features.
3. **Q: Is Git free to use?**
   **A:** Yes — it is completely free and open-source.

**Intermediate**
4. **Q: Why did Linus Torvalds create Git?**
   **A:** To replace BitKeeper for the Linux kernel in 2005 with a fast, free, distributed, and corruption-safe tool.
5. **Q: Name two Git hosting platforms besides GitHub.**
   **A:** GitLab and Bitbucket.
6. **Q: How does Git protect commits from silent corruption?**
   **A:** It generates a unique hash (checksum) for each stored object and commit. Any unexpected change breaks the hash match.

**Advanced**
7. **Q: Scenario: A bank forbids storing code on public GitHub.com. Can they still use Git?**
   **A:** Yes — locally, on internal servers, or with self-hosted GitLab, GitHub Enterprise Server, or Bitbucket Data Center.
8. **Q: Scenario: A student creates a GitHub account, types `git --version`, and gets an error. Why?**
   **A:** Creating a website account does not install Git on the computer. Install Git locally first (**Topic 5**).
9. **Q: Scenario: A team already uses Jira and Confluence. Which platform integrates most directly?**
   **A:** Bitbucket (all three are made by Atlassian), though GitHub and GitLab also integrate with Jira.

---

## 4. How Git Works: The Three Areas

### Definition
Git moves your changes through **three local areas**: the **Working Directory**, the **Staging Area (Index)**, and the **Local Repository**.
Every file is in one of four states: **untracked**, **modified**, **staged**, or **committed**.

### What

```text
+-------------------+    git add    +----------------+   git commit   +------------------+
| Working Directory | ------------> |  Staging Area  | -------------> | Local Repository |
| (editable files)  |               |    (Index)     |                |   (.git folder)  |
+-------------------+               +----------------+                +------------------+
                                                                               |
                                                             (Day 2 preview)   v
                                                                     +-------------------+
                                                                     | Remote Repository |
                                                                     | (GitHub / GitLab) |
                                                                     +-------------------+
```

- **Working Directory:** Your project folder (`my-first-project`) where you create and edit files.
- **Staging Area (Index):** A waiting room (`.git/index`) where you pick *exactly* which changes go into the next commit.
- **Local Repository:** Permanent commit history stored inside `.git/`.
- *(Day 2 preview: A **Remote Repository** is a shared copy hosted online, such as GitHub or GitLab.)*

#### The Four File States

| State | Simple Meaning | Example in `my-first-project` |
| :--- | :--- | :--- |
| **Untracked** | New file Git sees, but does not track yet | Brand-new `notes.txt` |
| **Modified** | Tracked file edited since last commit | New line added to `index.html` |
| **Staged** | Marked with `git add` for the next commit | After `git add index.html` |
| **Committed** | Safely stored in Local Repository | After `git commit -m "..."` |

```text
New file --> Untracked --(git add)--> Staged --(git commit)--> Committed
                                        ^                          |
                                        +--(git add)-- Modified <--+ (edit file)
```

### Why
Without a Staging Area, every commit would force you to save **all** edited files together — mixing finished fixes with half-done experiments.

### Where it is used
Every developer and DevOps engineer uses these three areas every time they make a commit.

### How
1. Edit files in the **Working Directory** (example: `index.html`).
2. Run `git add` to place selected changes into the **Staging Area**.
3. Run `git commit` to save them permanently in the **Local Repository**.

### Real-life example
- **Packing a moving box:** Your house = **Working Directory**. Open cardboard box = **Staging Area** (pack only kitchen items). Taped, labeled box on the truck = **Local Repository** (`git commit`).
- **Software team:** Aarav edits `index.html` (ready) and `style.css` (half-done). He stages and commits only `index.html`, leaving `style.css` for the next commit.

### Commands
You will practice `git add` and `git commit` in **Topic 8**.

### Common mistakes and fixes
- **Thinking `Ctrl+S` commits changes:** `Ctrl+S` only saves to the Working Directory. Run `git add` then `git commit`.
- **Editing a file *after* `git add`:** Git commits the snapshot from when you ran `git add`. Run `git add` again to include the newer edit.

### Questions and Answers

**Basic**
1. **Q: What are Git's three local areas?**
   **A:** Working Directory, Staging Area (Index), and Local Repository.
2. **Q: Which command moves changes to the Staging Area?**
   **A:** `git add`.
3. **Q: Which command moves staged changes into the Local Repository?**
   **A:** `git commit`.

**Intermediate**
4. **Q: What is the difference between `untracked` and `modified`?**
   **A:** Untracked = new file never committed before. Modified = already-tracked file edited since the last commit.
5. **Q: Why does Git include a Staging Area?**
   **A:** So you can group related, finished changes into clean commits and leave unfinished edits for later.
6. **Q: What is another name for the Staging Area, and where is it stored?**
   **A:** The **Index**, stored in `.git/index`.

**Advanced**
7. **Q: Scenario: You run `git add index.html`, fix a typo in `index.html`, then immediately run `git commit -m "Update"`. Is the typo fix inside the commit?**
   **A:** No. Only the version staged by `git add` is committed. Run `git add index.html` again to include the typo fix.
8. **Q: Scenario: A file shows up as both *staged* and *modified* in `git status`. How?**
   **A:** Version A was staged with `git add`, then you edited the file again (Version B) without re-staging it.
9. **Q: Scenario: How does a Remote Repository fit into this model?**
   **A:** It lives outside your laptop (e.g., GitHub/GitLab). You still commit locally first, then exchange commits using `git push` / `git pull` (Day 2).

---

## 5. Install Git and Verify

### Definition
Install Git using your operating system's installer or package manager, then verify its **version** and **file path**.

### What
A **package manager** (`winget`, `apt`, `dnf`, `yum`) downloads and installs software from the terminal.

Two common Linux terms:
- **`sudo`**: Runs a command with administrator (root) permission ("SuperUser DO").
- **`-y`**: Automatically answers **"yes"** to confirmation prompts. *(Be careful using `-y` with system upgrades or removals.)*

### Why
Without Git installed and listed on your system `PATH`, running `git` fails with `not recognized` or `command not found`.

### Where it is used
- **Windows:** Student and office laptops (PowerShell, Git Bash, Windows Terminal).
- **Ubuntu:** Developer laptops, WSL, and cloud servers.
- **Amazon Linux 2023 / 2:** AWS EC2 cloud servers.
- **RHEL 8+:** Enterprise, banking, and production Linux servers.

### How
1. Check if Git is already installed (`git --version`).
2. Update the package list (on Linux).
3. Install Git.
4. Verify the version (`git --version`).
5. Check the path (`where.exe git` on Windows, `which git` on Linux).

### Real-life example
- **School project:** Everyone installs the same document app before editing the group report.
- **Software team:** A DevOps fresher installs Git on a Windows laptop and verifies Git on Ubuntu and AWS EC2 servers on Day 1.

### Commands

#### Windows

**Option A: Official Installer (`git-scm.com`)**
1. Download the 64-bit installer from **https://git-scm.com/download/win**.
2. Run it and keep the defaults (tip: pick **VS Code** or **Nano** as editor, keep **"Git from the command line and also from 3rd-party software"**, and keep **Windows-style checkout / Unix-style commit**).
3. **Close and reopen** PowerShell or Git Bash.

**Option B: Install with `winget`**
- **Syntax:** `winget install --id Git.Git -e --source winget`
- **Meaning:** `winget` = Windows package manager; `install` = install app; `--id Git.Git` = official Git ID; `-e` = exact match; `--source winget` = official catalog.

```powershell
# 1. Check if Git exists
git --version

# 2. Install Git (winget refreshes automatically)
winget install --id Git.Git -e --source winget

# 3. Reopen PowerShell, then verify version and path
git --version
where.exe git
```
*(Use `where.exe` — in PowerShell, plain `where` is a different command.)*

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
| `--id` | Exact package identifier | `--id Git.Git` | Avoid installing the wrong app |
| `-e` | Exact match | `-e` | Always pair with `--id` |
| `--source` | Chooses package source | `--source winget` | Install from official `winget` catalog |

> **Caution:** Only install trusted official IDs like `Git.Git`.

- **Error 1:** `'git' is not recognized` → Close and reopen PowerShell; if still failing, reinstall with Git added to `PATH`.
- **Error 2:** `'winget' is not recognized` → Use Option A (installer from `git-scm.com`).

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
- **Meaning:** `sudo` = admin rights; `dnf`/`yum` = package manager; `update` = refresh metadata & update packages; `install git` = install Git; `-y` = auto-confirm; `which git` = binary path.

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

> **Caution:** `sudo dnf update -y` and `sudo yum update -y` upgrade existing packages without pausing to ask.

- **Error 1:** `This command has to be run with superuser privileges` → You forgot `sudo`.
- **Error 2:** `Unable to find a match: git` / timeout → Check EC2 internet access, then run `sudo dnf makecache` (AL2023) or `sudo yum clean all && sudo yum makecache` (AL2).

---

#### Ubuntu (`apt`)

```bash
git --version
sudo apt update
sudo apt install git -y
git --version
which git
```
- **Meaning:** `sudo apt update` refreshes the list of available packages (does **not** upgrade installed apps). `sudo apt install git -y` installs Git.

Sample output:
```text
Setting up git (1:2.x.x-1ubuntu1) ...
git version 2.x.x
/usr/bin/git
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-y` | Auto-answers "yes" | `sudo apt install git -y` | Skip confirmation prompt |

*(Optional: For the newest Git release on Ubuntu, use `ppa:git-core/ppa`.)*

- **Error 1:** `E: Unable to locate package git` → Run `sudo apt update` first, then retry install.
- **Error 2:** `Could not get lock /var/lib/dpkg/lock-frontend` → Another updater is running; wait 30–60 seconds and retry.

---

#### Red Hat Enterprise Linux 8 and Later (`dnf`)

```bash
git --version
sudo dnf check-update
sudo dnf install git -y
git --version
which git
```
- **Meaning:** `sudo dnf check-update` safely refreshes metadata and lists available updates; `sudo dnf install git -y` installs Git from AppStream.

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

- **Error 1:** `This system is not registered with an entitlement server` → Register with `sudo subscription-manager register` (or ask your admin).
- **Error 2:** `Unable to find a match: git` → Check enabled repos with `sudo dnf repolist` and confirm AppStream is enabled.

### Common mistakes and fixes
- **Not restarting PowerShell on Windows:** Old terminal windows do not reload `PATH`. Open a fresh window.
- **Wrong package manager:** Ubuntu = `apt`; Amazon Linux 2023 & RHEL 8+ = `dnf`; Amazon Linux 2 = `yum`.
- **Typing `where git` in PowerShell:** Always use `where.exe git`.

### Questions and Answers

**Basic**
1. **Q: Which command verifies Git is installed on any OS?**
   **A:** `git --version`.
2. **Q: What does `sudo` mean in Linux?**
   **A:** "SuperUser DO" — runs a command with administrator permissions.
3. **Q: What does `-y` do in install commands?**
   **A:** Automatically answers "yes" to confirmation prompts.

**Intermediate**
4. **Q: Match each OS to its package manager: Ubuntu, AL2023, AL2, RHEL 9.**
   **A:** Ubuntu = `apt`, AL2023 = `dnf`, AL2 = `yum`, RHEL 9 = `dnf`.
5. **Q: Why run `sudo apt update` before installing Git on Ubuntu?**
   **A:** It refreshes the package list so `apt` knows where to download `git`.
6. **Q: How do you check Git's path on Windows vs Linux?**
   **A:** Windows: `where.exe git`. Linux: `which git`.

**Advanced**
7. **Q: Scenario: After installing Git on Windows, `git --version` fails in the same open PowerShell window. Why?**
   **A:** That old window still has the old `PATH`. Close it and open a new PowerShell window.
8. **Q: Scenario: RHEL 9 prints "not registered with an entitlement server." What should you do?**
   **A:** Register with `sudo subscription-manager register` (or ask your admin for the internal mirror), then run `sudo dnf install git -y`.
9. **Q: Scenario: On Amazon Linux 2, why check `git --version` before using `git init -b main`?**
   **A:** Older AL2 repos can install Git older than **2.28.0**, where `-b` is not supported.

---

## 6. First-Time Git Configuration

### Definition
**Git configuration** sets your name, email, and preferred defaults once after installing Git.
Git attaches your name and email to every commit you create.

### What
- **`user.name`:** Your full name on commits (example: `"Aarav Sharma"`).
- **`user.email`:** Your email on commits (example: `"aarav.sharma@example.com"`).
- **`init.defaultBranch`:** Sets the first branch name for new repos (commonly `main`; **requires Git 2.28.0+**).
- **`core.editor`:** Text editor Git opens when needed (`code --wait` on Windows with VS Code; `nano` on Linux).
- **`core.autocrlf`:** Handles line endings — Windows uses `CRLF` (`\r\n`), Linux uses `LF` (`\n`).
  - **Windows:** `true`
  - **Linux:** `input`
- **Aliases:** Short custom nicknames (example: `alias.st status` lets you type `git st`).

#### The Three Config Levels (Most Specific Wins!)

| Level | Flag | Scope | File Location | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **Local** | `--local` | One repo only | `<repo>/.git/config` | **1st (wins!)** |
| **Global** | `--global` | All your repos | Linux: `~/.gitconfig` · Windows: `C:\Users\<Name>\.gitconfig` | 2nd |
| **System** | `--system` | All users on PC | Linux: `/etc/gitconfig` · Windows: `C:\Program Files\Git\etc\gitconfig` | 3rd |

### Why
Without configuring Git:
- Your first commit fails with `Author identity unknown`.
- Git may open Vim (tricky for beginners to exit).
- Mixed Windows/Linux line endings make `git diff` show fake line changes.

### Where it is used
- **Once per laptop** (`--global`) for personal defaults.
- **Inside one repo** (`--local`) for a separate work email.
- **On shared servers** (`--system`) by system admins.

### How
1. Set `user.name` and `user.email`.
2. Set `init.defaultBranch main`, `core.editor`, and `core.autocrlf`.
3. Optionally create an alias like `git st`.
4. Verify everything with `git config --list --show-origin`.

### Real-life example
- **School project:** You write your name on every homework sheet (`--global`). For a club project requiring a club email, `--local` overrides it just for that folder.
- **Software team:** Aarav keeps his personal email globally and sets his company email locally inside the work repo.

### Commands

- **Syntax:** `git config [--system|--global|--local] <key> "<value>"`
- **Meaning:** `git config` = read or write settings; `--global` = your user file; `<key>` = setting name; `"<value>"` = value (use quotes for spaces).

```bash
# First-time setup (Windows: editor "code --wait" and autocrlf true)
git config --global user.name "Aarav Sharma"
git config --global user.email "aarav.sharma@example.com"
git config --global init.defaultBranch main
git config --global core.editor "nano"
git config --global core.autocrlf input
git config --global alias.st status

# View all settings and where each came from
git config --list --show-origin

# Read one setting
git config --get user.name

# Remove a setting
git config --global --unset alias.st

# Open Git's built-in config manual (press 'q' to quit on Linux)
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
| `--global` | Your user account settings | `git config --global user.name "Aarav"` | First-time personal setup |
| `--local` | Current repo only | `git config --local user.email "a@work.com"` | Project-specific override |
| `--list` | Lists all settings | `git config --list` | Inspect active config |
| `--show-origin` | Shows source file path | `git config --list --show-origin` | Check which file wins |
| `--get` | Prints one key's value | `git config --get user.name` | Quick single-value check |
| `--unset` | Deletes a setting | `git config --global --unset alias.st` | Remove a typo or unused alias |

> **Caution:** `--unset` deletes the setting immediately — double-check `--local` vs `--global` first.

### Common mistakes and fixes
- **Forgetting quotes around spaces:** Use `"Aarav Sharma"`, not `Aarav Sharma`.
- **Running `--local` outside a repo:** `cd` into a Git repo first, or use `--global`.
- **Stuck in Vim:** Press `Esc`, type `:q!`, press `Enter`. Then set `core.editor` to `nano` or `code --wait`.

### Questions and Answers

**Basic**
1. **Q: Which two settings are required before your first commit?**
   **A:** `user.name` and `user.email`.
2. **Q: What is a Git alias?**
   **A:** A short custom nickname for a command (example: `git st` for `git status`).
3. **Q: How do you view all Git settings?**
   **A:** `git config --list` (add `--show-origin` to see file paths).

**Intermediate**
4. **Q: Which config level wins if all three define `user.email`?**
   **A:** `--local` wins, then `--global`, then `--system`.
5. **Q: What should `core.autocrlf` be set to on Windows vs Linux?**
   **A:** `true` on Windows, `input` on Linux.
6. **Q: What minimum Git version supports `init.defaultBranch`?**
   **A:** Git **2.28.0** or later.

**Advanced**
7. **Q: Scenario: One repo still uses an old email after you changed `--global`. How do you fix it?**
   **A:** Run `git config --list --show-origin` to spot the `.git/config` override, then run `git config --local --unset user.email` (or set the new value locally).
8. **Q: Scenario: You set `core.editor "code --wait"` on a Linux server without VS Code. What happens?**
   **A:** Committing without `-m` fails to launch `code`. Fix with `git config --global core.editor "nano"`.
9. **Q: Scenario: You accidentally typed `git config --global usr.name "Aarav"`. How do you remove it?**
   **A:** Run `git config --global --unset usr.name`, then set `user.name`.

---

## 7. Start a Repository

### Definition
Use **`git init`** to turn a normal folder into a new Git repository.
It creates a hidden **`.git` folder** that stores all project history and settings.

### What

**Inside the `.git` folder:**
```text
.git/
├── HEAD      # Points to your current branch (e.g. refs/heads/main)
├── config    # Local repository settings (--local)
├── objects/  # Stored snapshots of files and commits
├── refs/     # Branch and tag pointers
├── hooks/    # Optional automation scripts
└── info/     # Local repository metadata
```
*(After your first `git add`, `.git/index` appears — that is the Staging Area!)*

> **Caution:** **Never delete the `.git` folder.** Your working files remain on disk, **but all commit history, branches, and local config are permanently lost.**

### Why
Without `git init`, Git does not track the folder and prints:
`fatal: not a git repository (or any of the parent directories): .git`

### Where it is used
- Starting a new personal, college, or practice project (`my-first-project`).
- Adding version control to an existing local folder.

### How
1. Create a folder (`mkdir my-first-project`).
2. Move into it (`cd my-first-project`).
3. Run `git init -b main` (or `git init` on Git older than 2.28).
4. Verify `.git` exists (`ls -la` on Linux/Git Bash, `Get-ChildItem -Force` on PowerShell).

### Real-life example
- **School project:** You label a fresh binder `my-first-project` to hold all drafts from day one (`git init`).
- **Software team:** A developer creates a new project folder, runs `git init -b main`, and begins saving the first commits.

### Commands

#### `git init`
- **Syntax:** `git init [-b <branch-name>]`
- **Meaning:** `git` = Git program; `init` = creates a new `.git` repository here; `-b main` = names the first branch `main` (**requires Git 2.28.0+**).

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
| `-b <name>` | Sets initial branch name (**Git 2.28+**) | `git init -b main` | Start a new repo on branch `main` |
| `--bare` | Creates repo without working files | `git init --bare` | Shared central server repo |

*(Note: Running `git init` again inside an existing repo is safe — it does not erase history.)*

### Common mistakes and fixes
- **Running `git init` in your Home folder or Desktop:** Always `cd` into your project folder (`my-first-project`) first.
- **Deleting `.git` to "clean up" hidden files:** Never delete `.git/` — it holds all project history.
- **Using `-b main` on Git older than 2.28:** Check `git --version`; if older, run `git init` without `-b`.

### Questions and Answers

**Basic**
1. **Q: Which command creates a new Git repository?**
   **A:** `git init` (or `git init -b main` on Git 2.28+).
2. **Q: What hidden folder does `git init` create?**
   **A:** `.git`.
3. **Q: Can you run `git status` before running `git init`?**
   **A:** No — Git replies `fatal: not a git repository`.

**Intermediate**
4. **Q: What happens if you delete the `.git` folder?**
   **A:** Working files stay on disk, **but all commit history, branches, and local config are lost permanently.**
5. **Q: What minimum Git version is needed for `git init -b main`?**
   **A:** Git **2.28.0**.
6. **Q: Name three items inside `.git/` and what they store.**
   **A:** `HEAD` (current branch), `objects/` (saved files & commits), and `config` (local settings).

**Advanced**
7. **Q: Scenario: You accidentally ran `git init` inside your Home folder (`~`). Why is that a problem?**
   **A:** Git treats your entire Home folder as one giant repo. Verify your folder with `pwd` and carefully remove only that mistaken `.git` folder.
8. **Q: Scenario: Does re-running `git init` inside an existing repo erase commits?**
   **A:** No — it only reinitializes missing default files and leaves existing history untouched.
9. **Q: Scenario: Why shouldn't you run `git init` inside a subfolder of another Git repo?**
   **A:** Nested `.git` folders confuse the outer repository and break normal file tracking.

---

## 8. Basic Daily Commands (status, add, commit, log, diff)

### Definition
These five commands form your everyday Git loop:
- **`git status`** — check file states
- **`git diff`** — see exact line changes
- **`git add`** — stage changes
- **`git commit`** — save a snapshot
- **`git log`** — view history

### What
Each command maps directly to the three areas from **Topic 4**:
- `git status` → overview of Working Directory & Staging Area
- `git diff` → compare Working Directory, Staging Area, and commits
- `git add` → Working Directory → Staging Area
- `git commit` → Staging Area → Local Repository
- `git log` → read Local Repository history

### Why
Running `status` and `diff` before `add` and `commit` stops you from saving wrong files, missing edits, or writing vague commit messages like `"fix"`.

### Where it is used
Run dozens of times daily by developers, DevOps engineers, QA testers, and writers.

### How
1. Run `git status` to see what changed.
2. Run `git diff` to inspect your edits.
3. Run `git add` to stage the files you want.
4. Run `git diff --staged` to confirm what will be saved.
5. Run `git commit -m "Clear message"` to save the snapshot.
6. Run `git log --oneline` to confirm your commit in history.

### Real-life example
- **School project:** Check desk (`status`) → read edits (`diff`) → place final pages in the folder (`add`) → staple with a clear title (`commit`) → browse past packets (`log`).
- **Software team:** Aarav checks `git diff` on `index.html`, stages it, and commits `"Add homepage heading and Day 1 intro"`.

### Commands

#### 1. `git status` — Check repository status
- **Syntax:** `git status [-s] [-b]`
- **Meaning:** Shows current branch and which files are untracked, modified, or staged. *(Read-only; safe to run anytime.)*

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

**How to read short codes (`XY file`):**
- **Left column (`X`)** = Staging Area · **Right column (`Y`)** = Working Directory
- `??` = Untracked new file
- `A ` = New file staged
- `M ` = Modified & staged
- ` M` = Modified, not staged yet
- `MM` = Staged AND edited again afterward
- `D ` / ` D` = Deleted (staged / unstaged)
- `## main` = Current branch name

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-s` | Short compact format | `git status -s` | Quick glance |
| `-b` | Includes branch line in short mode | `git status -s -b` | Fast summary with branch |

---

#### 2. `git add` — Stage changes
- **Syntax:** `git add <file | . | -A | -u | -p>`
- **Meaning:** Copies chosen changes from Working Directory into the Staging Area.

```bash
git add index.html              # One file
git add index.html notes.txt    # Several files
git add .                       # Current folder & subfolders
git add -A                      # Whole repo (new, modified, deleted)
git add -u                      # Tracked files ONLY (no new files)
git add -p                      # Choose chunks interactively (y/n/s/q)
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
| `-A` | New/modified/deleted in **whole repo** | `git add -A` | Stage entire repo from any subfolder |
| `-u` | Modified/deleted **tracked** files only | `git add -u` | Skip new untracked files |
| `-p` | Interactive chunk-by-chunk staging | `git add -p` | Split two edits into separate commits |

> **Caution:** Always check `git status` before `git add .` or `-A` so you do not accidentally stage unwanted or private files.

---

#### 3. `git commit` — Save staged changes
- **Syntax:** `git commit [-m "msg"] [-a] [-am "msg"] [--amend] [-v]`
- **Meaning:** Saves everything in the Staging Area permanently into `.git` history.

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
- **`-a` / `-am` does NOT include new untracked files** — run `git add <file>` for new files first.
- **Amending a pushed commit (`--amend`) is risky** — it replaces the commit ID (hash). Use `--amend` only on unpushed local commits!

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-m "msg"` | Inline commit message | `git commit -m "Add style.css"` | Short, clear messages |
| `-a` | Auto-stage **tracked** edits only | `git commit -a` | Quick commit of existing files |
| `-am "msg"` | Combine `-a` and `-m` | `git commit -am "Fix typo"` | Fast tracked-only commit |
| `--amend` | Replace latest commit (**changes hash!**) | `git commit --amend -m "Fix msg"` | Fix latest **unpushed** commit |
| `-v` | Show staged diff inside editor | `git commit -v` | Writing careful messages |

---

#### 4. `git log` — View commit history
- **Syntax:** `git log [--oneline] [--graph] [--all] [-n <num>] [-p] [--stat] [--author="..."] [--since="..."] [--grep="..."]`
- **Meaning:** Lists commits newest-first. *(Read-only; press `q` to quit if a pager opens.)*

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
| `--oneline` | One compact line per commit | `git log --oneline` | Quick overview |
| `--graph` | ASCII branch lines | `git log --graph --oneline` | Visualize branches |
| `--all` | Show all branches | `git log --all --oneline` | Full repo picture |
| `-n <num>` | Last `<num>` commits | `git log -n 5` | Limit long output |
| `-p` | Full line-by-line patch | `git log -p -n 1` | Inspect exact changes |
| `--stat` | Files & line counts | `git log --stat -n 2` | See touched files |
| `--author` | Filter by author | `--author="Aarav"` | Find one person's work |
| `--since` | Filter by date | `--since="yesterday"` | Recent activity |
| `--grep` | Search commit messages | `--grep="style"` | Find commit by keyword |

---

#### 5. `git diff` — Compare changes
- **Syntax:** `git diff [--staged] [HEAD] [<c1> <c2>] [--stat] [--name-only]`
- **Meaning:** Shows exact line-by-line additions and deletions. *(Read-only; safe to run anytime.)*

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

**How to read `+`, `-`, and `@@` lines:**
- **`-`** = removed line
- **`+`** = added line
- **space** = unchanged context line
- **`@@ -1,2 +1,3 @@`** = old file starts at line 1 (2 lines shown); new file starts at line 1 (3 lines shown).

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| *(none)* | Working Dir vs Staging | `git diff` | Review unstaged edits |
| `--staged` | Staging vs Last Commit | `git diff --staged` | Review what next commit saves |
| `HEAD` | Working Dir vs Last Commit | `git diff HEAD` | See all uncommitted edits |
| `<c1> <c2>` | Compare two commits | `git diff 686d2a8 57e8a8e` | Compare past versions |
| `--stat` | Summary counts only | `git diff --staged --stat` | Quick change size |
| `--name-only` | File names only | `git diff HEAD~2 HEAD --name-only` | List touched files |

---

#### How to Write a Good Commit Message
- Keep it **short** (~50 characters or fewer).
- Start with a **present-tense action verb** (*Add, Fix, Update, Remove*).
- Explain **what** changed clearly.

| Bad ❌ | Good ✅ |
| :--- | :--- |
| `update` | `Update Day 1 intro in index.html` |
| `fix` | `Fix closing tag in index.html` |
| `done` | `Add basic page styling in style.css` |
| `final stuff` | `Add project notes in notes.txt` |

### Common mistakes and fixes
- **`git commit -am "msg"` skipped a new file:** Run `git add <new-file>` first (`-a` ignores untracked files).
- **`git diff` prints nothing after `git add`:** Use `git diff --staged` to view staged changes.
- **Amending a pushed commit:** Only run `--amend` on unpushed local commits.

### Questions and Answers

**Basic**
1. **Q: Which command shows untracked, modified, and staged files?**
   **A:** `git status` (or `git status -s -b`).
2. **Q: Difference between `git diff` and `git diff --staged`?**
   **A:** `git diff` shows unstaged edits; `git diff --staged` shows staged edits ready to commit.
3. **Q: Which flag makes `git log` show one line per commit?**
   **A:** `--oneline`.

**Intermediate**
4. **Q: Does `git commit -am` include untracked files?**
   **A:** No — only already-tracked files.
5. **Q: In `git status -s`, what do `??`, ` M`, `M `, and `MM` mean?**
   **A:** `??` untracked · ` M` modified (unstaged) · `M ` modified (staged) · `MM` staged then edited again.
6. **Q: What does `@@ -1,2 +1,3 @@` mean in `git diff`?**
   **A:** Old file starts at line 1 (2 lines shown); new file starts at line 1 (3 lines shown).

**Advanced**
7. **Q: Scenario: You staged the wrong file (`notes.txt`). What will you do?**
   **A:** Run `git restore --staged notes.txt` (keeps your file on disk; Git < 2.23: `git reset HEAD notes.txt`).
8. **Q: Scenario: You made a typo in your latest *unpushed* commit message. How do you fix it?**
   **A:** Run `git commit --amend -m "Correct message"`.
9. **Q: Scenario: Find commits since yesterday containing `style` in the message and show touched files.**
   **A:** `git log --since="yesterday" --grep="style" --oneline --stat`.

---

## Hands-On Lab: `my-first-project`

Follow these steps to create a real repo with **3 clean commits**:

1. **Verify Git installation and path**
   ```bash
   git --version
   which git    # Windows PowerShell: where.exe git
   ```
   *You should see:* Your Git version and install path.

2. **Configure Git (skip if already set)**
   ```bash
   git config --global user.name "Aarav Sharma"
   git config --global user.email "aarav.sharma@example.com"
   git config --global init.defaultBranch main
   git config --global core.autocrlf input   # Windows: true
   ```

3. **Create the folder and initialize Git**
   ```bash
   mkdir my-first-project
   cd my-first-project
   git init -b main
   git status
   ```
   *You should see:* `Initialized empty Git repository...` and `On branch main / No commits yet`.

4. **Create 2 files**
   - `index.html`:
     ```html
     <h1>Welcome to My First Project</h1>
     <p>Learning Git Day 1.</p>
     ```
   - `notes.txt`:
     ```text
     Day 1: Installed and configured Git.
     ```
   Run `git status -s -b` → you should see `??` beside both files.

5. **Commit 1 (`index.html` only)**
   ```bash
   git add index.html
   git commit -m "Add homepage heading and Day 1 intro"
   ```
   *You should see:* `[main (root-commit) ...] Add homepage heading and Day 1 intro`.

6. **Edit `index.html`, check diff, and Commit 2**
   Add `<p>Practicing git add and git commit.</p>` to `index.html`, then run:
   ```bash
   git diff
   git add index.html notes.txt
   git diff --staged --stat
   git commit -m "Add project notes and practice line"
   ```
   *You should see:* One `+` line in `git diff`, then `2 files changed, 2 insertions(+)`.

7. **Create `style.css` and Commit 3**
   Put `body { font-family: Arial, sans-serif; margin: 20px; }` in `style.css`, then run:
   ```bash
   git add style.css
   git commit -m "Add basic page styling in style.css"
   ```

8. **Inspect your full history**
   ```bash
   git log --oneline --graph --all
   ```
   *You should see:* All 3 commits listed newest-first!

---

## Cheat Sheet

| Command | What it does |
| :--- | :--- |
| `git --version` | Check installed Git version |
| `where.exe git` / `which git` | Show Git path (Windows / Linux) |
| `winget install --id Git.Git -e --source winget` | Install Git on Windows |
| `sudo apt update && sudo apt install git -y` | Install Git on Ubuntu |
| `sudo dnf install git -y` | Install Git on AL2023 / RHEL 8+ |
| `sudo yum install git -y` | Install Git on AL2 |
| `git config --global user.name "Name"` | Set global author name |
| `git config --global user.email "email"` | Set global author email |
| `git config --global init.defaultBranch main` | Default branch `main` (Git 2.28+) |
| `git config --global core.editor "nano"` | Set editor (`code --wait` for VS Code) |
| `git config --global core.autocrlf true` / `input` | Line endings (Windows / Linux) |
| `git config --global alias.st status` | Add shortcut `git st` |
| `git config --list --show-origin` | List all settings + source files |
| `git config --get <key>` | Print one setting's value |
| `git config --global --unset <key>` | Delete a global setting |
| `git help config` | Open config manual |
| `git init` / `git init -b main` | Start a new repo (`-b` needs Git 2.28+) |
| `git status` / `git status -s -b` | Check status / short status with branch |
| `git add <file>` / `.` / `-A` / `-u` / `-p` | Stage (single / folder / all / tracked / interactive) |
| `git commit -m "msg"` | Save staged changes |
| `git commit -am "msg"` | Auto-stage tracked edits + commit (no untracked!) |
| `git commit -v` | Open commit editor showing diff |
| `git commit --amend -m "msg"` | Replace latest **unpushed** commit |
| `git log --oneline --graph --all` | Compact visual history |
| `git log -n 5` / `-p` / `--stat` | Limit / patch / file summary |
| `git log --author / --since / --grep` | Filter commit history |
| `git diff` / `--staged` / `HEAD` / `<c1> <c2>` | Compare unstaged / staged / all / two commits |
| `git diff --stat` / `--name-only` | Diff summary / file names only |
| `git restore --staged <file>` | Unstage a file safely |

> **Remember:** `git add` stages changes, `git commit` saves them in local history, and `git push` (Day 2) sends them to a remote repository.

---

## Glossary

- **Alias:** Short nickname for a longer Git command.
- **Branch:** Separate line of development (commonly starts on `main`).
- **Commit:** Saved snapshot of staged changes.
- **CRLF / LF:** Windows (`\r\n`) vs Linux (`\n`) line endings.
- **Diff:** Line-by-line comparison between two versions.
- **DVCS:** Distributed VCS — every laptop holds full history (e.g., Git).
- **`.git` folder:** Hidden folder storing all history, branches, config, and index.
- **Hash:** Unique ID (like `9d76ed6`) for each commit.
- **`HEAD`:** Pointer to your current branch / latest commit.
- **Index:** Another name for the Staging Area (`.git/index`).
- **Local Repository:** Saved history inside `.git/` on your computer.
- **Package Manager:** Terminal tool that installs software (`winget`, `apt`, `dnf`, `yum`).
- **PATH:** Folders your terminal searches when running commands.
- **Remote Repository:** Shared repo hosted online (GitHub, GitLab, Bitbucket).
- **Repository (Repo):** Project folder tracked by Git.
- **Root Commit:** The very first commit in a repo.
- **Staging Area:** Waiting area holding changes chosen via `git add`.
- **`sudo`:** Linux command to run with admin permission.
- **Untracked:** New file Git sees but has not tracked yet.
- **VCS:** Software that tracks file changes over time.
- **Working Directory:** Your normal visible project folder.

---

## Practice Tasks

Create a new folder named `day1-practice` and complete these 10 tasks (easy → hard):

1. *(Easy)* Check `git --version` and Git's install path (`where.exe git` or `which git`).
2. *(Easy)* List all Git settings using `git config --list --show-origin`.
3. *(Easy)* Create `day1-practice` and run `git init -b main`.
4. *(Easy)* Create `about.txt` and `todo.txt`, then run `git status -s -b`.
5. *(Medium)* Stage and commit **only** `about.txt` with a short action-verb message.
6. *(Medium)* Stage and commit `todo.txt`, then run `git log --stat`.
7. *(Medium)* Edit `about.txt`, view changes with `git diff`, stage it, then run `git diff --staged`.
8. *(Hard)* Add two edits to `about.txt` and use `git add -p` to commit only the first edit.
9. *(Hard)* Set `--local user.email "practice@example.com"` and compare `git config --get user.email` inside vs outside `day1-practice`.
10. *(Hard)* Make a commit with a typo in the message, fix it using `git commit --amend`, and verify with `git log --oneline --graph --stat`.

---

## What's Next: Preview of Day 2

- **Branching & Merging:** `git branch`, `git switch`, `git merge`
- **Undoing Mistakes:** `git restore`, `git revert`, `git reset`
- **Remote Repositories (GitHub / GitLab / Bitbucket):** `git remote`, `git push`, `git pull`, `git fetch`
- **Merge Conflicts:** How to resolve overlapping edits safely
