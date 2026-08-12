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
## Git Rebase: Creating a Clean Linear History

> **Key Concept**: Rebasing replays your feature branch commits on top of main's latest commit, transforming your feature branch into a direct, linear extension of main. This allows Git to perform a fast-forward merge cleanly without generating an extra merge commit.

19. To create and switch to a feature branch for rebasing: git checkout -b feature/rebase-practice
20. To simulate a teammate pushing new work to the remote main branch while you are working:
    - Make your edits on your feature branch, stage, and commit them first.
    - git checkout main : _switches you back to the main timeline._
    - echo "# Team Updates" > team-updates.md : _creates a brand-new file with a title heading so main is one commit ahead._
    - git add team-updates.md
    - git commit -m "Add team updates file" : _saves the teammate's commit on main._
21. To rebase your feature branch on top of main's latest changes:
    - git checkout feature/rebase-practice : _switch back to your feature branch._
    - git rebase main : _rewinds your branch to the split point, pulls main's newest commits underneath, and replays your commits cleanly on top._
22. To bring rebased feature branch changes back into main cleanly (Fast-Forward Merge):
    - git checkout main
    - git merge feature/rebase-practice : _Git moves the main pointer forward without creating a messy merge commit because the timeline is already a straight line. (If any tiny history split remains, Git may create an 'ort' merge commit instead—this is perfectly safe too!)._
    - git push origin main : _pushes the updated main to GitHub._

### Interactive Rebase: Polishing and Squashing Commits

23. To create a feature branch for interactive rebasing (cleaning up commits): git checkout -b feature/interactive-rebase
24. To prepare messy work-in-progress (WIP) commits for practice:
    - Make a small edit (with a typo), stage, and commit with git commit -m "wip".
    - Fix the typo, stage, and commit with git commit -m "fix typo".
    - Repeat this process with another commit ("more stuff") and final fix ("done maybe").
    - git push -u origin feature/interactive-rebase : _pushes your messy branch to GitHub so you can compare the clean version later._
25. To view your messy history before rebasing: git log --oneline -5
26. To launch the interactive rebase editor for your last 4 commits: git rebase -i HEAD~4
27. To edit the to-do list in the first Nano screen (Screen 1):
    - Change the first line's command from pick to reword : _tells Git to keep the code but let us rewrite its message._
        1. Pick (p): Keep the commit and its message exactly as-is.
        2. Reword (r): Keep the commit's code changes, but edit the commit message.
        3. Squash (s): Merge the commit's code changes into the previous commit and combine their commit messages.
    - Change the remaining three lines from pick to squash : _folds these commits into the first one, keeping all code but removing messy comments._
    - Use EXACTLY one space between commands, IDs, and messages (multiple spaces can confuse Git!).
    - Save and exit: Ctrl+O > Enter > Ctrl+X.
28. To write your clean commit messages in the following Nano screens:
    - In Screen 2 (Reword): Backspace the "wip" text and write your clean message: "Add git stash lesson and interactive rebase preference". Save and exit.
    - In Screen 3 (Squash): Hold down BACKSPACE to completely delete all default text and helper comments on the screen (since Windows Cursor shortcuts hijack Ctrl+K, backspacing is the safest way). Once empty, write the same clean message. Save and exit.
29. To overwrite the messy history on GitHub with your clean local commit: git push origin feature/interactive-rebase --force-with-lease
    - ***The --force-with-lease flag is the safe, professional version of --force. It tells GitHub to overwrite your branch, but only if no teammates have pushed new work to it since you last fetched.***
30. To finalize the feature on GitHub:
    - Open your Pull Request and verify it has automatically dropped from 4 commits to exactly 1 clean commit.
    - Click Squash and merge, then Confirm squash and merge.
31. To safely synchronize your local main branch with GitHub after merging:
    - git checkout main
    - git fetch origin : _downloads the latest state from GitHub without changing local files._
    - git reset --hard origin/main : _discards mismatched local history and forces your local main to match GitHub perfectly._

## Git Stash: Context-Switching & Saving Work-in-Progress (WIP)

32. To create a branch to practice stashing (saving work-in-progress): git checkout -b stash-practice
33. To temporarily shelf your uncommitted changes and clean your workspace: git stash
    - _Acts as a clipboard for your folder. Reverts your working files back to match the last commit so you can switch branches cleanly without committing half-finished work._
34. To view all currently stashed items on your computer: git stash list
35. To restore your stashed changes and clean up the list: git stash pop
    - _Applies the most recent stashed changes back into your files (they will appear in red as unstaged changes) and automatically deletes (drops) that backup entry from the stash list._
36. ***Advanced Multi-Stash Tip:***
    - git stash pop stash@{n} : _restores the specific stash at index n and deletes it._
    - git stash apply stash@{n} : _restores the changes from stash n but keeps the backup on your stash list (great for applying the same changes across multiple branches!)._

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
## Resources
- [Learn Git Fundamentals](https://learn.nextwork.org/projects/8bf3bcb5-a70d-418a-9c76-251365f69028) - Hands-on practice with Git basics
- [Collaborate with Pull Requests](https://learn.nextwork.org/projects/3ac00a14-cbfc-476a-9a2f-2d9b678880b9) - Hands-on practice with branches, PRs, and merge strategies
- [Pro Git Book](https://git-scm.com/book/en/v2) - Free comprehensive Git reference
- [GitHub Docs](https://docs.github.com) - Official GitHub documentation
- [Oh My Git!](https://ohmygit.org) - Interactive game to learn Git

## Next Steps
- Learn about rebasing and interactive rebase
- Explore GitHub Actions for automation
- Practice contributing to open source projects