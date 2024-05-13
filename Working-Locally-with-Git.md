[Training manual](https://githubtraining.github.io/training-manual/book.pdf)
---

## Creating a Local Copy of the repo

1. Navigate to the Code tab of the repository on GitHub.
2. Click Clone or download.
3. Copy the clone URL to your clipboard.
4. Open your command line application.
5. Retrieve a full copy of the repository from GitHub: `git clone <CLONE-URL>`
6. Once the clone is complete, cd into the new directory created by the clone operation: `cd <REPOSITORY-NAME>`
7. Verify the current state of your repository and the files it contains. `git status`

## New Branches

`git branch <BRANCH-NAME>`

To create a new branch and switch to it:

`git checkout -b ＜new-branch＞`

## Switching Branches

`git checkout <BRANCH-NAME>`

## Using Branches locally

`git branch`

`git branch -a`

## The Two Stage Commit

To make a file part of the version controlled directory we will first do a git add and then we will do a git commit.

1. First, let's check the status of our working tree: `git status`
2. Move the file from the working tree to the staging area: `git add my-file.md`
3. Let's see what happened: `git status`
4. Now let's take our first snapshot: `git commit`
5. Git will open your default text editor to request a commit message. Simply type your message on the top line of
the file. Any line without a # will be included in the commit message.
6. Save and close the commit message
7. Let's take another look at our repository status: `git status`

## Pushing Your Changes to GitHub

` git push`

> `git push --set-upstream origin new-test-branch`
> To push the current branch and set the remote as upstream

> `git config --global credential.helper wincred`
> To cache your credentials

## Git checkout a remote branch

First, `git fetch --all` then `git checkout ＜remotebranch＞`

Checkout a new local branch and reset it to the remote branches last commit:

`git checkout -b ＜branchname＞`

`git reset --hard origin/＜branchname＞`

## Initializing a New Local Repository

1. Navigate to the directory where you will place your repo ( cd .. to get back to the parent folder).
2. Create a new directory and initialize it as a git repository: `git init repo-name-here`
3. CD into your new repository: cd repo-name-here
4. Create an empty new file named README.md :
> Bash: `touch README.md`
>
> PowerShell: `Out-File README.md`
5. Add and commit the README.md file.

> Generate some files and commits
>
> Bash:
> `for d in {1..6}; do touch "file${d}.md"; git add "file${d}.md"; git commit -m "adding file ${d}"; done`
>
> PowerShell:
> `for ($d=1; $d -le 6; $d++) { Out-File file$d.md; git add file$d.md; git commit -m "adding file$d.md"; }`