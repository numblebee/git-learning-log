# My Learning Log

## About This Project
I'm learning Git and version control to track my work.

## Goals
- Understand how commits work
- Learn branching and merging
- Push my work to GitHub

__Version Control__ - a system that tracks changes to files over time, allowing multiple people to collaborate on projects without overwriting each other's work. It lets you revert to previous versions, manage different branches of development, and see who made what changes.
- __Git__ - a version control system that tracks changes in computer files and helps coordinate work among multiple people. It allows you to save different versions of your code, revert to previous states, and merge contributions from various team members efficiently. A code editor with a built-in terminal is where you will edit files and run all your Git commands. It works without needing to stay connected to main server (decentralized repository cloning), allowing developers to work locally with full project history and offline capability unlike others.***Git Commits What is Saved (As It Exists On Disk), So Save First Then Commit***.

    - Branch - a version control concept, like a separate timeline in your project. It lets you work on new features or fixes without changing the main version. Once ready, you can merge your changes back into the main timeline.
        1. __Merge Conflict__ - when two separate changes to the same part of a file cannot be automatically combined by a version control system (like Git). It requires manual intervention to decide which changes to keep.

    - **Repo** - a central storage location, often used in version control systems like Git, where all the files, folders, and the complete history of a project are kept. It allows teams to collaborate on code, track changes, and revert to previous versions if needed.

    - __Commit__ - like saving your work in a version control system (like Git). It records a snapshot of your project's files at a specific point in time, along with a message describing the changes you made. This allows you to track history and revert to previous versions.
        1. __Commit Hash__ - the short code at the start of each line is a unique identifier for that commit. Git generates it automatically. You can use it later to jump back to any specific snapshot in your project's history.
        2. __Green Bar__ - Newly added lines
        3. __Blue Bar__ - Existing lines that have been modified
        4. __Red Bar__ - Deleted lines

    ***BASICALLY, GIT IS THE TOOL YOU USE TO PAIR WITH A REPO (FOLDER) THAT TRACKS EVERY CHANGES (COMMITS) TO THAT FOLDER/REPO AND ALL YOUR REPOS ARE STORED IN YOUR GITHUB PROFILE***

__GitHub__ - a web-based platform for version control and collaboration using Git. It allows developers to store, track, and manage changes to their code, work together on projects, and share their work with others.

__Markdown (.md)__ - a lightweight formatting language that uses symbols including # for headings, - for bullet points, ** or __ for bolding and * or _ for italics (three if u wanna do both). The .md file extension tells editors to treat the file as Markdown. GitHub renders Markdown files with nice formatting automatically. This is why README files on GitHub look clean and structured.

__Commands (View -> Terminal/Ctrl + `) and Git steps:-__
1. To check if Git is installed: git --version
2. To set Git identity (global applies it to all repos):
    - git config --global user.name "name"
    - git config --global user.email "name@example.com"
3. To confirm identity is saved:
    - git config --global --list
4. To move to Desktop (or a local file for Git folder): cd ~/Desktop  OR  cd ~ (to Home directory if OneDrive backs Desktop)
5. To create your project folder and move into it by running these commands: 
    - mkdir git-learning-log
    - cd git-learning-log
    - After this, click File > Open Folder > git-learning-log (file may be empty) > Select/Open Folder > folder opens in VS code studio making integrated terminal automatically point to the folder > open terminal again (Ctrl + `) > click New File > name it (learning-log.md) > Save file with Ctrl + S > Should see the file listed under the folder in the Explorer sidebar
    - For manual checking of the git folder do: This PC > Local C:Disk > Users > _your username_ (numai) > scroll to find name
6. To initialize your repository and save your first commit by running these commands in your editor's terminal:
    - git init : _turns your folder into a Git repository. Git creates a hidden .git folder to store all its tracking data._
    - git add learning-log.md : _tells Git you want to include this file in your next snapshot. This is called "staging."_
    - git commit -m "Add initial learning log" : _saves the snapshot with a short message (in "") describing what changed._
7. To verfiy that commit was saved: git log
8. To confirm working directory is clean (no uncommitted changes), any new edits that need to be committed : git status
9. To view compact version fo commit history (part after -- is for output format only not crucial part of code): git log --oneline
10. To create a branch called add-resources, the checkout part swicthes to the branch while the -b is for branch and it creates: git checkout -b add-resources
***Note: branch retains the commits not the saves so its better/recommended to commit before branching***
11. To confirm that we are on new branch (should have asterisk/* before branch name): git branch
12. To check which branch you're in (shows * [branchname]): git branch
13. To delete branch (use -D for force delete): git branch -d [name]
14. To merge main/master with branch: git merge [branch-name]
- If something causes error then do: git merge --abort
15. We deleted the marker lines (====) between master and branch contents and joined them because they give options to either pick a side or concatenate without editing
16. We used the _git add [filename]_ (this is known as staging and tells Git that the file is ready to be taken a snapshot/commit of) to tell Git that merge conflict has been resolved and then committed to tie both branches together
17. To view a visual represantation of branch history: git log --oneline --graph
    - ***Make sure to type q to exit the :END view after this output***
18. To connect local repo to GitHub and push all commits:
    - git remote add origin https://github.com/bumblebee255/git-learning-log.git
    : tells Git where your remote repository lives. The name origin is the standard label for your primary remote.

    - git branch -M main
    :  renames your current branch to main if it isn't already. GitHub expects this name by default.

    - git push -u origin main
    :  uploads your entire commit history to GitHub. The -u flag links your local branch to the remote so future pushes are simpler. this 'main' refers to every file in that folder so you can use git push on the main branch of other files within that folder after this, NOT branch folders yet
    
    - git push origin _branch name_
    : uploads your feature branch so it appears in GitHub's branch list.

    ___git push__ is for local repo to remote repo (GitHub) and should be used when you make commits to the file while __git pull__ is for remote to local repo when a projet-mate or teammember makes edits to a project; __local repo and remote repo__ are two separate folders that need to be kept synced up at all times._

19. __Rebasing__:
    - We did _echo "# Team Updates" > team-updates.md_  to create a new file called team-updates.md and write a Markdown heading into it. The > redirects the text into the file instead of printing it to the terminal. It was done because we need main to have a commit that our feature branch does not have. This simulates a real scenario where a teammate pushed new work while we were building your feature.
    ### BRANCH IS BIGGER THAN FILES, SO ONE BRANCH CAN HAVE ALL FILES

You just need main to have a commit that your feature branch does not have. This simulates a real scenario where a teammate pushed new work while you were building your feature.

## Git Troubleshooting & Real-World Insights

### 1. Escaping the Vim Editor
* **The Scenario:** Running `git commit --amend` without flags opens the terminal's default command-line text editor (Vim) to edit your commit message.
* **The Solution:** To escape Vim safely without saving:
  1. Press the `Esc` key a few times to exit edit mode.
  2. Type `:q!` (quit and discard).
  3. Press `Enter` to return to your normal command line.
* **Pro-Tip:** To combine new changes into your last commit without opening Vim, stage your file first and use the `--no-edit` flag:
  ```bash
  git add learning-log.md
  git commit --amend --no-edit
  ```

### 2. GitHub Error GH007: Private Email Push Declined
* **The Scenario:** GitHub blocks pushes containing your personal email address if you have privacy protections enabled. Pushes fail with a `push declined due to email privacy restrictions` error.
* **The Solution:**
  * **Option A (Quickest):** Go to `github.com/settings/emails` and uncheck "Block command line pushes that expose my email".
  * **Option B (Privacy First):** Configure local Git to use GitHub's private "no-reply" email:
    ```bash
    git config --global user.email "your-id+username@users.noreply.github.com"
    ```

### 3. Divergent History: The "Add a README" Trap
* **The Scenario:** When initializing a repository on GitHub, checking the "Add a README" box creates an initial commit online. If you already have commits locally, your local and remote histories will **diverge**, resulting in a `[rejected] main -> main (non-fast-forward)` error.
* **The Golden Rule:**
  * **Starting fresh online:** Check "Add a README" to clone a non-empty repository.
  * **Pushing existing local code:** Leave GitHub completely empty, then link the remote and push.

### 4. Master vs. Main Branch Naming
* **The Scenario:** Windows systems often default to naming the main branch `master` during `git init`. Attempting to switch branches before renaming results in the error:
  `error: pathspec 'main' did not match any file(s) known to git`
* **The Solution:** Rename your local default branch to match modern standards before pushing:
  ```bash
  git branch -M main
  ```
# Git Learning Log: Mastering Interactive Rebase & Force-Pushing

## Goal of Step 4: Clean Up Commits with Interactive Rebase
The primary goal of this step is **professional branding and history tidying**. During active development, it is completely normal to make small, messy "work-in-progress" (WIP) commits and fix typos. However, before sharing your work with team members or displaying it on your GitHub profile, you use an **interactive rebase** to condense those messy trials into a single, cohesive, and professional unit of work with a clean commit message.

---

## Rebasing: Command-by-Command Walkthrough

### 1. Create and Switch to the Feature Branch
```bash
git checkout -b feature/interactive-rebase
```
* **Purpose**: Creates an isolated sandbox branch called `feature/interactive-rebase` so you can experiment and build features safely without touching the active `main` branch.

### 2. Simulate Messy Development
* **Action**: Made changes in `conflict-practice.md` (including typos) and committed them one by one.
* **Commits Created**:
  1. `wip` (Add a line with a typo: "lifesavr")
  2. `fix typo` (Correct "lifesavr" to "lifesaver")
  3. `more stuff` (Add another line with a typo: "interctive")
  4. `done maybe` (Correct "interctive" to "interactive")
* **Purpose**: Deliberately creating a sloppy local history of 4 commits to prepare for a cleanup demonstration.

### 3. Initiate the Interactive Rebase
```bash
git rebase -i HEAD~4
```
* **Purpose**: Launches an interactive rebase for the last 4 commits, opening a text editor (Nano) to restructure your local history.

### 4. Setting the Rebase Commands (Screen 1)
* **Command Layout**:
  ```text
  reword a1b2c3d wip
  squash e4f5g6h fix typo
  squash i7j8k9l more stuff
  squash m0n1o2p done maybe
  ```
* **Purpose**:
  * `reword`: Keeps the code changes of the first commit but pauses the rebase to let us overwrite the message from "wip" to a professional description.
  * `squash`: Melds/mixes the physical code changes from the latter 3 commits up into the first commit. This reduces 4 commits to exactly 1.
* **Syntax Spacing Rule**: Use **exactly one space** between the command (`reword`/`squash`), the commit ID, and the original message. Avoid double spaces, even if the editor highlights them differently.

### 5. Writing the New Messages (Screens 2 & 3)
* **Action**: Cleared out the messy text and substituted:
  ```text
  Add git stash lesson and interactive rebase preference
  ```
* **Purpose**: Completely replaces the old comments and typo fixes with a single, professional description.
* **Pro-Tip**: Since Windows Cursor shortcuts hijack `Ctrl+K` (waiting for a chord), use the **Backspace** key to completely delete old text inside Nano. 

### 6. Safely Updating GitHub
```bash
git push origin feature/interactive-rebase --force-with-lease
```
* **Purpose**: Overwrites your remote feature branch on GitHub with your newly squashed, 1-commit local history.
* **Why `--force-with-lease` is crucial**: A regular `git push` is blocked because local and remote branch histories are different. Using `--force-with-lease` is the industry-standard safe alternative to `--force`. It tells GitHub: *"Overwrite my branch, but only if no one else has pushed new work to it since I last fetched."*

### 7. Squash & Merge on GitHub
* **Action**: Opened the Pull Request, verified it automatically dropped from 4 commits to exactly 1 clean commit, and executed a **Squash and merge**.
* **Purpose**: Integrates the polished commit cleanly into the master `main` branch.

### 8. Synchronizing Your Local Workspace
```bash
git checkout main
git fetch origin
git reset --hard origin/main
```
* **Purpose**:
  * `git checkout main`: Switches your active directory back to the main timeline.
  * `git fetch origin`: Downloads GitHub's latest state without changing local files.
  * `git reset --hard origin/main`: Discards mismatching local commits and forces your local `main` branch to match GitHub's clean merged history perfectly.

---

## Critical Git Knowledge & Tips Learned

* **Branch vs. File Hierarchy**: A **branch** is the large timeline container representing your entire repository. A **file** is just a single document sitting inside that container. When you run Git commands, they track the branch as a whole, not files individually.
* **Git vs. Bash**: Git is a software engine that manages file changes. Bash is a terminal shell environment (the command interpreter) used to write and execute those commands.
* **Nano Comment Lines**: Lines starting with a hash (`#`) are ignored by Git. They serve purely as helpful guides inside your text editor and do not need to be manually deleted.
* **Detached HEAD / Stuck Rebases**: If you close an interactive rebase incorrectly, you can get stuck on a temporary timeline branch (`no branch, rebasing`). Use `git rebase --abort` to return safely to your branch without losing work.
* **Overriding editors directly**: To bypass terminal text editors completely when editing the latest commit message, use:
  `git commit --amend -m "your message"`