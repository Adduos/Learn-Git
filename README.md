# Git Course for Beginners

  ## Lesson 1: Git and GitHub are different

  Git is software on your computer. It records versions of your project.

  GitHub is a website that stores a copy of your Git repository online.

  Think of Git like this:

  Your files → Staging area → Local Git history → GitHub
                git add        git commit         git push

  To bring changes back from GitHub:

  GitHub → Your computer
            git pull

  ### The four important locations

  1. Working directory: files you are currently editing.
  2. Staging area: changes selected for the next commit.
  3. Local repository: commits stored on your computer.
  4. Remote repository: commits stored on GitHub.

  ———

  ## Lesson 2: Always start with git status

  The most useful Git command is:

  git status

  It tells you:

  - Your current branch.
  - Which files changed.
  - Which files are staged.
  - Whether you are ahead of or behind GitHub.
  - Whether there is a merge conflict.

  Use it before and after every important Git operation:

  git status
  git add README.md
  git status
  git commit -m "Update README"
  git status

  You can also inspect unstaged changes:

  git diff

  Inspect staged changes:

  git diff --staged

  ———

  ## Lesson 3: Creating commits

  A commit is a saved snapshot of your project.

  Suppose you changed README.md.

  ### Step 1: Inspect the change

  git status
  git diff

  ### Step 2: Stage the file

  git add README.md

  ### Step 3: Create a commit

  git commit -m "Update project documentation"

  ### Step 4: Push it

  git push

  To commit several specific files:

  git add README.md package.json main.js
  git commit -m "Add application setup"

  To stage every changed file:

  git add .

  Be careful with git add .: inspect git status first so you do not accidentally commit secrets, generated files, or large files.

  ———

  ## Lesson 4: Starting a project correctly

  There are two common situations.

  ### Situation A: The GitHub repository already exists

  If GitHub already has a README, license, or other commit, clone it:

  git clone https://github.com/OpenClassCraft/Mod-Creator.git
  cd Mod-Creator

  Then copy or create your project files inside that folder:

  git status
  git add .
  git commit -m "Add creator application"
  git push

  Cloning connects the local and GitHub histories automatically.

  ### Situation B: You already have a local project

  Initialize Git locally:

  cd your-project
  git init
  git add .
  git commit -m "Initial commit"
  git branch -M main
  git remote add origin https://github.com/OWNER/REPOSITORY.git
  git push -u origin main

  In this situation, create a completely empty GitHub repository. Do not ask GitHub to add a README, .gitignore, or license.

  Otherwise, the local project and GitHub repository start with different commits—the exact problem you encountered.

  ———

  ## Lesson 5: Understanding remotes

  A remote is a saved name for a GitHub repository.

  The conventional name is origin.

  Inspect it:

  git remote -v

  Example:

  origin  https://github.com/OpenClassCraft/Mod-Creator.git (fetch)
  origin  https://github.com/OpenClassCraft/Mod-Creator.git (push)

  Add a remote only when one does not already exist:

  git remote add origin https://github.com/OpenClassCraft/Mod-Creator.git

  If origin already exists, change its address:

  git remote set-url origin https://github.com/OpenClassCraft/Mod-Creator.git

  ### Common error

  fatal: remote origin already exists

  It means you used git remote add origin when origin was already configured.

  Check it and update it:

  git remote -v
  git remote set-url origin CORRECT_URL

  ———

  ## Lesson 6: Push, fetch, and pull

  ### git push

  Sends local commits to GitHub:

  git push

  The first push of a new branch commonly uses:

  git push -u origin main

  The -u connects local main with GitHub’s main. After that, you can normally use:

  git push
  git pull

  ### git fetch

  Downloads information from GitHub without modifying your working files:

  git fetch origin

  This is useful when you want to inspect remote changes safely.

  ### git pull

  Downloads remote commits and integrates them into your branch:

  git pull

  Conceptually:

  git pull = git fetch + git merge

  A safe everyday workflow is:

  git pull
  # Edit files
  git status
  git add .
  git commit -m "Describe the change"
  git push

  ———

  ## Lesson 7: Understanding branches

  A branch is a movable label pointing to a series of commits.

  Inspect branches:

  git branch

  The current branch has an asterisk:

  * main

  Create and switch to a feature branch:

  git switch -c add-login-page

  Make and commit your changes:

  git add .
  git commit -m "Add login page"
  git push -u origin add-login-page

  Return to main:

  git switch main

  Update it:

  git pull

  Branches let you work on features without immediately changing main.

  ———

  ## Lesson 8: The non-fast-forward error

  Your push produced:

  ! [rejected] main -> main (non-fast-forward)
  error: failed to push some refs

  This means GitHub has a commit that your local branch does not contain.

  In your repository:

  Local:   f676c01  Creator Kit
  Remote:  6df75a2  Initial commit containing LICENSE

  Git blocks the push because accepting it normally would lose the remote history.

  Usually, fix it with:

  git pull
  git push

  Your two repositories were created independently, so Git also needs:

  git pull --no-rebase --allow-unrelated-histories origin main
  git push -u origin main

  --allow-unrelated-histories means:

  > I understand these histories were created separately. Combine them.

  You normally need this only once.

  ———

  ## Lesson 9: Merge conflicts

  A conflict occurs when local and remote commits change the same part of a file.

  Git may place markers inside the file:

  <<<<<<< HEAD
  Your local version
  =======
  The GitHub version
  >>>>>>> origin/main

  Choose the content you want and remove all three marker lines.

  Then finish the merge:

  git add conflicted-file
  git commit -m "Resolve merge conflict"
  git push

  To see every conflicted file:

  git status

  Do not panic when a conflict occurs. Your work has not disappeared; Git is asking you to choose between two versions.

  ———

  ## Lesson 10: Undoing mistakes safely

  ### Unstage a file but keep its changes

  git restore --staged filename

  ### Discard an uncommitted change

  git restore filename

  Warning: this deletes the uncommitted changes in that file.

  ### Correct the previous commit message

  git commit --amend -m "Correct commit message"

  Use --amend carefully if the commit has already been pushed.

  ### Temporarily save unfinished work

  git stash

  Restore it later:

  git stash pop

  ### Reverse a committed change safely

  git revert COMMIT_ID

  git revert creates a new commit that reverses an older commit. It is generally safer than rewriting shared history.

  ———

  ## Commands to avoid until you are comfortable

  Be cautious with:

  git reset --hard
  git clean -fd
  git push --force

  These commands can delete work or overwrite shared history.

  If you believe you need one, first run:

  git status
  git log --oneline --decorate -10

  Then make sure you understand exactly what will be removed.

  ———

  # Your daily Git workflow

  Use this workflow when working alone:

  # Before starting
  git status
  git pull

  # Work on your files

  # Review what changed
  git status
  git diff

  # Save a snapshot
  git add .
  git diff --staged
  git commit -m "Clear description of the change"

  # Upload it
  git push

  For team projects, use a separate branch:

  git switch main
  git pull
  git switch -c feature-name

  # Work on files

  git add .
  git commit -m "Implement feature"
  git push -u origin feature-name

  Then open a pull request on GitHub.

  ———

  # Practice exercise

  Create a disposable Git repository:

  mkdir git-practice
  cd git-practice
  git init

  Create notes.txt, then practice:

  git status
  git add notes.txt
  git commit -m "Add notes"
  git log --oneline

  Edit notes.txt again:

  git diff
  git add notes.txt
  git diff --staged
  git commit -m "Update notes"
  git log --oneline

  Create a branch:

  git switch -c experiment

  Change the file and commit:

  git add notes.txt
  git commit -m "Experiment with notes"

  Compare the branches:

  git log --oneline --all --graph --decorate

  That last command is one of the best ways to understand Git history visually.

  ———

  # Essential commands cheat sheet

  git status                         # What is happening?
  git diff                           # What did I change?
  git add filename                   # Stage a file
  git add .                          # Stage everything
  git diff --staged                  # What will be committed?
  git commit -m "Message"            # Create a snapshot
  git log --oneline --graph --all    # View history
  git pull                           # Download and integrate changes
  git push                           # Upload commits
  git branch                         # List branches
  git switch branch-name             # Change branches
  git switch -c new-branch           # Create a branch
  git remote -v                      # Show GitHub destination
  git stash                          # Temporarily store changes
  git stash pop                      # Restore stored changes

  The most important habit is this:

  git status

  Whenever you are confused, stop and run it before trying another command.
