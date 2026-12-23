# Day 1: Git Basics

Welcome to **Day 1: Git Basics**! This guide is written for complete beginners—students and freshers who know basic computer skills (creating folders, saving files, and typing in a window) and have never used Git before.

By the end of this guide, you will be able to:
- Explain what Version Control Systems and Git are in plain English
- Understand the three areas of Git and how files move through them
- Install and verify Git on Windows, Amazon Linux, Ubuntu, and Red Hat Enterprise Linux (RHEL)
- Configure Git for the first time
- Start a repository and ignore unwanted files with `.gitignore`
- Use daily Git commands (`status`, `add`, `commit`, `log`, and `diff`)
- Answer Basic, Intermediate, and Advanced Git interview questions

> **Note on example project & outputs:** Throughout this guide we use one consistent practice project folder named `my-first-project` with files `index.html`, `notes.txt`, `style.css`, `.gitignore`, and `secret.txt`. Windows example outputs for `git --version`, `where.exe git`, `git init -b main`, `git status`, `git add`, `git commit`, `git diff`, `git log`, `git config --list --show-origin --local`, and `git check-ignore` were verified using **Git 2.56.1.windows.1** on Windows. Linux commands follow official documentation, and Linux terminal outputs (plus illustrative flags not run locally) are labelled as **Sample output**.

---

## Table of Contents

- [1. What is a Version Control System (VCS)?](#1-what-is-a-version-control-system-vcs)
- [2. Types of Version Control Systems](#2-types-of-version-control-systems)
- [3. What is Git?](#3-what-is-git)
- [4. How Git Works: The Three Areas](#4-how-git-works-the-three-areas)
- [5. Install Git and Verify (Windows, Amazon Linux, Ubuntu, Red Hat Enterprise Linux)](#5-install-git-and-verify-windows-amazon-linux-ubuntu-red-hat-enterprise-linux)
  - [Windows](#windows)
  - [Amazon Linux 2023 (dnf) and Amazon Linux 2 (yum)](#amazon-linux-2023-dnf-and-amazon-linux-2-yum)
  - [Ubuntu (apt)](#ubuntu-apt)
  - [Red Hat Enterprise Linux 8 and Later (dnf)](#red-hat-enterprise-linux-8-and-later-dnf)
- [6. First-Time Git Configuration](#6-first-time-git-configuration)
- [7. Start a Repository](#7-start-a-repository)
- [8. Basic Daily Commands (status, add, commit, log, diff)](#8-basic-daily-commands-status-add-commit-log-diff)
  - [git status](#81-git-status)
  - [git add](#82-git-add)
  - [git commit](#83-git-commit)
  - [git log](#84-git-log)
  - [git diff](#85-git-diff)
  - [How to Write a Good Commit Message](#86-how-to-write-a-good-commit-message)
- [Hands-On Lab: my-first-project](#hands-on-lab-my-first-project)
- [Cheat Sheet](#cheat-sheet)
- [Glossary](#glossary)
- [Practice Tasks](#practice-tasks)
- [What's Next: Preview of Day 2](#whats-next-preview-of-day-2)

---

## 1. What is a Version Control System (VCS)?

### Definition
A **Version Control System (VCS)** is a tool that records changes to your files over time.
It lets you look back at older versions, compare differences, and restore a file if something breaks.
Think of it as a time machine and a detailed notebook for your project folder.

### What
Whenever you work on a project—such as a website, an app, a script, or a document—files keep changing. A **repository** (often called a **repo**) is a project folder tracked by a VCS. Inside it, the VCS stores **versions** (also called **snapshots** or **revisions**): saved records of what your files looked like at specific moments, along with *who* made the change, *when* it happened, and *why* it was made.

A **version** is simply one saved state of your project files. Instead of renaming files like `index_final.html`, `index_final2.html`, and `index_REALLY_final.html`, you keep one clean file named `index.html`, and the VCS remembers every earlier version for you.

### Why
Without a VCS, people rely on copying folders, emailing files, or naming files with dates and words like `final`. That quickly causes serious problems:
- **Lost work:** You accidentally delete a working paragraph or overwrite a file with an older copy.
- **Confusion over the latest copy:** Nobody knows whether `notes_v3.txt` or `notes_new_final.txt` is the real version.
- **Overwriting teammates' work:** Two people edit the same file and one person's changes vanish when the other person saves.
- **No history or blame trail:** When something stops working on Friday, you cannot tell what changed since Tuesday or why.
- **Slow debugging:** You cannot quickly jump back to yesterday's working version to see what broke.

With a VCS, every important change is safely recorded and reversible.

### Where it is used
- **Software developers** track source code (HTML, CSS, JavaScript, Python, Java, etc.) for apps and websites.
- **DevOps and Cloud engineers** track server setup scripts, automation code, Dockerfiles, and infrastructure files.
- **QA / Test engineers** track automated test scripts and test data.
- **Data analysts and scientists** track analysis scripts, notebooks, and configuration files.
- **Technical writers** track product documentation, README files, and manuals.
- **Students and solo creators** track college projects, portfolios, and study notes (`my-first-project`).

### How
Here is the basic lifecycle of using any VCS:
1. **Create or open a project folder** (for example, `my-first-project`).
2. **Tell the VCS to start tracking** that folder.
3. **Edit your files** as usual (for example, change `index.html`).
4. **Save a version (snapshot)** with a short note explaining what you changed.
5. **Repeat steps 3 and 4** as your project grows.
6. **Review history or undo mistakes** by inspecting older versions or switching back when needed.

### Real-life example
- **School project story:** Imagine you and three classmates are writing a 10-page college report. Without a VCS, you email `report.docx` back and forth, ending up with `report_aarav.docx`, `report_priya_final.docx`, and `report_FINAL_USE_THIS.docx`. On submission night, someone accidentally deletes Chapter 3 and saves over the file. With a VCS, everyone works on the same `report` file, saves checkpoints with notes like `"Added Chapter 3 diagrams"`, and can restore Chapter 3 in seconds if anything goes wrong.
- **Software team example:** A team builds a small website (`my-first-project`). One developer updates the heading in `index.html` while another fixes colors in `style.css`. A VCS records both changes separately with author names, timestamps, and messages. When a typo breaks the homepage, the team opens the history, finds the exact version that introduced the typo, and restores the working line.

### Commands
This topic explains the core concept behind version control. There are no commands to run yet—you will install and run your first commands in **Topic 5**.

### Common mistakes and fixes
- **Mistake:** Thinking "Ctrl+Z (Undo)" is version control.
  **Fix:** Undo only works while the editor is open and usually forgets history after you close the app. Use a VCS to keep permanent, labeled history across days and computers.
- **Mistake:** Saving dozens of backup folders like `my-first-project-backup1`, `my-first-project-old`.
  **Fix:** Keep one project folder (`my-first-project`) and let the VCS store all past versions cleanly.
- **Mistake:** Thinking a VCS is only for giant companies or coding experts.
  **Fix:** Even a one-person project with two files (`index.html` and `notes.txt`) benefits immediately from version history.

### Questions and Answers

#### Basic
1. **Q: What does VCS stand for?**
   **A:** VCS stands for **Version Control System**. It is software that tracks and saves changes to your files over time.

2. **Q: Why should I stop naming files `project_final_v2_new.html`?**
   **A:** Manual names become messy and confusing fast. A VCS keeps one clean file name (like `index.html`) and quietly remembers every previous version with notes and dates.

3. **Q: Who can use a Version Control System?**
   **A:** Anyone who works with files that change over time—developers, DevOps engineers, testers, writers, data analysts, and students working on solo or group projects.

#### Intermediate
4. **Q: What information does a VCS typically store for each saved version?**
   **A:** It stores the file changes (or snapshot), a unique ID, the author's name and email, the date and time, and a short message explaining why the change was made.

5. **Q: How is a VCS different from simply copying a folder to Google Drive or a USB drive?**
   **A:** Copying a folder only stores a backup of the files at that moment. A VCS tracks exact line-by-line changes, tells you *who* changed *what* and *why*, handles multiple people editing at the same time, and lets you switch between versions cleanly.

6. **Q: What is the difference between a regular folder and a repository?**
   **A:** A regular folder only holds your current files. A repository is a folder managed by a VCS so it also stores the complete history of changes inside a hidden tracking folder.

#### Advanced
7. **Q: Scenario: Your team has a website that worked yesterday, broke today, and nobody admits changing anything. How does a VCS solve this?**
   **A:** You inspect the VCS history log to list every change made since yesterday, check the exact line-by-line differences, identify the exact version that introduced the bug, and restore the working state without guessing.

8. **Q: Scenario: A manager says, "We are only two developers. We don't need a VCS yet." How would you answer?**
   **A:** Even one developer breaks code, forgets why a line changed, or needs to revert a bad edit. With two developers, the risk of overwriting each other's files rises immediately. Setting up a VCS takes minutes and prevents lost work from day one.

9. **Q: Scenario: You only store images and large video files. Is a standard VCS always the right tool?**
   **A:** Standard VCS tools work best for text files (code, HTML, CSS, configs, notes) because they can compare lines easily and compress changes. Very large binary files (videos, huge archives) make repositories slow and bulky, so teams store those in cloud storage or special extensions (like Git LFS) instead.

---

## 2. Types of Version Control Systems

### Definition
Version Control Systems come in **three main types**: **Local**, **Centralized**, and **Distributed**.
They differ in *where* the project history is stored and *how* people share changes with each other.
Knowing these three types explains why modern teams overwhelmingly choose Distributed systems like Git.

### What
1. **Local Version Control System (LVCS)**
   - Stores all versions inside a database on **your own computer only**.
   - Example tool: **RCS** (Revision Control System) or simple local snapshot folders.
   - No central server and no built-in way to share with teammates.

   ```text
   +----------------------------------+
   |          Your Computer           |
   |  +----------------------------+  |
   |  |  Working Files (index.html)|  |
   |  +-------------+--------------+  |
   |                | save version    |
   |                v                 |
   |  +----------------------------+  |
   |  |   Local Version Database   |  |
   |  |  (v1, v2, v3 history here) |  |
   |  +----------------------------+  |
   +----------------------------------+
   ```

2. **Centralized Version Control System (CVCS)**
   - Stores the full history on **one single central server**.
   - Every developer connects to that server to grab the latest files and send their changes.
   - You usually only have the *latest* working copy on your laptop—not the full history.
   - Examples: **SVN** (Subversion), **CVS** (Concurrent Versions System), **Perforce**.

   ```text
             +--------------------------+
             |      Central Server      |
             |  (FULL History: v1..v99) |
             +------------+-------------+
                 ^        ^        ^
        checkout/|        |        |\checkout/
          commit |        |        | commit
                 v        v        v
          +---------+ +---------+ +---------+
          | Dev A   | | Dev B   | | Dev C   |
          | Laptop  | | Laptop  | | Laptop  |
          | (files) | | (files) | | (files) |
          +---------+ +---------+ +---------+
   ```

3. **Distributed Version Control System (DVCS)**
   - Every developer has a **full copy (clone)** of the entire repository—including the **entire history**—right on their own computer.
   - There is usually also a shared remote server (like GitHub or GitLab) so teams can exchange updates, but the server is *not* the only place holding history.
   - Examples: **Git**, **Mercurial** (`hg`).

   ```text
             +--------------------------+
             |      Remote Server       |
             |  (FULL History: v1..v99) |
             +------------+-------------+
                 ^        ^        ^
            push/|        |        |\push/
            pull |        |        | pull
                 v        v        v
        +------------+ +------------+ +------------+
        |   Dev A    | |   Dev B    | |   Dev C    |
        | FULL Repo  | | FULL Repo  | | FULL Repo  |
        | (v1..v99)  | | (v1..v99)  | | (v1..v99)  |
        +------------+ +------------+ +------------+
   ```

#### Comparison Table: Local vs Centralized vs Distributed VCS

| Feature | Local VCS | Centralized VCS (CVCS) | Distributed VCS (DVCS) |
| :--- | :--- | :--- | :--- |
| **Where history is stored** | Only on your own computer | On one single central server | On every developer's computer (and usually a shared server too) |
| **Offline work** | Yes (save versions locally) | Very limited / No (most actions need the server) | Yes (save versions, view history, compare files completely offline) |
| **Speed** | Fast (everything is local) | Slower (must talk to the server over the network) | Very fast (almost all daily work happens on your own disk) |
| **Risk of data loss** | High (if your laptop dies, all history is gone) | High if the central server crashes without a backup (single point of failure) | Very low (every teammate's laptop acts as a full backup of history) |
| **Examples** | RCS, manual patch databases | SVN (Subversion), CVS, Perforce | Git, Mercurial |

### Why
Each type evolved to solve the weakness of the one before it:
- **Without Centralized VCS** (using only Local VCS), teams could not safely collaborate on the same project. Sharing changes meant sending files manually, and a broken hard drive wiped out everything.
- **Without Distributed VCS** (using only Centralized VCS), teams faced a **single point of failure**: if the central server went down for two hours, nobody could save a version or inspect history. If the server disk failed with a bad backup, the company could lose years of history. Working on a train or with weak internet was also painful.
- Distributed VCS solves all of those issues by giving every developer a fast, complete, offline-capable copy of the history.

### Where it is used
- **Local VCS:** Rarely used directly in modern teams, though the idea survives inside personal backup tools and IDE "Local History" features.
- **Centralized VCS (SVN, Perforce):** Still used in some older enterprise codebases and in industries with huge binary assets (for example, large video game studios often use Perforce to lock and manage massive 3D art files).
- **Distributed VCS (Git, Mercurial):** Used by almost all modern software, web, mobile, cloud, and DevOps teams worldwide.

### How
How teams pick a VCS type:
1. Check if the project is **solo with zero sharing needs** (rarely recommended long-term—still better to use Git).
2. Check if the project contains **massive unmergeable binary files** (like multi-gigabyte game assets where file locking matters—some studios choose Perforce).
3. For **code, scripts, websites, configs, and normal teamwork**, choose a **Distributed VCS** (usually Git).
4. Set up a shared remote server later (previewed on Day 2) so everyone can back up and combine their work.

### Real-life example
- **Shared recipe story:**
  - *Local VCS:* Grandma keeps a single handwritten recipe notebook on her kitchen shelf. If the kitchen floods, every past version of the family recipe is lost.
  - *Centralized VCS:* The family puts one master recipe binder inside the town library. Anyone can visit to read today's page or add a note, but if the library closes for repairs—or loses power—nobody can save a new recipe update.
  - *Distributed VCS:* Every cousin has a complete photocopy of the entire recipe binder at home, showing every version ever tried. Even if the library closes, you can still test changes and record new versions at home, then sync with the family when the library reopens.
- **Software team example:** A team of 10 engineers builds `my-first-project` while traveling to a client office. With SVN (Centralized), they cannot save versions or check old commits on the airplane without Wi-Fi. With Git (Distributed), every engineer commits changes, reads logs, and checks diffs offline during the flight, then shares their updates once connected to the internet.

### Commands
This topic compares VCS architectures conceptually. There are no commands to run here—we will use a Distributed VCS (Git) starting in **Topic 5**.

### Common mistakes and fixes
- **Mistake:** Thinking "Centralized" means better security and "Distributed" means messy chaos with no main copy.
  **Fix:** Teams using Git still agree on one official shared server (like GitHub or GitLab) as the "source of truth." The difference is that everyone *also* has full local history for speed and safety.
- **Mistake:** Assuming you cannot collaborate with a Distributed VCS without constant internet.
  **Fix:** You can work locally and offline for hours or days, make many commits, and share them only when you reconnect.
- **Mistake:** Confusing the *category* ("Distributed VCS") with the *tool* ("Git").
  **Fix:** Distributed VCS is the concept/category; Git and Mercurial are specific tools built using that concept.

### Questions and Answers

#### Basic
1. **Q: What are the three types of Version Control Systems?**
   **A:** Local VCS, Centralized VCS (CVCS), and Distributed VCS (DVCS).

2. **Q: Give two examples of Centralized VCS and two examples of Distributed VCS.**
   **A:** Centralized: **SVN (Subversion)**, **CVS**, or **Perforce**. Distributed: **Git** and **Mercurial**.

3. **Q: Which type of VCS is Git?**
   **A:** Git is a **Distributed Version Control System (DVCS)**.

#### Intermediate
4. **Q: What is the "single point of failure" problem in a Centralized VCS?**
   **A:** Because all history sits on one central server, if that server crashes or loses network connectivity, nobody can commit changes or view old history—and if its disk fails without backups, all project history can be lost.

5. **Q: Why is a Distributed VCS usually faster than a Centralized VCS for daily operations?**
   **A:** Operations like checking history, comparing files, and saving versions happen directly on your own computer's hard drive instead of traveling back and forth across a network to a central server.

6. **Q: Can you save versions while offline in SVN versus Git?**
   **A:** In SVN (Centralized), you normally cannot commit without connecting to the central server. In Git (Distributed), you can commit, view logs, and compare changes completely offline because the full repository lives on your computer.

#### Advanced
7. **Q: Scenario: Your company's central GitHub server crashes and its disk is corrupted. Does your team lose the project history?**
   **A:** Not as long as at least one developer has an up-to-date local clone. Because Git is distributed, every developer's computer holds the full commit history, so you can restore the server from a teammate's copy.

8. **Q: Scenario: A game studio stores thousands of 500 MB binary texture files and needs artists to lock a file so only one person edits it at a time. Which VCS type is often chosen and why?**
   **A:** Many game studios still use a Centralized VCS like **Perforce** because copying full multi-gigabyte binary histories to every laptop is impractical, and centralized servers make strict exclusive file locking easy.

9. **Q: Scenario: An interviewer asks, "If everyone has a copy in a Distributed VCS, how does a team decide which version is official?"**
   **A:** Even though every copy is technically equal in Git, teams agree by convention to treat one shared remote repository (hosted on GitHub, GitLab, or Bitbucket) as the official central copy where approved changes are merged.

---

## 3. What is Git?

### Definition
**Git** is a free, open-source, **Distributed Version Control System** that tracks changes in files quickly and safely.
It was created in **2005 by Linus Torvalds** (the creator of Linux) to help manage the massive Linux kernel project.
Today, Git is the world's standard tool for tracking code and collaborating in software and DevOps teams.

### What
#### Short History of Git
Before 2005, developers building the **Linux kernel** (the core of the Linux operating system) used a commercial VCS tool called **BitKeeper**. In April 2005, the free-of-charge relationship between BitKeeper's company and the Linux community ended. Linus Torvalds decided to build a new VCS with strict goals:
- **Very fast** (even on huge projects with thousands of files)
- **Simple design**
- **Fully distributed** (no dependency on one central server)
- **Strong protection against corrupted or secretly altered data** (using cryptographic hashes)
- **Easy parallel work** (creating and combining separate lines of work, called **branches**)

Git was born in April 2005 and quickly grew from a Linux tool into the most widely used VCS on Earth.

#### Main Features of Git
- **Distributed:** Every developer gets the full project history locally.
- **Snapshots, not just diffs:** Conceptually, each saved version captures a snapshot of how your files look at that moment (unchanged files are simply linked to avoid wasting space).
- **Speed:** Almost every operation runs locally and finishes in milliseconds.
- **Data integrity:** Every file and saved version gets a unique fingerprint (a **SHA-1/SHA-256 hash**, normally a 40-character SHA-1 ID like `9d76ed6d94bd0aa44811306c7c7d183991e81815`). If even one letter changes by accident, Git detects it.
- **Lightweight branching:** You can safely try new ideas on separate lines of work without breaking the main project.
- **Staging area:** Git lets you choose *exactly* which edits go into the next saved version before saving it.
- **Free and open-source:** Runs on Windows, Linux, and macOS.

#### Git vs GitHub vs GitLab vs Bitbucket
Beginners very often mix up **Git** with **GitHub**. They are *not* the same thing!
- **Git** is the **tool** installed on your computer.
- **GitHub**, **GitLab**, and **Bitbucket** are **websites (hosting platforms)** that store Git repositories in the cloud and add team features (code reviews, issue tracking, automation pipelines).

| Feature | Git | GitHub | GitLab | Bitbucket |
| :--- | :--- | :--- | :--- | :--- |
| **What it is** | Distributed VCS software (command-line tool) | Cloud hosting platform for Git repositories (owned by Microsoft) | Cloud & self-hosted DevOps platform for Git (GitLab Inc.) | Cloud & enterprise hosting platform for Git (owned by Atlassian) |
| **Where it runs** | On your local computer (offline & online) | On the web (GitHub.com) or Enterprise servers | On the web (GitLab.com) or your own company server | On the web (Bitbucket.org) or Data Center |
| **Needs internet?** | No (for local work) | Yes (to access hosted repos) | Yes (to access hosted repos) | Yes (to access hosted repos) |
| **Requires Git?** | It *is* Git | Yes (uses Git underneath) | Yes (uses Git underneath) | Yes (uses Git underneath) |
| **Main strength** | Tracking history, branching, committing, diffing locally | Huge open-source community, GitHub Actions, Copilot integrations | All-in-one DevOps lifecycle (built-in CI/CD, security, strong self-hosting) | Tight integration with Atlassian Jira and Confluence |
| **Cost** | Completely free & open-source | Free tier + paid plans | Free tier + paid plans | Free tier (small teams) + paid plans |

> **Easy memory trick:** Git is like **your camera** (it takes and stores photos locally). GitHub, GitLab, and Bitbucket are like **photo-sharing websites** (places where you upload your photos so friends and teammates can view and comment on them).

### Why
Without Git (or a modern tool like it):
- Large teams struggle to combine work from hundreds of people editing simultaneously.
- You cannot easily experiment with a new feature in isolation and discard it if it fails.
- You have no mathematical guarantee (checksum/hash) that your saved files were not silently corrupted.
- Every cloud platform (GitHub, GitLab, Bitbucket) expects you to know Git first.

### Where it is used
- **Almost every tech job** expects basic Git knowledge: Software Developers, DevOps/SRE Engineers, Cloud Engineers, QA Automation Engineers, Data Engineers, and ML Engineers.
- **Open-source communities** coordinate thousands of contributors worldwide using Git + GitHub/GitLab.
- **Companies of every size**—from 2-person startups to Fortune 500 enterprises—store application code and automation scripts in Git.
- **Student portfolios** use Git locally and publish projects on GitHub to show recruiters during interviews.

### How
How Git fits into a beginner's journey:
1. **Install Git** on your computer (covered in Topic 5).
2. **Tell Git who you are** using configuration (covered in Topic 6).
3. **Initialize a repository** inside `my-first-project` (covered in Topic 7).
4. **Track and save changes** daily with `status`, `add`, `commit`, `log`, and `diff` (covered in Topic 8).
5. **Connect to a hosting platform** like GitHub, GitLab, or Bitbucket later (previewed in Day 2) to share your work online.

### Real-life example
- **Game save points story:** Think of playing a long video game. Git is the save-game system built right into your console—it works offline, saves fast snapshots of your progress, and lets you reload an older save if your character loses a boss fight. GitHub is like uploading your game save to the cloud so your friend in another city can download it and inspect your progress.
- **Software team example:** A team tracks `my-first-project` with Git on each developer's laptop. Aarav edits `index.html` and saves commits locally using Git. At the end of the day, Aarav uploads those commits to **GitHub** (or **GitLab** or **Bitbucket**) so teammates can review them and combine them into the shared website.

### Commands
This topic introduces Git and explains how it differs from GitHub, GitLab, and Bitbucket. There are no commands to run yet—you will install Git in **Topic 5**.

### Common mistakes and fixes
- **Mistake:** Saying "I pushed my files to Git" when you mean GitHub/GitLab/Bitbucket.
  **Fix:** Say "I committed my changes with **Git**" (local) and "I pushed my commits to **GitHub** (or GitLab/Bitbucket)" (remote website).
- **Mistake:** Thinking you need to create a GitHub account before you can even use Git.
  **Fix:** You can install Git and do everything in Day 1 locally on your laptop with zero internet and zero accounts.
- **Mistake:** Thinking Git is only a command-line tool and cannot work with visual apps.
  **Fix:** Tools like VS Code and GitHub Desktop have buttons for Git, *but* learning the terminal commands first helps you understand what those buttons actually do—and works on remote Linux servers that have no mouse or screen!

### Questions and Answers

#### Basic
1. **Q: Who created Git and in what year?**
   **A:** **Linus Torvalds** created Git in **2005**.

2. **Q: Is Git the same as GitHub?**
   **A:** No. **Git** is the version control tool installed on your computer. **GitHub** is a website/cloud platform that hosts Git repositories online and adds collaboration tools.

3. **Q: Is Git free to use?**
   **A:** Yes. Git is completely free and open-source software.

#### Intermediate
4. **Q: Why did Linus Torvalds create Git?**
   **A:** In 2005, the free arrangement for BitKeeper (the tool previously used for the Linux kernel) ended. Linus needed a replacement that was fast, distributed, simple, good at branching, and protected against data corruption.

5. **Q: Name two alternatives to GitHub for hosting Git repositories.**
   **A:** **GitLab** and **Bitbucket** (other options include Azure Repos and self-hosted Gitea).

6. **Q: How does Git make sure a saved file or history record has not been silently corrupted?**
   **A:** Git computes a unique cryptographic checksum (hash) for stored objects and commits. If even one character changes unexpectedly, the hash no longer matches and Git catches the corruption.

#### Advanced
7. **Q: Scenario: In an interview, a recruiter asks, "We don't allow company code on GitHub.com. Can we still use Git?" How do you answer?**
   **A:** Yes! Git works entirely locally or on private company networks without GitHub.com. Companies with strict privacy rules can host Git internally using **self-hosted GitLab**, **GitHub Enterprise Server**, **Bitbucket Data Center**, or a private Linux server.

8. **Q: Scenario: A teammate installs GitHub on their browser and asks why `git --version` fails in their terminal. What is wrong?**
   **A:** GitHub is only a website—it does not install the Git tool on your laptop. They need to install the **Git** software on their computer first (see Topic 5).

9. **Q: Scenario: Your team already uses Jira and Confluence for project tracking. Which Git hosting platform might integrate most naturally, and why?**
   **A:** **Bitbucket**, because it is built by Atlassian (the same company that makes Jira and Confluence) and integrates directly with tickets, branches, and wiki pages—though GitHub and GitLab can also connect to Jira with plugins/integrations.

---

## 4. How Git Works: The Three Areas

### Definition
Git organizes your local project into **three areas**: the **Working Directory**, the **Staging Area (Index)**, and the **Local Repository**.
Changes move step by step from your editable files → into the staging area → and finally into permanent saved history.
Every file in your project sits in one of four states: **untracked**, **modified**, **staged**, or **committed**.

### What
Understanding these three areas is the single biggest "aha!" moment for learning Git:

1. **Working Directory (Working Tree)**
   - The normal project folder you see on your computer (for example, `my-first-project`).
   - This is where you open, create, edit, and delete files (`index.html`, `notes.txt`, `style.css`).

2. **Staging Area (also called the Index)**
   - A temporary "waiting room" or "packing box" inside Git.
   - Here you place *only* the specific changes you want to include in your **next** saved snapshot.
   - Technically, it is stored in a file called `.git/index`.

3. **Local Repository (`.git` folder)**
   - The permanent history database stored inside the hidden `.git` folder of your project.
   - Once changes are committed here, Git permanently records a snapshot (a **commit**) with a unique ID, author, timestamp, and message.

*(Preview of a later day:)* Later, in Day 2, you will also learn about a **fourth place**: the **Remote Repository**—a copy of your repository hosted online (on GitHub, GitLab, or Bitbucket). You use `git push` to upload your local commits there and `git pull` to bring teammates' commits back down. For Day 1, everything stays safely on your own computer!

#### Diagram: The Three Areas of Git

```text
+-------------------+     git add     +-------------------+    git commit    +-------------------+
| Working Directory | --------------> |   Staging Area    | ---------------> | Local Repository  |
|  (your editable   |                 |   (the "Index"    |                  |  (saved history   |
|  project files)   |                 |   packing box)    |                  |   inside .git/)   |
+-------------------+                 +-------------------+                  +-------------------+
                                                                                       |
                                                                      (Preview: Day 2) | git push /
                                                                                       v git pull
                                                                             +-------------------+
                                                                             | Remote Repository |
                                                                             | (GitHub / GitLab) |
                                                                             +-------------------+
```

#### The Four File States
As you work, each file in your project is in one of these states:

| State | Simple Meaning | Example in `my-first-project` |
| :--- | :--- | :--- |
| **Untracked** | A brand-new file that Git sees in your folder, **but is not tracking yet**. | You just created `notes.txt`, and you have not run `git add notes.txt` yet. |
| **Modified** | A file Git already tracks, **and you edited it**, but you have not staged the new edits yet. | You added a new line to `index.html` after your first commit. |
| **Staged** | You marked this file (or edit) with `git add` so it is **ready to go into the next commit**. | You ran `git add index.html`, waiting to run `git commit`. |
| **Committed** | The snapshot is **safely stored** in your Local Repository, with no unsaved edits left. | You ran `git commit -m "Add homepage heading"`, and `index.html` matches the last commit. |

```text
New file created -----> [ Untracked ]
                             |
                         git add
                             v
[ Committed ] <--------- [ Staged ] <--------- [ Modified ]
      |                  git commit    git add      ^
      |                                             |
      +------------ edit the file ------------------+
```

### Why
Beginners often ask: *"Why do I need a Staging Area? Why not just save straight to history in one step?"*
Think of what goes wrong without it:
- **Messy commits:** Suppose you fixed a typo in `index.html` *and* started an unfinished experiment in `style.css`. Without a staging area, you would be forced to commit both together—making history confusing and hard to undo.
- **Accidental uploads:** You might save half-finished work or a scratch file like `notes.txt` by mistake.

With the Staging Area, you can carefully pick *only* `index.html` to commit now with the message `"Fix heading typo"`, while keeping your unfinished `style.css` edits in the Working Directory until they are ready.

### Where it is used
Every single Git workflow uses the three areas:
- **Solo developers** review staged changes before saving clean checkpoints.
- **Team developers** group related edits into clean, focused commits so reviewers can read them easily.
- **DevOps engineers** verify configuration files before committing them to trigger automated deployments.

### How
Follow this mental loop every time you work:
1. Edit files in your **Working Directory** (files become *untracked* or *modified*).
2. Check what changed (using `git status` and `git diff` in Topic 8).
3. Stage the exact changes you want using `git add` (files move to the **Staging Area** and become *staged*).
4. Save the snapshot using `git commit` (changes move into the **Local Repository** and become *committed*).
5. Repeat whenever you finish another small, meaningful piece of work.

### Real-life example
- **Packing a moving box (or shopping cart) story:**
  - Your house (or store aisle) is the **Working Directory**—lots of items sitting around.
  - A cardboard moving box (or shopping cart) is the **Staging Area**—you carefully pick *only* the items you want to pack for this trip.
  - Sealing the box with tape, writing a label on it, and loading it onto the truck is the **Local Repository** (`git commit`). You can seal Box #1 ("Kitchen cups") even while your bedroom items stay unpacked on the floor.
- **Software team example:** Aarav edits both `index.html` (ready to save) and `style.css` (half-done) inside `my-first-project`. Aarav runs `git add index.html` to put only `index.html` into the Staging Area, then commits it with `"Update Day 1 intro text"`. The unfinished `style.css` remains safely in the Working Directory for the next commit.

### Commands
This topic explains the mental model behind `git add` and `git commit`. You will see full command syntax, runnable examples, outputs, and flags tables for all daily commands in **Topic 8**.

### Common mistakes and fixes
- **Mistake:** Editing a file *after* running `git add`, then committing and wondering why the latest edit is missing.
  **Fix:** `git add` stages the file *as it looked at that moment*, not future edits. Run `git add` again after editing so the Staging Area gets the newest version.
- **Mistake:** Assuming saving a file in your editor (Ctrl+S) commits it to Git.
  **Fix:** Ctrl+S only saves to the **Working Directory**. You still need `git add` and `git commit` to record it in Git history.
- **Mistake:** Thinking "staged" means "saved permanently in history."
  **Fix:** Staged files are only waiting in the Staging Area. They are *not* permanently saved as a commit until you run `git commit`.

### Questions and Answers

#### Basic
1. **Q: What are the three main local areas in Git?**
   **A:** The **Working Directory**, the **Staging Area (Index)**, and the **Local Repository**.

2. **Q: Which command moves changes from the Working Directory to the Staging Area?**
   **A:** `git add` (for example, `git add index.html`).

3. **Q: Which command moves changes from the Staging Area to the Local Repository?**
   **A:** `git commit` (for example, `git commit -m "Add homepage heading"`).

#### Intermediate
4. **Q: What is the difference between an `untracked` file and a `modified` file?**
   **A:** An **untracked** file is a new file Git has never committed before. A **modified** file is a file Git already knows about from a previous commit, and its content has changed since that commit.

5. **Q: Why does Git include a Staging Area instead of committing directly from the Working Directory?**
   **A:** It lets you carefully pick and group specific changes for each commit. You can commit finished changes now and leave half-finished edits in your Working Directory for later.

6. **Q: What is another name for the Staging Area, and where does Git keep it?**
   **A:** It is also called the **Index**, and Git stores it in the file `.git/index` inside your repository.

#### Advanced
7. **Q: Scenario: You edit `index.html`, run `git add index.html`, then notice a typo, fix the typo in `index.html`, and immediately run `git commit -m "Update page"`. Does the commit contain the typo fix?**
   **A:** No! The commit only saves what was in the **Staging Area** when you ran `git add`. The typo fix is still sitting in your Working Directory as a *modified* change. You must run `git add index.html` again and make another commit (or amend the commit if it has not been pushed).

8. **Q: Scenario: You see a file listed in BOTH "Changes to be committed" and "Changes not staged for commit" in `git status`. How is that possible?**
   **A:** You ran `git add` on the file (putting version A in the Staging Area), and then you edited the file again without staging it (leaving version B in the Working Directory). So the file is simultaneously *staged* (for version A) and *modified* (for version B).

9. **Q: Scenario: How does a Remote Repository fit into the three-area picture?**
   **A:** A Remote Repository (covered in Day 2) is a *separate* copy of your Local Repository stored on a server like GitHub, GitLab, or Bitbucket. You still work through the three local areas first, and only share completed commits with the remote when you run `git push`.

---
## 5. Install Git and Verify (Windows, Amazon Linux, Ubuntu, Red Hat Enterprise Linux)

### Definition
Before using Git, you must install the Git program on your computer or cloud server and confirm your terminal can find it.
Different operating systems use different installation tools (an installer or `winget` on Windows, `apt` on Ubuntu, `dnf` on Amazon Linux 2023 and RHEL 8+, and `yum` on Amazon Linux 2).
After installing, verifying the version and file path proves Git is ready to use.

### What
A **terminal** (also called a command line, PowerShell, Command Prompt, or shell) is a text window where you type commands for your computer. A **package manager** (`winget`, `apt`, `dnf`, `yum`) is like an "app store for the terminal"—it downloads, installs, and updates software from trusted official sources.

Two tiny words appear constantly in Linux install commands:
- **`sudo`**: Short for **SuperUser DO**. It runs a single command with administrator (root) permission. Normal users cannot install system-wide software without `sudo`.
- **`-y`**: Short for **yes**. It automatically answers "Yes" to confirmation prompts such as `"Is this ok [y/N]?"` so the installation proceeds without waiting for you to press `y`. (Use `-y` carefully when upgrading or removing packages, because it skips asking you to review what will change.)

### Why
Without installing Git properly (and making sure it is on your system `PATH`—the list of folders your terminal searches when you type a command):
- Typing `git` fails with errors like `"git is not recognized"` or `"command not found"`.
- Code editors like VS Code cannot show Git history or commit buttons.
- You cannot follow tutorials, clone team projects, or manage servers in DevOps jobs.

### Where it is used
- **Windows laptops:** Very common for students, web developers, and office laptops.
- **Ubuntu Linux:** Popular for developer laptops, classrooms, WSL (Windows Subsystem for Linux), and cloud servers.
- **Amazon Linux 2023 & Amazon Linux 2:** Widely used on AWS EC2 cloud servers in DevOps and cloud engineering jobs.
- **Red Hat Enterprise Linux (RHEL) 8+:** Widely used in banks, healthcare, telecom, and large enterprise servers.

### How
Follow the general 5-step process on every operating system:
1. **Check if Git is already installed** (`git --version`).
2. **Update the package list** (on Linux, so your system knows the latest available version).
3. **Install Git** using the official installer or package manager for your OS.
4. **Verify the installation** (`git --version`) — restart your terminal on Windows if needed.
5. **Check where Git is installed** (`where.exe git` on Windows or `which git` on Linux).

### Real-life example
- **School project story:** Before your classmates can write a group report, everyone installs the same word processor app on their own laptop and opens it once to make sure it launches properly. If one friend skips installation, they cannot open or edit the group files.
- **Software team example:** A new DevOps fresher joins a company on Day 1. Their laptop runs **Windows**, their practice VM runs **Ubuntu**, and the production AWS servers run **Amazon Linux 2023** and **RHEL 9**. Knowing how to verify and install Git on all four systems gets them productive on every machine within minutes.

### Commands

#### Windows

You have **two official options** on Windows:

**Option A: Official Installer from `git-scm.com`**
1. Open your browser and go to **https://git-scm.com/download/win**.
2. Download the **64-bit Git for Windows Setup** installer (`.exe` file).
3. Double-click the downloaded file and click **Next** through the wizard. For beginners, the default choices work well—just pay attention to two screens:
   - *Default editor:* You can pick **Visual Studio Code** (if installed) or **Nano** instead of Vim, which is friendlier for beginners.
   - *Adjusting your PATH environment:* Keep the recommended option (**"Git from the command line and also from 3rd-party software"**) so Git works in PowerShell, Command Prompt, and VS Code.
   - *Line ending conversions:* Keep **"Checkout Windows-style, commit Unix-style line endings"** (`core.autocrlf = true`).
4. Click **Install**, then **Finish**.
5. **Close and reopen** PowerShell or Command Prompt (it also installs **Git Bash**, a Linux-style terminal for Windows).

**Option B: Install using `winget` (Windows Package Manager)**

1. **Check if Git is already installed**
   - Syntax: `git --version`
   - Meaning: `git` = the Git program; `--version` = asks Git to print its installed version number.
   ```powershell
   git --version
   ```
   Verified output on our Windows machine (Git 2.56.1.windows.1):
   ```text
   git version 2.56.1.windows.1
   ```
   *(If Git is not installed yet, you will see an error saying `'git' is not recognized`.)*

2. **Install Git using `winget`** (no separate package-list update needed, as `winget` refreshes automatically)
   - Syntax: `winget install --id Git.Git -e --source winget`
   - Meaning: `winget` = Windows Package Manager; `install` = download and install a program; `--id Git.Git` = exact official package ID for Git; `-e` = exact match for that ID; `--source winget` = install specifically from the official `winget` repository.
   ```powershell
   winget install --id Git.Git -e --source winget
   ```
   Sample output:
   ```text
   Found Git [Git.Git] Version 2.x.x
   This application is licensed to you by its owner.
   Microsoft is not responsible for, nor does it grant any licenses to, third-party packages.
   Downloading https://github.com/git-for-windows/git/releases/...
   Successfully verified installer hash
   Starting package install...
   Successfully installed
   ```

   | Flag | Meaning | Example | When to use |
   | :--- | :--- | :--- | :--- |
   | `--id` | Installs the package with the exact identifier | `winget install --id Git.Git` | To avoid accidentally installing the wrong app with a similar name |
   | `-e` | Exact match (case-sensitive) for the ID | `winget install --id Git.Git -e` | Always pair with `--id` for safety |
   | `--source` | Chooses which catalog to download from | `--source winget` | To install strictly from the official `winget` source |

   *(Warning: Installing system software changes programs on your computer—make sure you run `winget` only with trusted official IDs like `Git.Git`.)*

3. **Close and reopen PowerShell, then verify Git version**
   ```powershell
   git --version
   ```
   Verified output on our Windows machine:
   ```text
   git version 2.56.1.windows.1
   ```

4. **Check where Git is installed (`where.exe git`)**
   - Syntax: `where.exe git`
   - Meaning: `where.exe` = Windows tool that prints the full path of an executable command (we write `.exe` because in PowerShell plain `where` is an alias for `Where-Object`, *not* the path finder!); `git` = the program name to locate.
   ```powershell
   where.exe git
   ```
   Verified output on our Windows machine:
   ```text
   C:\Program Files\Git\bin\git.exe
   C:\Program Files\Git\cmd\git.exe
   ```

   | Flag | Meaning | Example | When to use |
   | :--- | :--- | :--- | :--- |
   | *(none)* | Prints every matching file path on `PATH` | `where.exe git` | To confirm PowerShell/CMD finds Git |

   *Two common Windows errors and fixes:*
   - **Error 1:** `git : The term 'git' is not recognized as the name of a cmdlet, function, script file, or operable program.`
     **Fix:** Close and reopen your terminal after installing. If it still fails, rerun the installer and ensure **"Git from the command line and also from 3rd-party software"** is selected (or add `C:\Program Files\Git\cmd` to your Windows `PATH` environment variable).
   - **Error 2:** `'winget' is not recognized` (older Windows 10 systems).
     **Fix:** Install **App Installer** from the Microsoft Store, or simply use **Option A** (download the official installer from `https://git-scm.com/download/win`).

---

#### Amazon Linux 2023 (`dnf`) and Amazon Linux 2 (`yum`)

Amazon Linux 2023 (AL2023) uses **`dnf`** as its default package manager. Older Amazon Linux 2 (AL2) uses **`yum`**. Check which version you are on with `cat /etc/os-release` if unsure.

**Amazon Linux 2023 (`dnf`)**

1. **Check if Git exists:**
   ```bash
   git --version
   ```
   Sample output (if not installed):
   ```text
   -bash: git: command not found
   ```

2. **Update package list and packages:**
   - Syntax: `sudo dnf update -y`
   - Meaning: `sudo` = run as administrator; `dnf` = package manager on AL2023; `update` = refresh metadata and update installed packages; `-y` = answer yes automatically to prompts.
   ```bash
   sudo dnf update -y
   ```
   Sample output:
   ```text
   Last metadata expiration check: 0:02:14 ago on Wed Dec 23 16:00:00 2026.
   Dependencies resolved.
   Nothing to do.
   Complete!
   ```
   > **Warning:** `sudo dnf update -y` automatically upgrades installed system packages without pausing to ask. On a production server, review updates before passing `-y`.

3. **Install Git:**
   - Syntax: `sudo dnf install git -y`
   - Meaning: `sudo` = run as administrator; `dnf` = package manager; `install` = download and install; `git` = package name; `-y` = auto-confirm installation.
   ```bash
   sudo dnf install git -y
   ```
   Sample output:
   ```text
   Installed:
     git-2.x.x-1.amzn2023.x86_64

   Complete!
   ```

   | Flag | Meaning | Example | When to use |
   | :--- | :--- | :--- | :--- |
   | `-y` | Automatically answers "yes" to prompts | `sudo dnf install git -y` | Automated scripts or when you are sure you want to install the named package |

4. **Verify version and check path:**
   - Syntax: `git --version` and `which git`
   - Meaning: `which` = Linux command that shows the exact folder path of the program that runs when you type `git`.
   ```bash
   git --version
   which git
   ```
   Sample output:
   ```text
   git version 2.x.x
   /usr/bin/git
   ```

   | Flag | Meaning | Example | When to use |
   | :--- | :--- | :--- | :--- |
   | `--version` | Shows installed Git version | `git --version` | Right after installing or when checking feature support (like Git 2.28+) |

**Amazon Linux 2 (`yum`)**

1. **Check if Git exists:**
   ```bash
   git --version
   ```
   Sample output (if not installed):
   ```text
   -bash: git: command not found
   ```

2. **Update package list and packages:**
   - Syntax: `sudo yum update -y`
   - Meaning: `sudo` = run as administrator; `yum` = package manager on Amazon Linux 2; `update` = refresh metadata and update packages; `-y` = auto-confirm.
   ```bash
   sudo yum update -y
   ```
   Sample output:
   ```text
   Loaded plugins: extras_suggestions, langpacks, priorities, update-motd
   No packages marked for update
   ```

   > **Warning:** Just like `dnf update -y`, running `sudo yum update -y` updates existing system packages immediately without asking.

3. **Install Git:**
   - Syntax: `sudo yum install git -y`
   - Meaning: `sudo` = run as administrator; `yum` = package manager; `install` = download and install; `git` = package name; `-y` = auto-confirm.
   ```bash
   sudo yum install git -y
   ```
   Sample output:
   ```text
   Installed:
     git.x86_64 0:2.x.x-1.amzn2

   Complete!
   ```

   | Flag | Meaning | Example | When to use |
   | :--- | :--- | :--- | :--- |
   | `-y` | Automatically answers "yes" to prompts | `sudo yum install git -y` | Quick installs when you know what package is being installed |

4. **Verify version and check path:**
   ```bash
   git --version
   which git
   ```
   Sample output:
   ```text
   git version 2.x.x
   /usr/bin/git
   ```
   *(Note: Older Amazon Linux 2 builds may ship an older Git version below 2.28—always check `git --version` before using `git init -b main`!)*

*Two common Amazon Linux errors and fixes:*
- **Error 1:** `Error: This command has to be run with superuser privileges (under the root user on most systems).`
  **Fix:** You forgot `sudo`. Rerun the command starting with `sudo` (for example, `sudo dnf install git -y`).
- **Error 2:** `Unable to find a match: git` or metadata/network timeout errors.
  **Fix:** Check that your EC2 instance has internet access (subnet/security group/NAT gateway), then refresh cache with `sudo dnf makecache` (AL2023) or `sudo yum clean all && sudo yum makecache` (AL2), and retry installing.

---

#### Ubuntu (`apt`)

Ubuntu uses **`apt`** (Advanced Package Tool). Note that on Ubuntu, **`apt update` only refreshes the list of available packages**—it does *not* upgrade installed programs.

1. **Check if Git exists:**
   ```bash
   git --version
   ```
   Sample output (if already installed or missing):
   ```text
   Command 'git' not found, but can be installed with:
   sudo apt install git
   ```

2. **Update the package list:**
   - Syntax: `sudo apt update`
   - Meaning: `sudo` = run as administrator; `apt` = Ubuntu's package manager; `update` = downloads the latest package catalog from Ubuntu servers so your system knows where to fetch Git.
   ```bash
   sudo apt update
   ```
   Sample output:
   ```text
   Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
   Get:2 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
   Reading package lists... Done
   Building dependency tree... Done
   ```

3. **Install Git:**
   - Syntax: `sudo apt install git -y`
   - Meaning: `sudo` = run as administrator; `apt` = Ubuntu package manager; `install` = download and install; `git` = package name; `-y` = auto-confirm.
   ```bash
   sudo apt install git -y
   ```
   Sample output:
   ```text
   Setting up git (1:2.x.x-1ubuntu1) ...
   Processing triggers for man-db ...
   ```

   | Flag | Meaning | Example | When to use |
   | :--- | :--- | :--- | :--- |
   | `-y` | Automatically answers "yes" to prompts | `sudo apt install git -y` | When you want a non-interactive install |

   *(Optional note: If you need the very latest Git release on Ubuntu, the official Git maintainers provide `sudo add-apt-repository ppa:git-core/ppa`, followed by `sudo apt update` and `sudo apt install git -y`.)*

4. **Verify version and check path:**
   ```bash
   git --version
   which git
   ```
   Sample output:
   ```text
   git version 2.x.x
   /usr/bin/git
   ```

*Two common Ubuntu errors and fixes:*
- **Error 1:** `E: Unable to locate package git`
  **Fix:** Your local package list is empty or outdated. Run `sudo apt update` first, then run `sudo apt install git -y` again.
- **Error 2:** `E: Could not get lock /var/lib/dpkg/lock-frontend`
  **Fix:** Another software updater is currently running in the background. Wait 30–60 seconds for it to finish, then rerun `sudo apt install git -y`. (Do not forcefully delete lock files.)

---

#### Red Hat Enterprise Linux 8 and Later (`dnf`)

RHEL 8, RHEL 9, and later use **`dnf`** as the standard package manager (from Red Hat's official AppStream repositories).

1. **Check if Git exists:**
   ```bash
   git --version
   ```
   Sample output (if not installed):
   ```text
   -bash: git: command not found
   ```

2. **Refresh metadata / update system (optional but recommended):**
   - Syntax: `sudo dnf check-update` (safe read-only check) or `sudo dnf update` (installs updates after asking)
   - Meaning: `sudo` = run as administrator; `dnf` = RHEL package manager; `check-update` = refreshes metadata and lists available updates without changing anything.
   ```bash
   sudo dnf check-update
   ```
   Sample output:
   ```text
   Updating Subscription Management repositories.
   Last metadata expiration check: 0:01:08 ago on Wed Dec 23 16:00:00 2026.
   ```

3. **Install Git:**
   - Syntax: `sudo dnf install git -y`
   - Meaning: `sudo` = run as administrator; `dnf` = RHEL package manager; `install` = download and install; `git` = package name; `-y` = auto-confirm.
   ```bash
   sudo dnf install git -y
   ```
   Sample output:
   ```text
   Updating Subscription Management repositories.
   Installed:
     git-2.x.x-1.el9.x86_64

   Complete!
   ```
   *(Optional: `sudo dnf install git-all -y` also installs extra docs and GUI helpers if you want them.)*

   | Flag | Meaning | Example | When to use |
   | :--- | :--- | :--- | :--- |
   | `-y` | Automatically answers "yes" to prompts | `sudo dnf install git -y` | Non-interactive install of the named package |

4. **Verify version and check path:**
   ```bash
   git --version
   which git
   ```
   Sample output:
   ```text
   git version 2.x.x
   /usr/bin/git
   ```

*Two common RHEL errors and fixes:*
- **Error 1:** `This system is not registered with an entitlement server. You can use subscription-manager to register.`
  **Fix:** RHEL needs an active Red Hat subscription to pull official packages. Ask your admin/DevOps lead or register with `sudo subscription-manager register` (Red Hat offers a free Developer Subscription for personal learning).
- **Error 2:** `Error: Unable to find a match: git` or disabled AppStream repo.
  **Fix:** Verify enabled repositories with `sudo dnf repolist`, ensure the AppStream repo is enabled, and retry `sudo dnf install git -y`.

---

#### Quick Summary of Verification Commands

| Command | OS | Purpose |
| :--- | :--- | :--- |
| `git --version` | All OSes | Checks whether Git is installed and displays its version |
| `where.exe git` | Windows (PowerShell / CMD) | Shows the full path to `git.exe` |
| `which git` | Linux (Amazon Linux, Ubuntu, RHEL) | Shows the full path to the `git` binary |

### Common mistakes and fixes
- **Mistake:** Forgetting to close and reopen PowerShell after installing Git on Windows, then thinking installation failed.
  **Fix:** Old terminal windows do not automatically reload the updated `PATH`. Close the terminal and open a fresh one, then run `git --version`.
- **Mistake:** Running `where git` in Windows PowerShell and seeing no output.
  **Fix:** In PowerShell, `where` is an alias for `Where-Object`. Always type **`where.exe git`** in PowerShell.
- **Mistake:** Running `apt install git` on Amazon Linux or RHEL, or `dnf install git` on Ubuntu.
  **Fix:** Match the package manager to your OS: Ubuntu → `apt`; Amazon Linux 2023 & RHEL 8+ → `dnf`; Amazon Linux 2 → `yum`.

### Questions and Answers

#### Basic
1. **Q: Which command verifies that Git is installed on every operating system?**
   **A:** `git --version`.

2. **Q: What does `sudo` mean in Linux install commands?**
   **A:** `sudo` stands for **SuperUser DO**. It runs a command with administrator (root) privileges, which are required to install system-wide software.

3. **Q: What does the `-y` flag do in `sudo apt install git -y` or `sudo dnf install git -y`?**
   **A:** It automatically answers "Yes" to confirmation prompts so the install proceeds without waiting for you to type `y`.

#### Intermediate
4. **Q: Which package manager does Ubuntu use, which does Amazon Linux 2023 use, and which does Amazon Linux 2 use?**
   **A:** Ubuntu uses **`apt`**, Amazon Linux 2023 uses **`dnf`**, and Amazon Linux 2 uses **`yum`**.

5. **Q: Why should you run `sudo apt update` before `sudo apt install git -y` on Ubuntu?**
   **A:** `sudo apt update` downloads the latest list of available packages from Ubuntu's servers. Without it, `apt` may not know where to find `git` or may fail with `Unable to locate package git`.

6. **Q: How do you find the exact path where Git is installed on Windows vs Linux?**
   **A:** On Windows PowerShell/CMD run `where.exe git`. On Linux run `which git`.

#### Advanced
7. **Q: Scenario: You installed Git using the official Windows installer, opened the *same* PowerShell window you already had open, and `git --version` says `'git' is not recognized`. What should you do first?**
   **A:** Close that PowerShell window and open a brand-new one so Windows loads the updated `PATH`. Then run `git --version` and `where.exe git`.

8. **Q: Scenario: On a brand-new RHEL 9 server, `sudo dnf install git -y` prints "This system is not registered with an entitlement server." How do you diagnose and fix it?**
   **A:** RHEL requires registration with Red Hat Subscription Management (or an internal company mirror/Satellite server) to access official AppStream repositories. Run `sudo subscription-manager register` (or ask your team's sysadmin for the internal repo config), then retry `sudo dnf install git -y`.

9. **Q: Scenario: You are writing an automated setup script for Amazon Linux 2 servers and need to create repos with branch name `main`. What version check should you keep in mind after installing Git?**
   **A:** Run `git --version` to verify whether Git is **2.28.0 or newer**. Older distributions (like default repos on older Amazon Linux 2) sometimes install Git below 2.28, where `git init -b main` and `init.defaultBranch` do not exist yet.

---

## 6. First-Time Git Configuration

### Definition
**Git configuration** means setting your personal identity and preferred default behaviors once after installing Git.
Git attaches your configured **name and email** to every commit you create so teammates know who made each change.
Settings are stored at three levels—**system**, **global**, and **local**—so you can control preferences for the whole machine, for yourself, or for one specific project.

### What
#### Important Settings for Beginners
- **`user.name`**: Your full name shown as the author on every commit (example: `"Aarav Sharma"`).
- **`user.email`**: Your email shown on every commit (example: `"aarav.sharma@example.com"`). On GitHub/GitLab, this links commits to your profile.
- **`init.defaultBranch`**: The name Git gives to the first branch of every new repository (commonly `main`). **Requires Git 2.28.0 or later.**
- **`core.editor`**: The text editor Git opens when it needs you to type a commit message (for example, `code --wait` for VS Code, or `nano` for beginners on Linux).
- **`core.autocrlf`**: Controls **line endings** (invisible characters that mark the end of a line in text files).
  - Windows ends lines with **CRLF** (`\r\n`).
  - Linux and macOS end lines with **LF** (`\n`).
  - Recommended values:
    - **On Windows:** `true` (converts LF → CRLF when checking files out to Windows, and CRLF → LF when committing so Linux teammates see clean LF).
    - **On Linux / macOS:** `input` (keeps LF on checkout, and quietly strips accidental CRLF → LF when committing).
- **Aliases (`alias.<short>`):** Custom shortcuts for long Git commands! For example, setting `alias.st status` lets you type `git st` instead of `git status`.

#### The Three Configuration Levels (and Which One Wins!)

Git checks configuration files from broadest to most specific. **The more specific level always overrides (wins over) the broader level:**

| Level | Flag | Scope (Who it affects) | Typical File Location | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **Local** | `--local` | Only **one** repository (`my-first-project`) | `<repo>/.git/config` | **Highest (wins!)** |
| **Global** | `--global` | All repositories for **your user account** | Linux: `~/.gitconfig` (or `~/.config/git/config`)<br>Windows: `C:\Users\<YourName>\.gitconfig` | Middle |
| **System** | `--system` | **Every user** on the computer | Linux: `/etc/gitconfig`<br>Windows: `C:\Program Files\Git\etc\gitconfig` | Lowest |

> **Easy rule to remember:** **Local beats Global, and Global beats System.** (And if you forget to pass a flag when writing a setting inside a repo, `git config` defaults to `--local`!)

### Why
Without configuring Git first:
- Your very first `git commit` stops with an error: `Author identity unknown — Please tell me who you are.`
- New repositories might start on `master` instead of your team's preferred `main` branch.
- Git might trap beginners inside **Vim** (a keyboard-only editor many beginners struggle to exit) instead of VS Code or Nano.
- Mixed Windows/Linux line endings (`CRLF` vs `LF`) can make `git diff` show *every single line* of a file as changed even when you only edited one word!

### Where it is used
- **Once on every new laptop or VM** using `--global`.
- **On shared CI/CD or classroom lab servers** by admins using `--system`.
- **When you need a different email for work vs personal projects** using `--local` inside your work repository.

### How
1. Set your global `user.name` and `user.email`.
2. Set `init.defaultBranch` to `main` (if your Git version is 2.28+).
3. Set a beginner-friendly `core.editor` (VS Code or Nano).
4. Set `core.autocrlf` appropriately for your OS (`true` on Windows, `input` on Linux).
5. Optionally add 1 or 2 useful aliases (like `git st` for `git status`).
6. Verify everything with `git config --list --show-origin`.

### Real-life example
- **School project story:** Every time you submit a homework sheet, you write your name and roll number at the top so the teacher knows it is yours. Setting `user.name` and `user.email` with `--global` stamps your name automatically on every homework checkpoint—and if one club project requires your club email, `--local` overrides it just for that folder.
- **Software team example:** Aarav uses his personal email (`aarav.sharma@example.com`) globally for college projects. When Aarav joins a company, he runs `git config --local user.email "aarav@company.com"` inside the company repository. Because **local overrides global**, work commits automatically show his work email while personal projects keep his personal email!

### Commands

#### 1. Set your name, email, default branch, editor, line endings, and alias

- **Syntax:** `git config [--system|--global|--local] <key> "<value>"`
- **Meaning:** `git` = Git program; `config` = read or write settings; `--global` = save in your user config file; `<key>` = setting name (like `user.name`); `"<value>"` = the value to save (wrap values with spaces in quotes).

Runnable example (Windows PowerShell):
```powershell
git config --global user.name "Aarav Sharma"
git config --global user.email "aarav.sharma@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global core.autocrlf true
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"
```

Runnable example (Linux — Ubuntu / Amazon Linux / RHEL):
```bash
git config --global user.name "Aarav Sharma"
git config --global user.email "aarav.sharma@example.com"
git config --global init.defaultBranch main
git config --global core.editor "nano"
git config --global core.autocrlf input
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"
```

Sample output:
```text
(No output means the command succeeded silently!)
```

*(Note: Setting `core.editor "code --wait"` requires VS Code installed and the `code` command on your `PATH`. The `--wait` flag tells Git to pause until you close the commit message tab in VS Code.)*

#### 2. List all settings and see which file each came from

- **Syntax:** `git config --list [--show-origin] [--system|--global|--local]`
- **Meaning:** `git config` = inspect settings; `--list` = display all active key-value pairs; `--show-origin` = print the exact file path where each setting is stored.

Runnable example (run inside `my-first-project`):
```bash
git config --list --show-origin --local
```
Verified output on our Windows machine (inside our scratch `my-first-project` repo, Git 2.56.1.windows.1):
```text
file:.git/config	core.repositoryformatversion=0
file:.git/config	core.filemode=false
file:.git/config	core.bare=false
file:.git/config	core.logallrefupdates=true
file:.git/config	core.symlinks=false
file:.git/config	core.ignorecase=true
file:.git/config	user.name=Aarav Sharma
file:.git/config	user.email=aarav.sharma@example.com
```

And to view **all** effective settings across system, global, and local:
```bash
git config --list --show-origin
```
Sample output:
```text
file:C:/Program Files/Git/etc/gitconfig	core.autocrlf=true
file:C:/Users/Aarav/.gitconfig	user.name=Aarav Sharma
file:C:/Users/Aarav/.gitconfig	user.email=aarav.sharma@example.com
file:C:/Users/Aarav/.gitconfig	init.defaultbranch=main
file:.git/config	user.email=aarav@company.com
```
*(Notice how the last line from `.git/config` overrides the global email when working inside that repo!)*

#### 3. Read one specific setting (`--get`)

- **Syntax:** `git config --get <key>`
- **Meaning:** `--get` = prints only the winning value for a single setting.

Runnable example:
```bash
git config --get user.name
```
Verified output on our Windows machine:
```text
Aarav Sharma
```

#### 4. Remove a setting (`--unset`)

- **Syntax:** `git config [--global|--local|--system] --unset <key>`
- **Meaning:** `--unset` = deletes the specified key from that config level.

Runnable example:
```bash
git config --global --unset alias.st
```
Sample output:
```text
(No output means the setting was removed.)
```

> **Warning:** `--unset` immediately removes that setting from the chosen config file (and `--unset-all` removes every duplicate entry for that key). Double-check the level flag (`--local` vs `--global`) before removing a setting.

#### 5. Read the official built-in manual (`git help config`)

- **Syntax:** `git help config`
- **Meaning:** `help` = opens Git's built-in documentation; `config` = the topic to read (every setting Git supports).

Runnable example:
```bash
git help config
```
Sample output:
```text
(On Windows, this opens the local HTML manual page in your web browser.
On Linux, it opens the terminal man page; press 'q' to quit and return to the prompt.)
```

#### Flags Table for `git config`

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `--system` | Read/write machine-wide config for all users | `git config --system --list` | Only when acting as a system admin (requires `sudo`/Admin) |
| `--global` | Read/write your personal user config | `git config --global user.name "Aarav"` | First-time setup for all your repos |
| `--local` | Read/write config inside the current repo's `.git/config` | `git config --local user.email "a@work.com"` | Project-specific overrides (must be inside a Git repo) |
| `--list` | Prints all config key-value pairs | `git config --list` | To inspect your current settings |
| `--show-origin` | Shows which file each setting comes from | `git config --list --show-origin` | To debug why a setting is unexpectedly overridden |
| `--get` | Prints the value of one specific key | `git config --get user.name` | Quick check or inside scripts |
| `--unset` | Deletes a single setting from a config file | `git config --global --unset alias.st` | To remove a typo or an alias you no longer want |

*(Tip: Git accepts the lowercase or camelCase key names in `--list` output—for example, `init.defaultBranch` may display as `init.defaultbranch`.)*

### Common mistakes and fixes
- **Mistake:** Forgetting quotes around a name with a space: `git config --global user.name Aarav Sharma`.
  **Fix:** Wrap multi-word values in quotes: `git config --global user.name "Aarav Sharma"`.
- **Mistake:** Running `git config --local ...` outside a Git repository and getting `fatal: --local can only be used inside a git repository`.
  **Fix:** Either `cd` into a folder initialized with `git init` (like `my-first-project`), or use `--global` for user-wide settings.
- **Mistake:** Getting stuck inside Vim when committing because `core.editor` was not set.
  **Fix:** If trapped in Vim, press `Esc`, type `:q!`, and press `Enter` to exit without saving. Then set `core.editor` to `"nano"` (Linux) or `"code --wait"` (Windows with VS Code).
- **Mistake:** Forgetting `--show-origin` when your commit shows the wrong email.
  **Fix:** Run `git config --list --show-origin` to instantly see whether `--local` or `--global` is supplying the unexpected email.

### Questions and Answers

#### Basic
1. **Q: Which two settings must you configure before Git lets you make your first commit?**
   **A:** `user.name` and `user.email` (for example, `git config --global user.name "Aarav Sharma"` and `git config --global user.email "aarav.sharma@example.com"`).

2. **Q: What does a Git alias do?**
   **A:** An alias creates a short nickname for a longer Git command—for example, `git config --global alias.st status` lets you type `git st` instead of `git status`.

3. **Q: How do you view all of your Git configuration settings?**
   **A:** Run `git config --list`. Add `--show-origin` to see the exact file storing each setting.

#### Intermediate
4. **Q: What are the three Git config levels, and which one wins if the same setting appears in all three?**
   **A:** `--system`, `--global`, and `--local`. **`--local` wins** (it is the most specific), then `--global`, and `--system` has the lowest priority.

5. **Q: Why should `core.autocrlf` be set differently on Windows (`true`) and Linux (`input`)?**
   **A:** Windows editors use `CRLF` (`\r\n`) line endings while Linux uses `LF` (`\n`). Setting `true` on Windows converts lines to `LF` on commit and back to `CRLF` on checkout; setting `input` on Linux keeps `LF` and cleans up any accidental `CRLF` when committing. This prevents noisy fake diffs across teams.

6. **Q: What minimum Git version is required for `init.defaultBranch`?**
   **A:** **Git 2.28.0** or later.

#### Advanced
7. **Q: Scenario: You set `user.email` globally to your personal email, but inside `my-first-project` your commits still show an old college email. How do you find out why and fix it?**
   **A:** Run `git config --list --show-origin` inside `my-first-project`. You will likely see an old `user.email` set in `.git/config` (`--local`), which overrides `--global`. Fix it by running `git config --local --unset user.email` (so it falls back to global) or setting the new email with `git config --local user.email "new@example.com"`.

8. **Q: Scenario: On a Linux machine, you ran `git config --global core.editor "code --wait"`, but you later SSH into a server that has no VS Code installed. What happens when you commit without `-m`, and how do you fix it?**
   **A:** Git fails to launch `code` because VS Code isn't on the headless server. Fix it on the server with `git config --global core.editor "nano"`.

9. **Q: Scenario: You accidentally typed `git config --global usr.name "Aarav"` (typo: `usr` instead of `user`). Does Git reject it, and how do you clean it up?**
   **A:** Git silently accepts unknown key names in config files. Remove the wrong entry with `git config --global --unset usr.name`, then set the correct one with `git config --global user.name "Aarav Sharma"`.

---
## 7. Start a Repository

### Definition
Starting a repository means turning a normal folder into a Git-tracked project (with `git init`), or downloading an existing Git project from a server (with `git clone`).
Both actions create a hidden **`.git` folder** that stores all project history and settings.
A **`.gitignore`** file tells Git which private, temporary, or generated files it should never track.

### What
There are two ways to get a Git repository onto your computer:
1. **`git init`** — Creates a brand-new, empty Git repository inside a local folder (like `my-first-project`).
2. **`git clone`** — Copies an existing repository (files + history) from a remote URL (like GitHub or GitLab) or another folder onto your computer.

#### What Is Inside the `.git` Folder (and Why You Must NOT Delete It!)
When you run `git init`, Git creates a hidden folder named `.git`. Inside a brand-new repository, you will see:

```text
my-first-project/.git/
├── HEAD           # Points to the current branch you are on (e.g., refs/heads/main)
├── config         # Local repository settings (--local)
├── description    # Short description (used by some Git web viewers)
├── hooks/         # Optional scripts that run automatically before/after Git events
├── info/          # Extra local info, such as info/exclude (local ignore rules)
├── objects/       # Git's database holding every file snapshot, folder tree, and commit
└── refs/          # Pointers to branches (refs/heads/) and tags (refs/tags/)
```
*(After you run `git add` for the first time, Git also creates the **`index`** file inside `.git/`—that is the Staging Area!)*

> **CRITICAL WARNING:** **Never delete or manually edit files inside `.git/`.**
> That single hidden folder *is* your entire Local Repository. Deleting `.git/` leaves your current working files on disk, **but permanently destroys all commit history, branches, staged changes, and local config!**

#### `.gitignore` (Keeping Unwanted Files Out of Git)
Some files should **never** be committed—for example:
- Passwords, API keys, and `.env` files
- Log files (`*.log`)
- Downloaded library folders (`node_modules/`)
- Temporary scratch files (`temp/`, `*.tmp`)
- Operating system junk files (`.DS_Store`, `Thumbs.db`)

Create a plain text file named **`.gitignore`** (starts with a dot!) right inside `my-first-project/`.

Sample `.gitignore` file for `my-first-project`:
```text
# Private files and secrets (never commit passwords!)
secret.txt
.env

# Log files (match any file ending in .log)
*.log

# Folders (trailing slash matches a folder)
node_modules/
temp/
```

How to verify why Git is ignoring a file (`git check-ignore -v secret.txt`):
Verified output on our Windows machine:
```text
.gitignore:1:secret.txt	secret.txt
```
*(Line 1 of `.gitignore` matched `secret.txt`!)*

### Why
- Without `git init` or `git clone`, Git refuses to run daily commands with: `fatal: not a git repository (or any of the parent directories): .git`.
- Without `.gitignore`, you can accidentally commit secret passwords (`secret.txt`, `.env`), huge dependency folders (`node_modules/`), or noisy temporary logs—causing security leaks and bloated repositories.

### Where it is used
- **`git init`:** When starting a brand-new college project, hackathon app, or local practice folder (`my-first-project`).
- **`git clone`:** Every time a developer or DevOps engineer joins an existing team project, opens an open-source repo on GitHub, or pulls deployment scripts onto a server.
- **`.gitignore`:** Used in virtually *every* real-world repository across all programming languages.

### How
**Starting a brand-new project (`git init`):**
1. Create a folder (`mkdir my-first-project`) and move into it (`cd my-first-project`).
2. Run `git init -b main` (or `git init` if you already set `init.defaultBranch main`).
3. Create your `.gitignore` file early—before running `git add .`!
4. Confirm `.git` exists (with `ls -la` on Linux/Git Bash, or `Get-ChildItem -Force` on PowerShell).

**Copying an existing project (`git clone`):**
1. Copy the repository URL from GitHub, GitLab, Bitbucket, or a local path.
2. Run `git clone <url>` (optionally adding `--branch`, `--depth`, or a custom folder name).
3. Move into the downloaded folder (`cd <folder-name>`) and start working.

### Real-life example
- **School project story:** Before starting a group assignment, you create a fresh binder labeled `my-first-project` (`git init`) and attach a rule sheet saying *"Do not put rough scratch paper or private diary pages in this binder"* (`.gitignore`). If a classmate joins late, you hand them a full photocopy of the binder (`git clone`) so they start with everything from page 1.
- **Software team example:** A new fresher joins a team on Monday. Instead of asking someone to ZIP and email the code, the fresher runs `git clone https://github.com/example/team-app.git` to receive the entire project and full history in seconds.

### Commands

#### 1. Initialize a new repository (`git init`)

- **Syntax:** `git init [-b <branch-name>]`
- **Meaning:** `git` = Git program; `init` = initialize (create a new empty `.git` repository in the current folder); `-b main` = set the name of the first branch to `main` (requires **Git 2.28.0 or later**).

Runnable example:
```bash
mkdir my-first-project
cd my-first-project
git init -b main
```
Verified output on our Windows machine (Git 2.56.1.windows.1):
```text
Initialized empty Git repository in C:/Users/harsh/.gemini/antigravity/brain/a40abe62-3609-4523-aa66-491751445fae/scratch/my-first-project/.git/
```
*(Your output will show your own folder path.)*

*(Older Git versions below 2.28: Run `git init` without `-b`, because `-b` did not exist before Git 2.28.0.)*

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-b <name>` | Sets the initial branch name (**Git 2.28+**) | `git init -b main` | Creating a new repo when you want `main` without relying on global config |
| `--bare` | Creates a repo with no Working Directory (only Git database) | `git init --bare` | Setting up a central shared repo on a server (advanced / not for normal coding folders) |

*(Warning: Running `git init` inside an existing Git repo is harmless—it only reinitializes missing defaults—**but** avoid nesting a second `git init` inside a subfolder of another repo unless you truly mean to create a separate project.)*

#### 2. Copy an existing repository (`git clone`)

- **Syntax:** `git clone [--branch <name>] [--depth <n>] <repository-url> [<custom-folder-name>]`
- **Meaning:** `git` = Git program; `clone` = download/copy a repository (its files *and* Git history) into a new folder; `<repository-url>` = HTTPS, SSH, or local path of the repo; `<custom-folder-name>` = optional name for the folder created on your computer.

Runnable examples:
```bash
# Standard clone (creates folder matching the repo name)
git clone https://github.com/example/my-first-project.git

# Clone a specific branch only
git clone --branch main https://github.com/example/my-first-project.git

# Shallow clone: download only the latest 1 commit (much faster for huge repos)
git clone --depth 1 https://github.com/example/my-first-project.git

# Clone into a custom folder name instead of "my-first-project"
git clone https://github.com/example/my-first-project.git practice-copy
```
Sample output (illustrative — requires an actual reachable repo URL):
```text
Cloning into 'practice-copy'...
remote: Enumerating objects: 12, done.
remote: Counting objects: 100% (12/12), done.
Receiving objects: 100% (12/12), 4.10 KiB | 4.10 MiB/s, done.
```

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `--branch <name>` (or `-b`) | Checks out a specific branch (or tag) right after cloning | `git clone --branch dev <url>` | When you want a branch other than the default branch |
| `--depth <n>` | Creates a *shallow clone* with only the last `<n>` commits | `git clone --depth 1 <url>` | In CI/CD pipelines or when cloning massive repos quickly just to read/build the latest code |
| `<custom-folder>` | Positional argument specifying a custom local folder name | `git clone <url> my-copy` | When the default folder name already exists or you want a clearer local name |

*(Warning: `git clone` fails safely if the target folder already exists and is not empty, so it will not overwrite your existing files.)*

### Common mistakes and fixes
- **Mistake:** Running `git init` in your **Home** folder (`C:\Users\Aarav` or `~`) or **Desktop** by accident!
  **Fix:** Always `cd` into your specific project folder (`my-first-project`) first. If you accidentally created `.git` in your Home folder, confirm with `pwd`, then carefully remove only that mistaken `.git` folder—never delete a `.git` folder inside a real project!
- **Mistake:** Forgetting to create `.gitignore` until *after* committing `secret.txt`.
  **Fix:** `.gitignore` **only ignores untracked files**. If a file was already committed, Git keeps tracking it! You must untrack it with `git rm --cached secret.txt` (keeps the file on disk), commit that removal, and rotate any leaked password immediately.
- **Mistake:** Naming the ignore file `gitignore.txt` (especially on Windows with hidden file extensions).
  **Fix:** It must be named exactly **`.gitignore`** (leading dot, no `.txt` extension). Verify with `Get-ChildItem -Force` on PowerShell or `ls -la` on Linux.
- **Mistake:** Deleting the `.git` folder to "clean up" hidden files.
  **Fix:** Never delete `.git`—it holds all history, branches, and local config.

### Questions and Answers

#### Basic
1. **Q: Which command creates a brand-new Git repository in the current folder?**
   **A:** `git init` (or `git init -b main` on Git 2.28.0+ to name the first branch `main`).

2. **Q: What is the difference between `git init` and `git clone`?**
   **A:** `git init` starts a **new empty repository** on your computer. `git clone` **copies an existing repository** (its files and history) from a URL or another location.

3. **Q: What is the purpose of the `.gitignore` file?**
   **A:** It lists files and folders (like `secret.txt`, `*.log`, `.env`, `node_modules/`) that Git should ignore and not track or commit.

#### Intermediate
4. **Q: What is inside the `.git` folder, and what happens if you delete it?**
   **A:** It stores Git's entire object database (`objects/`), branches/tags (`refs/`), current branch pointer (`HEAD`), local config (`config`), hooks (`hooks/`), and the Staging Area (`index`). Deleting `.git` keeps your working files on disk, **but permanently destroys all commit history, branches, and local Git settings**.

5. **Q: What minimum Git version is needed for `git init -b main`, and what can you do on older versions?**
   **A:** **Git 2.28.0** or later. On older Git versions, run `git init` without `-b` (you can later rename the branch after committing with `git branch -M main`, covered in Day 2).

6. **Q: What does `git clone --depth 1 <url>` do, and why is it useful?**
   **A:** It performs a **shallow clone** that downloads only the latest 1 commit instead of the entire history. It is much faster and uses less disk space—great for CI/CD builds or huge repositories.

#### Advanced
7. **Q: Scenario: You added `secret.txt` to `.gitignore`, but when you edit `secret.txt`, `git status` STILL shows it as modified! Why, and how do you fix it?**
   **A:** Because `secret.txt` was already tracked/committed *before* you added it to `.gitignore`, and `.gitignore` only applies to **untracked** files. Run `git rm --cached secret.txt` (this stops Git tracking it without deleting it from your disk), then commit the change.

8. **Q: Scenario: You want to verify *which* exact rule inside `.gitignore` is causing `secret.txt` to be ignored. Which command tells you?**
   **A:** Run `git check-ignore -v secret.txt`. It prints the file name, line number, and matching pattern (for example, `.gitignore:1:secret.txt	secret.txt`).

9. **Q: Scenario: You cloned a repository inside another Git repository by mistake (nested `.git` folders). Why is that a problem?**
   **A:** The outer repository cannot properly track individual files inside the inner repository and can create confusing embedded repository errors (like a broken submodule entry). Keep separate projects in sibling folders, not inside each other.

---

## 8. Basic Daily Commands (status, add, commit, log, diff)

### Definition
These **five daily commands** cover almost everything you do on Day 1: inspect what changed (`status` and `diff`), stage changes (`add`), save snapshots (`commit`), and read history (`log`).
Think of them as checking your workspace, inspecting edits, packing a box, sealing it with a label, and browsing your photo album.

### What
- **`git status`**: Tells you which branch you are on and which files are untracked, modified, or staged.
- **`git add`**: Moves chosen changes from the Working Directory into the Staging Area (Index).
- **`git commit`**: Saves everything in the Staging Area permanently into the Local Repository with a message.
- **`git log`**: Displays past commits (who, when, ID, message, and optionally exact changes).
- **`git diff`**: Shows exact line-by-line additions and deletions between areas or commits.

### Why
Without mastering these five commands:
- You work blindly—staging wrong files, missing edits, or committing secrets.
- Your history turns into useless noise like `"update"`, `"fix"`, `"done"`.
- You cannot verify *what* you actually changed before saving it permanently.

### Where it is used
Developers, DevOps engineers, QA testers, and writers run these five commands **dozens of times every single workday** on every Git project.

### How
Use this safe daily loop inside `my-first-project`:
1. Run `git status` to see what files changed.
2. Run `git diff` to double-check exact line changes.
3. Run `git add <file>` to stage only the changes you want.
4. Run `git diff --staged` (or `git status`) to verify what is inside the Staging Area.
5. Run `git commit -m "Clear message"` to save the snapshot.
6. Run `git log --oneline` to confirm your new commit appears in history.

### Real-life example
- **School project story:** Before emailing your homework binder:
  1. Look over the desk to see which sheets are new or edited (`git status`).
  2. Read the exact pencil marks you added (`git diff`).
  3. Put the finished sheets into the submission folder (`git add`).
  4. Staple the packet and write a clear title like `"Add introduction and Day 1 notes"` on the cover (`git commit -m ...`).
  5. Flip through your list of submitted packets (`git log`).
- **Software team example:** Inside `my-first-project`, Aarav updates `index.html`, checks `git diff` to make sure there are no typos, runs `git add index.html`, commits with `"Add homepage heading and Day 1 intro"`, and later creates `style.css` and `notes.txt` as separate clean commits.

### Commands

#### 8.1 `git status`

- **Syntax:** `git status [-s] [-b]`
- **Meaning:** `git` = Git program; `status` = shows the current state of your Working Directory and Staging Area compared to the latest commit.

Runnable example (when files are newly created and not tracked yet):
```bash
git status
```
Verified output on our Windows machine (Git 2.56.1.windows.1):
```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore
	index.html
	notes.txt

nothing added to commit but untracked files present (use "git add" to track)
```

Short format with branch name (`git status -s -b`):
```bash
git status -s -b
```
Verified output on our Windows machine (after editing `index.html` following Commit 1):
```text
## main
 M index.html
?? .gitignore
?? notes.txt
```

##### How to Read `git status -s` Short Codes
Each file line begins with **two columns** (`XY`):
- **Left column (`X`)** = state in the **Staging Area** (Index)
- **Right column (`Y`)** = state in the **Working Directory**

| Code | Meaning |
| :--- | :--- |
| `??` | **Untracked** new file (not added to Git yet) |
| `A ` | **Added** (new file staged for commit) |
| `M ` | **Modified and staged** (ready to commit) |
| ` M` | **Modified in Working Directory**, *not* staged yet |
| `MM` | **Staged AND modified again** (version A in Staging Area, version B in Working Directory!) |
| `D ` | **Deleted and staged** |
| ` D` | **Deleted in Working Directory**, *not* staged yet |
| `R ` | **Renamed** and staged |
| `## main` | Shown when using `-b`: displays the current branch name |

##### Flags Table for `git status`

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| *(none)* | Full beginner-friendly status with helpful hints | `git status` | Daily use when you want clear instructions |
| `-s` (or `--short`) | Compact two-column output (`XY filename`) | `git status -s` | Quick glance when many files changed |
| `-b` (or `--branch`) | Includes branch line even in short format | `git status -s -b` | Fast summary showing both branch and file states |

*(Safe read-only command: `git status` never modifies or deletes any file.)*

---

#### 8.2 `git add`

- **Syntax:** `git add <file(s) | . | -A | -u | -p>`
- **Meaning:** `git` = Git program; `add` = stages changes from the Working Directory into the Staging Area for the next commit.

Runnable examples:
```bash
# 1. Stage a single file
git add index.html

# 2. Stage several specific files
git add index.html notes.txt .gitignore

# 3. Stage all new, modified, and deleted files in the CURRENT folder (and subfolders)
git add .

# 4. Stage ALL changes across the ENTIRE repository (even if you are inside a subfolder)
git add -A

# 5. Stage only updates/deletions to ALREADY TRACKED files (skips new untracked files!)
git add -u

# 6. Interactive patch mode: choose which individual chunks (hunks) to stage!
git add -p
```

Verified output on our Windows machine (staging `index.html`, then checking `git status -s -b`):
```text
warning: in the working copy of 'index.html', LF will be replaced by CRLF the next time Git touches it
## No commits yet on main
A  index.html
?? .gitignore
?? notes.txt
```
*(Normally, `git add` prints no output on success—on Windows you may occasionally see the harmless line-ending reminder above depending on how the file was saved.)*

##### Important Difference: `.` vs `-A` vs `-u` vs `-p`

| Command | New untracked files? | Modified tracked files? | Deleted tracked files? | Scope |
| :--- | :---: | :---: | :---: | :--- |
| `git add <file>` | Yes (that file) | Yes (that file) | Yes (that file) | Only the named file(s) |
| `git add .` | Yes | Yes | Yes | Current folder and its subfolders |
| `git add -A` (or `--all`) | Yes | Yes | Yes | **Entire repository**, regardless of current subfolder |
| `git add -u` (or `--update`) | **NO** | Yes | Yes | Already-tracked files only (entire repo) |
| `git add -p` (or `--patch`) | **NO** | **Chunk by chunk** | No (asks per hunk) | Lets you interactively press `y` (stage), `n` (skip), `s` (split), `q` (quit) |

##### Flags Table for `git add`

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-A` (`--all`) | Stages new, modified, and deleted files across the whole repo | `git add -A` | When you intentionally want *every* repo change staged |
| `-u` (`--update`) | Stages changes/deletions to **tracked** files only | `git add -u` | When you have scratch untracked files you do not want to add yet |
| `-p` (`--patch`) | Interactively asks whether to stage each changed block (hunk) | `git add -p index.html` | When one file contains two unrelated edits and you want clean separate commits |

> **Warning:** Be careful with `git add .` and `git add -A`! If you forgot to add `secret.txt` or `.env` to `.gitignore`, those commands will accidentally stage your secrets. Always run `git status` before and after `git add`.

---

#### 8.3 `git commit`

- **Syntax:** `git commit [-m "<message>"] [-a] [-am "<message>"] [--amend] [-v]`
- **Meaning:** `git` = Git program; `commit` = records everything in the Staging Area as a permanent snapshot inside the Local Repository (`.git`).

Runnable examples:
```bash
# 1. Standard commit with an inline message
git commit -m "Add homepage heading and Day 1 intro"

# 2. Stage tracked modified/deleted files AND open editor for commit message
git commit -a

# 3. Shortcut combining -a and -m (tracked files ONLY!)
git commit -am "Update intro line in index.html"

# 4. Open your editor showing the exact diff below the message box
git commit -v

# 5. Modify the MOST RECENT commit (message or forgotten staged edits)
git commit --amend -m "Add homepage heading and Day 1 notes"
```

Verified output on our Windows machine (Commit 1, root commit):
```text
[main (root-commit) 686d2a8] Add homepage heading and Day 1 intro
 1 file changed, 2 insertions(+)
 create mode 100644 index.html
```
*(Notice: **`root-commit`** appears only on the very first commit of a repository. `686d2a8` is the short commit ID/hash.)*

Verified output on our Windows machine (Commit 2):
```text
[main 57e8a8e] Add project notes, .gitignore, and practice line
 3 files changed, 7 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 notes.txt
```

##### Two Crucial Rules for `git commit`
1. **`-a` (and `-am`) does NOT include new untracked files!**
   It automatically stages changes and deletions only for files Git *already tracks*. Brand-new files (like a newly created `style.css`) **still require `git add style.css` first**.
2. **Amending a pushed commit (`--amend`) is risky!**
   `git commit --amend` replaces your last commit with a **brand-new commit hash**. That is totally safe if the commit exists *only* on your laptop. **If you already pushed that commit to a shared remote (GitHub/GitLab), amending rewrites shared history** and causes headaches and conflicts for teammates.

##### Flags Table for `git commit`

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `-m "<msg>"` | Supplies the commit message directly on the command line | `git commit -m "Add style.css"` | Short, clear one-line commit messages |
| `-a` (`--all`) | Auto-stages modified/deleted **tracked** files (NOT untracked!) | `git commit -a` | Quick commit of edits to existing tracked files |
| `-am "<msg>"` | Combines `-a` and `-m` | `git commit -am "Fix typo"` | Fast edit-and-commit for already-tracked files only |
| `--amend` | Replaces the most recent commit (re-writes its hash!) | `git commit --amend -m "New msg"` | Fix a typo in your **latest unpushed** commit message or add a forgotten staged file |
| `-v` (`--verbose`) | Displays the full staged diff inside the editor while writing your message | `git commit -v` | Writing careful, accurate multi-line commit messages |

> **Warning:** `git commit --amend` **replaces** your previous commit ID. **Never amend a commit that has already been pushed to a shared branch** unless your team explicitly agrees to rewrite history.

---

#### 8.4 `git log`

- **Syntax:** `git log [--oneline] [--graph] [--all] [-n <num>] [-p] [--stat] [--author="<name>"] [--since="<date>"] [--grep="<word>"]`
- **Meaning:** `git` = Git program; `log` = displays the history of commits in reverse order (newest first).

Runnable example 1 (default full format, limited to 1 commit):
```bash
git log -n 1
```
Verified output on our Windows machine:
```text
commit 9d76ed6d94bd0aa44811306c7c7d183991e81815
Author: Aarav Sharma <aarav.sharma@example.com>
Date:   Wed Dec 23 21:48:21 2026 +0530

    Add basic page styling in style.css
```

Runnable example 2 (compact visual graph of all branches):
```bash
git log --oneline --graph --all
```
Verified output on our Windows machine:
```text
* 9d76ed6 Add basic page styling in style.css
* 57e8a8e Add project notes, .gitignore, and practice line
* 686d2a8 Add homepage heading and Day 1 intro
```

Runnable example 3 (file change summary for the last 2 commits):
```bash
git log --stat -n 2
```
Verified output on our Windows machine:
```text
commit 9d76ed6d94bd0aa44811306c7c7d183991e81815
Author: Aarav Sharma <aarav.sharma@example.com>
Date:   Wed Dec 23 21:48:21 2026 +0530

    Add basic page styling in style.css

 style.css | 1 +
 1 file changed, 1 insertion(+)

commit 57e8a8e815dfeb031f2db06460f317f1f8fcb1e0
Author: Aarav Sharma <aarav.sharma@example.com>
Date:   Wed Dec 23 21:48:21 2026 +0530

    Add project notes, .gitignore, and practice line

 .gitignore | 5 +++++
 index.html | 1 +
 notes.txt  | 1 +
 3 files changed, 7 insertions(+)
```

Runnable example 4 (show exact line-by-line patch for the last commit):
```bash
git log -p -n 1
```
Verified output on our Windows machine:
```text
commit 9d76ed6d94bd0aa44811306c7c7d183991e81815
Author: Aarav Sharma <aarav.sharma@example.com>
Date:   Wed Dec 23 21:48:21 2026 +0530

    Add basic page styling in style.css

diff --git a/style.css b/style.css
new file mode 100644
index 0000000..3b9df78
--- /dev/null
+++ b/style.css
@@ -0,0 +1 @@
+body { font-family: Arial, sans-serif; margin: 20px; }
```

Runnable example 5 (search & filter history):
```bash
git log --author="Aarav" --oneline
git log --since="yesterday" --oneline
git log --grep="style" --oneline
```
Verified output on our Windows machine (for `--grep="style" --oneline`):
```text
9d76ed6 Add basic page styling in style.css
```

*(Tip: If a long `git log` opens in a pager with `:` at the bottom, press `Space` to scroll down and **`q`** to quit.)*

##### Flags Table for `git log`

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| `--oneline` | Shows each commit on one short line (short hash + message) | `git log --oneline` | Quick overview of project history |
| `--graph` | Draws ASCII lines showing branches and merges | `git log --oneline --graph` | Visualizing parallel branches and merges |
| `--all` | Shows commits from **all** branches (not just current one) | `git log --oneline --graph --all` | Seeing the complete picture of the repo |
| `-n <num>` | Limits output to the last `<num>` commits | `git log -n 5` | Avoiding huge walls of history |
| `-p` (`--patch`) | Displays exact line-by-line changes (diff) for each commit | `git log -p -n 1` | Inspecting *what* changed inside recent commits |
| `--stat` | Lists changed files and count of inserted/deleted lines | `git log --stat -n 2` | Seeing which files a commit touched without full code |
| `--author="<name>"` | Filters commits by author name or email | `git log --author="Aarav"` | Finding commits made by one teammate |
| `--since="<date>"` | Filters commits newer than a date (e.g. `"2 days ago"`, `"2026-12-01"`) | `git log --since="yesterday"` | Reviewing recent activity (standup meetings!) |
| `--grep="<word>"` | Filters commits whose **message** contains the text | `git log --grep="style"` | Finding a past commit by keyword in its message |

*(Safe read-only command: `git log` never changes or deletes any file.)*

---

#### 8.5 `git diff`

- **Syntax:** `git diff [--staged] [HEAD] [<commit1> <commit2>] [--stat] [--name-only]`
- **Meaning:** `git` = Git program; `diff` = compares two states and shows exact line-by-line differences.

Runnable examples:
```bash
# 1. Working Directory vs Staging Area (unstaged edits only)
git diff

# 2. Staging Area vs Last Commit (what your NEXT commit will save!)
git diff --staged

# 3. Working Directory vs Last Commit (ALL uncommitted changes: staged + unstaged)
git diff HEAD

# 4. Compare two specific commits (commit1 -> commit2)
git diff 686d2a8 57e8a8e

# 5. Summary of changed files and line counts only
git diff 686d2a8 57e8a8e --stat

# 6. Only the names of changed files
git diff HEAD~2 HEAD --name-only
```

Verified output of plain `git diff` on our Windows machine (after adding one line to `index.html`):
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

Verified output of `git diff 686d2a8 57e8a8e --stat`:
```text
 .gitignore | 5 +++++
 index.html | 1 +
 notes.txt  | 1 +
 3 files changed, 7 insertions(+)
```

Verified output of `git diff HEAD~2 HEAD --name-only`:
```text
.gitignore
index.html
notes.txt
style.css
```

##### How to Read `+`, `-`, and `@@` Lines in `git diff`
- **`--- a/index.html`**: The "before" (old) file version.
- **`+++ b/index.html`**: The "after" (new) file version.
- **`@@ -1,2 +1,3 @@`** (the **hunk header**): Tells you *where* the change sits in the file!
  - `-1,2` means: in the **old (`-`)** version, this chunk starts at **line 1** and shows **2 lines**.
  - `+1,3` means: in the **new (`+`)** version, this chunk starts at **line 1** and shows **3 lines**.
- **Line starting with `-`**: A line that was **removed** (usually shown in red).
- **Line starting with `+`**: A line that was **added** (usually shown in green).
- **Line starting with a space**: An **unchanged context line** shown around the edit so you understand where you are.
- *(Note: Modifying an existing line appears as a `-` old line followed by a `+` new line!)*

##### Flags Table for `git diff`

| Flag | Meaning | Example | When to use |
| :--- | :--- | :--- | :--- |
| *(none)* | Working Directory vs Staging Area | `git diff` | Reviewing edits you have **not** staged yet |
| `--staged` (alias: `--cached`) | Staging Area vs Last Commit | `git diff --staged` | Reviewing *exactly* what is about to be committed |
| `HEAD` | Working Directory vs Last Commit | `git diff HEAD` | Seeing all uncommitted changes (both staged and unstaged) |
| `<c1> <c2>` | Compares commit `<c1>` to commit `<c2>` | `git diff 686d2a8 57e8a8e` | Checking what changed between two past versions |
| `--stat` | Shows file names and `+`/`-` counts instead of full text | `git diff --staged --stat` | Quick summary of change size |
| `--name-only` | Lists only modified file names | `git diff HEAD~2 HEAD --name-only` | Knowing which files changed between two commits |

*(Safe read-only command: `git diff` never changes or deletes any file.)*

---

#### 8.6 How to Write a Good Commit Message

A good commit message explains **what changed and why** in plain, short English so your future self (and teammates) can read `git log --oneline` like a clear table of contents.

**5 Simple Rules:**
1. Keep the first line **short** (around **50 characters or fewer**).
2. Start with a **present-tense action verb** (imperative style): *Add, Fix, Update, Remove*—as if completing the sentence *"If applied, this commit will..."*.
3. Capitalize the first word and skip the ending period.
4. Be specific—name the file or feature if helpful.
5. Make one commit per logical change (don't bundle 5 unrelated edits together).

| Bad Commit Message ❌ | Good Commit Message ✅ | Why the good one wins |
| :--- | :--- | :--- |
| `update` | `Update Day 1 intro paragraph in index.html` | Tells you *what* was updated |
| `fix` | `Fix broken closing tag in index.html` | Explains the exact bug fixed |
| `asdfgh` | `Add basic page styling in style.css` | Readable and searchable with `--grep` |
| `final final done` | `Add .gitignore for secrets and log files` | Describes the real change clearly |
| `changed many things` | `Add project notes and practice line` | Focused and easy to review |

### Common mistakes and fixes
- **Mistake:** Running `git commit -am "Add style.css"` right after creating a brand-new `style.css` file, and getting confused when `style.css` is not committed.
  **Fix:** `-a` only auto-stages **already tracked** files. Run `git add style.css` first, then `git commit -m "Add basic page styling in style.css"`.
- **Mistake:** Running `git diff` after running `git add index.html` and thinking your changes disappeared because `git diff` prints nothing!
  **Fix:** Plain `git diff` only compares Working Directory vs Staging Area. Once you stage a file, both match! Use **`git diff --staged`** to view staged changes.
- **Mistake:** Amending (`git commit --amend`) a commit you already pushed to GitHub.
  **Fix:** Only amend **unpushed local commits**. If a commit is already pushed to a shared branch, make a new follow-up commit instead.
- **Mistake:** Writing vague commit messages like `"changes"` or `"work"`.
  **Fix:** Start with a clear action verb and describe what changed in 50 characters or fewer.

### Questions and Answers

#### Basic
1. **Q: Which command shows untracked, modified, and staged files in your project?**
   **A:** `git status` (or `git status -s -b` for a compact view with the branch name).

2. **Q: What is the difference between `git diff` and `git diff --staged`?**
   **A:** Plain `git diff` shows **unstaged** changes (Working Directory vs Staging Area). `git diff --staged` shows **staged** changes waiting for the next commit (Staging Area vs Last Commit).

3. **Q: Which flag shows each commit on a single compact line in `git log`?**
   **A:** `--oneline` (for example, `git log --oneline`).

#### Intermediate
4. **Q: Does `git commit -am "msg"` include brand-new untracked files?**
   **A:** **No.** The `-a` flag automatically stages modifications and deletions only for **already tracked** files. New untracked files must be added with `git add <file>` first.

5. **Q: In `git status -s`, what do `??`, ` M`, `M `, and `MM` mean?**
   **A:** `??` = untracked new file. ` M` = modified in Working Directory (not staged). `M ` = modified and staged. `MM` = staged *and* modified again afterward in the Working Directory.

6. **Q: What does the hunk header `@@ -1,2 +1,3 @@` mean in `git diff`?**
   **A:** In the old file version (`-`), the displayed section starts at line 1 and spans 2 lines. In the new file version (`+`), it starts at line 1 and spans 3 lines.

#### Advanced
7. **Q: Scenario: You accidentally staged the wrong file (`secret.txt`) using `git add secret.txt`, and you have NOT committed yet. What will you do?**
   **A:** Remove it from the Staging Area (without deleting the file from your disk!) by running:
   ```bash
   git restore --staged secret.txt
   ```
   *(On older Git versions below 2.23, run `git reset HEAD secret.txt`.)* Then add `secret.txt` to `.gitignore` and confirm with `git status`.

8. **Q: Scenario: You ran `git commit -m "Add styls"` (typo in the message) just 10 seconds ago on your laptop, and you have NOT pushed it anywhere. How do you fix it cleanly without creating a second commit?**
   **A:** Run:
   ```bash
   git commit --amend -m "Add style.css"
   ```
   This replaces your latest local commit cleanly. *(Remember: never do this after pushing to a shared branch!)*

9. **Q: Scenario: Your manager asks, "Which commits touched `style.css` since yesterday with the word `style` in the message?" Which command gives the answer quickly?**
   **A:** Run:
   ```bash
   git log --since="yesterday" --grep="style" --oneline --stat
   ```
   It filters by date and keyword and shows both the short commit ID and affected files.

---
## Hands-On Lab: `my-first-project`

Follow this step-by-step lab from start to finish on your own computer. By the end, you will have a real Git repository called `my-first-project` with **three clean commits** and a working **`.gitignore`** file!

*(Commands below work in Git Bash / Linux terminal. On Windows PowerShell, replace `echo ... >` notes or create files in Notepad/VS Code as shown, and use `where.exe git` instead of `which git`.)*

### Step 1: Verify Git installation and path
```bash
git --version
which git        # On Windows PowerShell, run: where.exe git
```
What you should see (example):
```text
git version 2.56.1.windows.1
C:\Program Files\Git\cmd\git.exe
```

### Step 2: Configure Git globally (skip if already done)
```bash
git config --global user.name "Aarav Sharma"
git config --global user.email "aarav.sharma@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input   # On Windows, use: true
git config --list --show-origin
```
What you should see: Your `user.name`, `user.email`, `init.defaultbranch`, and `core.autocrlf` listed alongside the file path storing them (like `~/.gitconfig`).

### Step 3: Create the project folder and initialize Git
```bash
mkdir my-first-project
cd my-first-project
git init -b main
git status
```
What you should see:
```text
Initialized empty Git repository in .../my-first-project/.git/
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```
*(If your Git version is below 2.28, run `git init` without `-b main`.)*

### Step 4: Create `index.html`, `notes.txt`, and `.gitignore`
Create three files inside `my-first-project`:

- `index.html`:
  ```html
  <h1>Welcome to My First Project</h1>
  <p>Learning Git Day 1.</p>
  ```
- `notes.txt`:
  ```text
  Day 1: Installed and configured Git.
  ```
- `.gitignore`:
  ```text
  secret.txt
  *.log
  node_modules/
  .env
  temp/
  ```

Check status:
```bash
git status -s -b
```
What you should see:
```text
## No commits yet on main
?? .gitignore
?? index.html
?? notes.txt
```

### Step 5: Make Commit 1 (only `index.html`)
```bash
git add index.html
git status -s -b
git commit -m "Add homepage heading and Day 1 intro"
```
What you should see:
```text
## No commits yet on main
A  index.html
?? .gitignore
?? notes.txt

[main (root-commit) 686d2a8] Add homepage heading and Day 1 intro
 1 file changed, 2 insertions(+)
 create mode 100644 index.html
```
*(Your short commit hash will differ from `686d2a8`—that is normal!)*

### Step 6: Edit `index.html`, inspect `git diff`, and make Commit 2
Add this third line to `index.html`:
```html
<p>Practicing git add and git commit.</p>
```
Check status and unstaged diff:
```bash
git status -s -b
git diff
```
What you should see:
```text
## main
 M index.html
?? .gitignore
?? notes.txt

diff --git a/index.html b/index.html
index 6545ff1..33da296 100644
--- a/index.html
+++ b/index.html
@@ -1,2 +1,3 @@
 <h1>Welcome to My First Project</h1>
 <p>Learning Git Day 1.</p>
+<p>Practicing git add and git commit.</p>
```

Stage all three files, preview the staged summary, and commit:
```bash
git add index.html notes.txt .gitignore
git diff --staged --stat
git commit -m "Add project notes, .gitignore, and practice line"
```
What you should see:
```text
 .gitignore | 5 +++++
 index.html | 1 +
 notes.txt  | 1 +
 3 files changed, 7 insertions(+)

[main 57e8a8e] Add project notes, .gitignore, and practice line
 3 files changed, 7 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 notes.txt
```

### Step 7: Create `style.css` and make Commit 3
Create `style.css`:
```css
body { font-family: Arial, sans-serif; margin: 20px; }
```
Stage and commit it:
```bash
git add style.css
git commit -m "Add basic page styling in style.css"
```
What you should see:
```text
[main 9d76ed6] Add basic page styling in style.css
 1 file changed, 1 insertion(+)
 create mode 100644 style.css
```

### Step 8: Test `.gitignore` with `secret.txt`
Create a file named `secret.txt` containing `my-password=12345`, then run:
```bash
git status -s -b
git check-ignore -v secret.txt
```
What you should see:
```text
## main
.gitignore:1:secret.txt	secret.txt
```
Notice `git status -s -b` stays completely clean—Git ignores `secret.txt`!

### Step 9: Review your full Day 1 history
```bash
git log --oneline --graph --all
git log --stat -n 2
git diff HEAD~2 HEAD --name-only
```
What you should see:
```text
* 9d76ed6 Add basic page styling in style.css
* 57e8a8e Add project notes, .gitignore, and practice line
* 686d2a8 Add homepage heading and Day 1 intro
```
Congratulations—you just completed your first real Git repository!

---

## Cheat Sheet

| Command | Category | What it does |
| :--- | :--- | :--- |
| `git --version` | Setup | Check installed Git version |
| `where.exe git` | Setup (Windows) | Show full path to `git.exe` in PowerShell/CMD |
| `which git` | Setup (Linux) | Show full path to `git` binary |
| `sudo apt update && sudo apt install git -y` | Install (Ubuntu) | Refresh package list and install Git |
| `sudo dnf install git -y` | Install (AL2023 / RHEL 8+) | Install Git with `dnf` |
| `sudo yum install git -y` | Install (AL2) | Install Git with `yum` |
| `winget install --id Git.Git -e --source winget` | Install (Windows) | Install Git via Windows Package Manager |
| `git config --global user.name "Your Name"` | Config | Set your global author name |
| `git config --global user.email "you@example.com"` | Config | Set your global author email |
| `git config --global init.defaultBranch main` | Config | Default new repos to `main` (Git 2.28+) |
| `git config --global core.editor "nano"` | Config | Set commit message editor (`code --wait` for VS Code) |
| `git config --global core.autocrlf true` | Config (Windows) | Convert LF/CRLF line endings safely on Windows |
| `git config --global core.autocrlf input` | Config (Linux) | Keep LF and strip accidental CRLF on commit |
| `git config --global alias.st status` | Config | Create shortcut `git st` for `git status` |
| `git config --list --show-origin` | Config | List all settings and their file locations |
| `git config --get <key>` | Config | Read one specific setting's winning value |
| `git config --global --unset <key>` | Config | Remove a setting from global config |
| `git help config` | Config | Open the built-in manual for Git config |
| `git init` | Start Repo | Create a new local Git repository |
| `git init -b main` | Start Repo | Create a new repo with initial branch `main` (Git 2.28+) |
| `git clone <url>` | Start Repo | Copy an existing repo with history |
| `git clone --branch <name> <url>` | Start Repo | Clone and check out a specific branch |
| `git clone --depth 1 <url>` | Start Repo | Shallow clone (latest 1 commit only) |
| `git clone <url> <folder>` | Start Repo | Clone into a custom local folder name |
| `git check-ignore -v <file>` | Ignore | Show which `.gitignore` rule ignores `<file>` |
| `git status` | Daily | Full status of Working Directory & Staging Area |
| `git status -s -b` | Daily | Short status codes with branch name |
| `git add <file>` | Daily | Stage one specific file |
| `git add .` | Daily | Stage new/modified/deleted files in current folder |
| `git add -A` | Daily | Stage all changes across the entire repo |
| `git add -u` | Daily | Stage changes/deletions to **tracked** files only |
| `git add -p` | Daily | Interactively stage changes chunk by chunk |
| `git commit -m "Message"` | Daily | Commit staged changes with an inline message |
| `git commit -a` | Daily | Stage tracked edits/deletions and open editor (no untracked!) |
| `git commit -am "Message"` | Daily | Shortcut for `-a` and `-m` (tracked files only!) |
| `git commit -v` | Daily | Open commit editor showing the full staged diff |
| `git commit --amend -m "New msg"` | Daily | Replace latest **unpushed** commit (rewrites hash!) |
| `git log` | History | Show full commit history (newest first) |
| `git log --oneline --graph --all` | History | Compact visual graph of all branches |
| `git log -n 5` | History | Limit history to the latest 5 commits |
| `git log -p -n 1` | History | Show full diff patch of the latest commit |
| `git log --stat` | History | Show changed files and line counts per commit |
| `git log --author="Name"` | History | Filter commits by author |
| `git log --since="yesterday"` | History | Filter commits newer than a date |
| `git log --grep="word"` | History | Filter commits by keyword in commit message |
| `git diff` | Compare | Unstaged changes (Working Directory vs Staging Area) |
| `git diff --staged` | Compare | Staged changes (Staging Area vs Last Commit) |
| `git diff HEAD` | Compare | All uncommitted changes (Working Directory vs Last Commit) |
| `git diff <c1> <c2>` | Compare | Line-by-line changes between two commits |
| `git diff --stat` | Compare | Summary of changed files and line counts |
| `git diff --name-only` | Compare | List only changed file names |
| `git restore --staged <file>` | Undo (Preview) | Unstage a file without deleting your edits |

---

## Glossary

- **Alias:** A short custom nickname for a longer Git command (example: `git st` → `git status`).
- **Branch:** An independent line of development in a repository (the default starting branch is commonly `main`).
- **CLI (Command-Line Interface):** A text-based window (PowerShell, Terminal, Git Bash) where you type commands instead of clicking buttons.
- **Clone:** Copying an entire Git repository—both files and full history—from a URL or path onto your computer.
- **Commit:** A permanently saved snapshot of staged project changes, stored with an ID (hash), author, date, and message.
- **CRLF / LF:** Two invisible line-ending styles (`CRLF` = Windows `\r\n`, `LF` = Linux/macOS `\n`).
- **Diff:** The line-by-line difference between two versions of a file or between two Git areas/commits.
- **DVCS (Distributed VCS):** A VCS where every developer has a full copy of the entire repository history on their own computer (like Git).
- **`.git` folder:** The hidden folder inside every Git repository that stores all history, branches, config, and the staging index.
- **`.gitignore`:** A plain text file listing patterns of files/folders that Git should never track or commit.
- **Hash (SHA-1 / Commit ID):** A unique fingerprint (like `9d76ed6`) assigned by Git to every commit and stored object.
- **`HEAD`:** Git's pointer to your current branch and latest commit.
- **Hunk:** One contiguous block of changed lines in `git diff`, introduced by a `@@ -old +new @@` header.
- **Index:** Another name for the **Staging Area** (stored in `.git/index`).
- **Line Ending:** Invisible character(s) at the end of every line in a text file.
- **Local Repository:** The `.git` history database living on your own computer.
- **Package Manager:** A terminal tool that installs, updates, and removes software safely (`winget`, `apt`, `dnf`, `yum`).
- **PATH:** A system list of folders your terminal searches to find commands like `git`.
- **Remote Repository:** A copy of a Git repository hosted on a server such as GitHub, GitLab, or Bitbucket (covered in Day 2).
- **Repository (Repo):** A project folder managed and tracked by Git.
- **Root Commit:** The very first commit ever created inside a repository.
- **Shallow Clone:** A clone created with `--depth <n>` that downloads only the most recent `<n>` commits.
- **Snapshot:** A complete saved picture of how tracked files look at one moment in time.
- **Staging Area:** The temporary "packing box" holding changes selected via `git add` for the next commit.
- **`sudo`:** Linux command ("SuperUser DO") that runs the following command with administrator permission.
- **Untracked File:** A new file inside your project folder that Git sees but has not been told to track yet.
- **VCS (Version Control System):** Software that records file changes over time so you can review, compare, and restore past versions.
- **Working Directory:** Your normal visible project folder where you create, edit, and delete files.

---

## Practice Tasks

Complete these 10 tasks in order inside a new practice folder called `day1-practice` (do not peek at answers unless stuck!):

1. *(Easy)* Verify your Git version and print the exact folder path where Git is installed on your operating system.
2. *(Easy)* Display all your global Git config settings along with the file path where each setting is stored.
3. *(Easy)* Create a new folder named `day1-practice`, initialize it as a Git repository with initial branch `main`, and verify the hidden `.git` folder exists.
4. *(Easy)* Create `about.txt` and `todo.txt`, run `git status -s -b`, and explain in your own words what `??` means.
5. *(Medium)* Stage and commit **only** `about.txt` with a good imperative commit message (under 50 characters). Confirm `todo.txt` is still untracked.
6. *(Medium)* Create a `.gitignore` file that ignores `*.log` and `private.env`. Create `debug.log` and `private.env`, verify `git status` ignores them, and confirm which rule matches using `git check-ignore -v`.
7. *(Medium)* Edit `about.txt` by adding two lines. View the unstaged changes with `git diff`, stage `about.txt`, confirm plain `git diff` is now empty, and view the staged changes with `git diff --staged`.
8. *(Hard)* Add two unrelated paragraphs to `about.txt` and use `git add -p` to stage **only the first paragraph**. Commit it cleanly, leaving the second paragraph unstaged.
9. *(Hard)* Set a local-only email (`practice@example.com`) inside `day1-practice` using `--local`. Run `git config --get user.email` inside `day1-practice` vs outside it, and explain why the values differ.
10. *(Hard)* Create a commit with an intentional typo in its message (like `"Add tod list"`), fix the message using `git commit --amend`, and then verify your final history using `git log --oneline --graph --stat` and `git log --grep="todo"`.

---

## What's Next: Preview of Day 2

Great job finishing **Day 1: Git Basics**! Now that you can track files, make clean commits, ignore secrets, and read history locally on your computer, **Day 2** will take you to the next level:

- **Branching and Merging:** Working safely on new features using separate branches (`git branch`, `git switch`, `git merge`)
- **Undoing Mistakes:** Safely unstaging, discarding edits, and reverting commits (`git restore`, `git revert`, `git reset`)
- **Working with Remote Repositories:** Connecting your local repo to **GitHub**, **GitLab**, or **Bitbucket** (`git remote`, `git push`, `git pull`, `git fetch`)
- **Handling Merge Conflicts:** What happens when two people edit the exact same line—and how to resolve it calmly!

Keep practicing `status`, `diff`, `add`, `commit`, and `log` on small folders—in a few days, these commands will feel like second nature!
