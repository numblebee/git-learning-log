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
8. To confirm working directory is clean (no uncommitted changes) : git status
9. To view compact version fo commit history (part after -- is for output format only not crucial part of code): git log --oneline
10. To create a branch called add-resources, the checkout part swicthes to the branch while the -b is for branch and it creates: git checkout -b add-resources
***Note: branch retains the commits not the saves so its better/recommended to commit before branching***
11. To confirm that we are on new branch (should have asterisk/* before branch name): git branch
12. To check which branch you're in (shows * [branchname]): git branch
13. To delete branch (use -D for force delete): git branch -d [name]
14. To merge main/master with branch: git merge [branch-name]
15. We deleted the marker lines (====) between master and branch contents and joined them because they give options to either pick a side or concatenate without editing
16. We used the _git add [filename]_ (this is known as staging and tells Git that the file is ready to be taken a snapshot/commit of) to tell Git that merge conflict has been resolved and then committed to tie both branches together
17. To view a visual represantation of branch history: git log --oneline --graph


## Ultimate Takeaway
- __GIT CHANGES CHANGES OVER TIME__
- __This is for Merging Conflic purposes only; do not try at home__
- Git tracks changes __to__ files __over__ _time_
- Branches let you experiment __without__ affecting the main project
- You can __merge__ branches back together when ready

