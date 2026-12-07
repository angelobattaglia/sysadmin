# Git

Git keeps track of every change you make to a project. You can see what changed, when and why, go back to any earlier version, and work on several things at once without them getting in each other's way. GitHub and GitLab are websites that host Git repositories, so you can back them up and share them with other people.

This page collects the commands I actually use, with an explanation of what each one does. To go deeper, the [Pro Git book](https://git-scm.com/book/en/v2) is free online and very well written.

## First-time setup

Before your first commit on a new machine, tell Git who you are. Every commit records a name and an email address, and GitHub uses the email to link commits to your account, so use the one you signed up with.

```shell
git config --global user.name "John Doe"
git config --global user.email "john@doe.net"
```

> **Keeping your email private:** GitHub gives you a no-reply address (something like `12345678+username@users.noreply.github.com`) under *Settings → Emails*. Use that instead if you'd rather not have your real address in public commit history.

A few more settings worth setting once:

```shell
git config --global core.editor nvim
git config --global init.defaultBranch main
git config --global pull.rebase false
```

- `core.editor` is the editor Git opens when it needs you to write something, such as a commit message or a rebase plan.
- `init.defaultBranch` is the name of the first branch in new repositories. GitHub uses `main`, while Git's own default is `master`. Either works, but things are less confusing when they match.
- `pull.rebase false` tells `git pull` to merge when both your branch and the remote have new commits (the classic behavior). If you haven't picked an option, recent Git versions stop and ask you to choose.

`--global` saves these settings in `~/.gitconfig`, so they apply to every repository on your account. Inside a repository, leave out `--global` to change a setting for that repository only. That's handy when you use more than one account, see [Several GitHub accounts on one machine](SSH_GPG.md#several-github-accounts-on-one-machine).

To see every setting and which file it comes from:

```shell
git config --list --show-origin
```

## How Git thinks about your files

It helps to know that your changes can live in three places:

1. **The working directory:** the files as you see them in the folder. You edit these freely.
2. **The staging area** (also called the *index*): the changes you've picked to go into the next commit. `git add` puts them there.
3. **The repository:** the history of commits, stored in the hidden `.git` folder. `git commit` takes whatever is staged and saves it as a new commit.

The staging area is what lets you commit only part of your work. Say you fixed a bug and also tidied up an unrelated file: you can stage and commit the fix on its own, then the tidy-up separately, and the history stays easy to read.

Whenever you're unsure what's going on, run:

```shell
git status
```

It tells you which branch you're on, what's staged, what's changed but not staged yet, and which files Git isn't tracking. It usually suggests the command you need next, too.

## Starting a repository

### Cloning an existing one

```shell
git clone git@github.com:your-username/project.git
```

This creates a `project` folder with the full history in it, and sets up the remote (called `origin`) so you can push and pull straight away.

That `git@github.com:...` address uses SSH, which needs an SSH key set up first (see [SSH and GPG](SSH_GPG.md)). The `https://github.com/your-username/project.git` form works without one, but you'll have to sign in when you push: GitHub doesn't accept your account password for Git, so Git opens a browser window to log in, or asks for a personal access token.

### Starting from scratch and putting it on GitHub

First, create an **empty** repository on GitHub: don't let it add a README, a license or a `.gitignore` (the next section explains why). Then, in your project folder:

```shell
git init
git add .
git commit -m "First commit"
git remote add origin git@github.com:your-username/project.git
git push -u origin main
```

What each line does:

- `git init` turns the current folder into a Git repository, by creating the hidden `.git` folder.
- `git add .` stages everything in the folder. If there are files you don't want in the repository, create a `.gitignore` first (see [Ignoring files](#ignoring-files)).
- `git commit -m "..."` saves the first commit.
- `git remote add origin <url>` tells your local repository where the GitHub copy lives. `origin` is just a name: the usual one for "the main remote".
- `git push -u origin main` uploads the `main` branch. `-u` links your local `main` to `origin/main`, so from now on a plain `git push` or `git pull` knows where to go.

If your branch is called `master` (because `init.defaultBranch` wasn't set yet), either push `master` instead or rename the branch first with `git branch -M main`.

### "fatal: refusing to merge unrelated histories"

You get this when the GitHub repository already has a commit of its own (say, a README that GitHub created for you) and you try to pull it into a local repository that has its own first commit. The two histories have no commit in common, so Git won't join them unless you say that's really what you want:

```shell
git pull origin main --allow-unrelated-histories
```

Fix any conflicts (usually just the README), commit, and push. There's a good explanation [on Stack Overflow](https://stackoverflow.com/questions/37937984/git-refusing-to-merge-unrelated-histories-on-rebase).

## The everyday loop

```shell
git status                             # what has changed?
git diff                               # show the changes line by line
git add file1.txt file2.txt            # stage specific files
git commit -m "Fix crash on empty input"
git push
```

Some useful variations:

- `git add .` stages every change in the current folder and below, deleted files included. `git add -A` does the same for the whole repository.
- `git diff --staged` shows what's staged, which is exactly what's about to go into the commit.
- `git commit -a -m "..."` stages every *modified* file Git already tracks and commits in one go. It skips brand-new files, so those still need a `git add`.
- `git pull` brings in new commits from the remote, whether other people's or your own from another machine. More on that under [Remotes](#remotes).

A good commit message has a short first line (around 50 characters) that says what the commit does, written as a command: "Fix crash on empty input", not "Fixed" or "Fixes". If there's more to say, leave a blank line and explain the *why* underneath.

## Ignoring files

A `.gitignore` file in the root of the repository lists files and folders Git should pretend not to see: build output, logs, editor leftovers, secrets. One pattern per line:

```text
# build output
build/
# logs
*.log
# local secrets
.env
```

Commit the `.gitignore` itself, so the same rules apply for everyone working on the project.

`.gitignore` only affects files Git isn't tracking yet. If a file was already committed before you added it to `.gitignore`, Git keeps tracking it. To remove it from the repository but keep it on your disk:

```shell
git rm --cached .env
git rm -r --cached build/      # for a whole folder
git commit -m "Stop tracking .env and build output"
```

> **Committed a real secret?** If the file contained a password or an API key, this isn't enough: it's still in the history, and anyone who cloned the repository has it. Treat the secret as leaked and change it.

## Looking at the history

```shell
git log --oneline --graph --all --decorate
```

- `--oneline` shows one line per commit: the short hash and the message.
- `--graph` draws the branches and merges as lines on the left.
- `--all` includes every branch, not just the one you're on.
- `--decorate` labels commits with branch and tag names (recent Git versions do this by default).

That's a lot to type, so give it a short name:

```shell
git config --global alias.lg "log --oneline --graph --all --decorate"
```

Now `git lg` does the same thing.

To see just the latest commit:

```shell
git log -1
```

```text
commit 3f9c2a1e8b7d6c5f4e3a2b1c0d9e8f7a6b5c4d3e
Author: Jane Doe <jane@example.com>
Date:   Wed Apr 30 16:00:00 2025 +0200

    Fix typo in README and update installation instructions
```

To see what a commit changed:

```shell
git show --stat           # latest commit, with a summary of the changed files
git show --name-only      # latest commit, just the file names
git show 3f9c2a1          # a specific commit, with the full diff
```

You never need to type the whole hash: the first seven or so characters are enough.

### What HEAD means

You'll see `HEAD` all over the place. It just means "where you are right now". Normally it points to the branch you're on, which in turn points to that branch's latest commit. `HEAD~1` is the commit before that, `HEAD~2` the one before that, and so on.

## Branches

A branch is a label that points at a commit. Creating one is instant, and every new commit you make moves the label forward. The usual habit is one branch per feature or fix, so that `main` always stays in a working state.

```shell
git branch          # local branches; * marks the one you're on
git branch -r       # branches on the remote
git branch -a       # both
```

In the output of `git branch -a`, remote branches show up as `remotes/origin/...`, in red.

Create a branch and switch to it, or switch to one that already exists:

```shell
git switch -c my-feature     # create a new branch and switch to it
git switch main              # switch to an existing branch
```

> **`switch` or `checkout`?** Older guides use `git checkout -b my-feature` and `git checkout main`, which do exactly the same thing. `git checkout` did so many different jobs that Git 2.23 split it into `git switch` (for branches) and `git restore` (for files). Both styles still work.

If you have uncommitted changes when you switch, Git brings them along, unless they'd clash with the other branch, in which case it refuses. Run `git stash` to set your changes aside, switch, and `git stash pop` later to bring them back.

The first time you push a new branch, link it to the remote:

```shell
git push -u origin my-feature
```

Delete a branch once you're done with it:

```shell
git branch -d my-feature              # refuses if the branch isn't merged yet
git branch -D my-feature              # deletes it anyway
git push origin --delete my-feature   # deletes it on the remote
```

## Merging

To bring the work from `my-feature` into `main`, switch to the branch you want to merge *into*, then merge the other one:

```shell
git switch main
git merge my-feature
```

This can go two ways:

- **Fast-forward:** if `main` hasn't moved since you created `my-feature`, Git simply moves the `main` label forward to the latest commit of `my-feature`. No new commit is created.
- **Merge commit:** if both branches have new commits, Git combines them in a new *merge commit* with two parents. It opens your editor for the commit message; the default one is fine.

You can merge several branches in one go (`git merge branch-one branch-two`), although one at a time is usually easier to follow.

### Merge conflicts

When both branches changed the same lines, Git can't decide which version wins, so it stops and asks you. `git status` lists the conflicted files, and inside each one the clashing part looks like this:

```text
<<<<<<< HEAD
the version on your current branch
=======
the version from the branch you're merging
>>>>>>> my-feature
```

Edit that section into what it should be, delete the marker lines, then finish the merge:

```shell
git add the-file.txt
git commit
```

Changed your mind halfway through? `git merge --abort` puts everything back the way it was before the merge.

## Remotes

A remote is another copy of the repository, usually on GitHub or GitLab. `origin` is the conventional name for the main one.

```shell
git remote -v                                                   # list remotes and their URLs
git remote add gitlab git@gitlab.com:your-username/project.git  # add another one
git remote rename gitlab backup                                 # rename it
git remote remove backup                                        # remove it
git remote set-url origin git@github.com:your-username/project.git
```

Remote names are single words, without spaces. `set-url` changes where a remote points, which is how you switch a repository from HTTPS to SSH.

### fetch and pull

- `git fetch` downloads new commits from the remote but doesn't touch your branches. You can look at what came in before doing anything with it: `git log main..origin/main` lists the commits on `origin/main` that your `main` doesn't have yet.
- `git pull` is `git fetch` followed by `git merge`: it downloads and merges the remote branch into your current branch in one step.

```shell
git pull                  # the branch your current branch is linked to (set by push -u)
git pull origin main      # or say exactly which one
```

### Pushing to several remotes at once

Git has no built-in `git push all`, but you can create a remote called `all` that pushes to several places:

```shell
git remote add all git@github.com:your-username/project.git
git remote set-url --add --push all git@github.com:your-username/project.git
git remote set-url --add --push all git@gitlab.com:your-username/project.git
git push all main
```

Repeating the GitHub URL as a push URL is on purpose. As soon as a remote has any push URL, Git stops using its regular URL for pushing, so every destination has to be listed.

## Undoing things

| I want to... | Command |
|--------------|---------|
| Throw away my changes to one file | `git restore file.txt` |
| Unstage a file, but keep the changes | `git restore --staged file.txt` |
| Throw away *all* uncommitted changes | `git reset --hard` |
| Put my changes aside for a moment | `git stash` (and `git stash pop` to get them back) |
| Fix the last commit's message | `git commit --amend` |
| Add a forgotten file to the last commit | `git add forgotten.txt`, then `git commit --amend --no-edit` |
| Undo the last commit, but keep its changes | `git reset --soft HEAD~1` |
| Delete the last commit and its changes | `git reset --hard HEAD~1` |
| Undo a commit that's already pushed and shared | `git revert <hash>` |

A few words of warning:

- `git reset --hard` is one of the few Git commands that destroys work for good: uncommitted changes are gone, with no undo. Files Git has never tracked survive it. To remove those too, use `git clean -fd`, but run `git clean -nd` first to see what it would delete.
- `git revert` doesn't erase anything. It adds a new commit that does the opposite of the old one, which makes it the safe choice on branches other people have already pulled.
- `git restore file.txt` is the modern version of `git checkout -- file.txt`.

### Rewriting older commits: interactive rebase

To change a commit further back, like fixing a typo in its message, deleting it, or combining it with another one, use an interactive rebase:

```shell
git rebase -i HEAD~3
```

Your editor opens with the last three commits, oldest first:

```text
pick a1b2c3d Add install instructions
pick b2c3d4e Fix explaination of the config
pick c3d4e5f Update README
```

Change the word at the start of a line to tell Git what to do with that commit:

| Word | What happens to the commit |
|------|----------------------------|
| `pick` | Kept as it is. |
| `reword` | Kept, but Git lets you rewrite its message. |
| `edit` | Git stops there so you can change its content. |
| `squash` | Combined with the commit above it, keeping both messages. |
| `fixup` | Combined with the commit above it, dropping this one's message. |
| `drop` | Deleted. Deleting the line does the same. |

To fix the typo above, change `pick b2c3d4e` to `reword b2c3d4e`, then save and close the editor. Git opens the commit message; correct "explaination" to "explanation", save and close again, and you're done.

With `edit`, Git stops at that commit instead. Make your changes, `git add` them, run `git commit --amend`, then `git rebase --continue` to carry on. If anything goes wrong along the way, `git rebase --abort` puts everything back as it was.

### Force-pushing rewritten history

`--amend`, `reset` and `rebase` all rewrite history: they replace commits with new ones that have different hashes. If the old commits were already pushed, GitHub rejects a normal push, because the two histories no longer match. To overwrite the remote with your version:

```shell
git push --force-with-lease
```

This is safer than `git push --force` (or the `git push origin +HEAD` you'll see in older guides). It refuses to push if someone else has pushed to the branch in the meantime, so you can't wipe out their work without noticing.

> **Only rewrite history on branches that are yours alone.** If other people have already pulled the old commits, rewriting them leaves everyone with a mess to sort out. On shared branches, use `git revert` instead.

## Tags

A tag is a permanent name for a specific commit, typically a release such as `v1.0`. Unlike a branch, a tag never moves.

```shell
git tag v1.0                            # tag the current commit
git tag v0.9 3f9c2a1                    # tag an older commit: the name comes first, then the hash
git tag -a v1.1 -m "Second release"     # annotated tag: also stores who made it, when, and a message
git tag                                 # list all tags
```

Annotated tags are the better choice for releases, because they record who made them and why.

Tags aren't pushed along with your commits; push them explicitly:

```shell
git push origin v1.0      # one tag
git push origin --tags    # all of them
```

## Contributing to someone else's project

This is the standard GitHub workflow when you don't have permission to push to a project directly.

### 1. Fork it

On the project's GitHub page, click **Fork** in the top-right corner. This creates your own copy of the repository under your account, which you *can* push to.

### 2. Clone your fork

Clone your fork, not the original, and add the original as a second remote called `upstream`:

```shell
git clone git@github.com:your-username/project.git
cd project
git remote add upstream https://github.com/original-owner/project.git
```

Now `origin` is your fork, where you push, and `upstream` is the original project, where you pull updates from.

Already cloned the original instead of your fork? No need to start over. Rename its remote to `upstream` and add your fork as `origin`:

```shell
git remote rename origin upstream
git remote add origin git@github.com:your-username/project.git
```

### 3. Create a branch

```shell
git switch -c fix-readme-typo
```

Working on a branch keeps your `main` clean, and lets you have several pull requests open at the same time.

### 4. Commit and push

Make your changes and commit them as usual, then push the branch to your fork:

```shell
git push -u origin fix-readme-typo
```

### 5. Open the pull request

Go to your fork on GitHub. You'll see a banner offering **Compare & pull request**. Click it, give the pull request a clear title and description, and click **Create pull request**.

The maintainers then review it. If they ask for changes, commit and push them to the same branch: the pull request updates by itself.

### Keeping your fork up to date

The original project keeps moving while you work. Before starting a new branch, bring your `main` up to date with it:

```shell
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

GitHub's **Sync fork** button on your fork's page does the same for the copy on GitHub; after using it, run `git pull` locally.

### Merging a pull request (when it's your repository)

On the pull request's page, look through the *Files changed* tab. If GitHub reports conflicts, resolve them either in the browser (for simple ones) or locally, by merging `main` into the branch and pushing it again. Then click **Merge pull request**.

### After a pull request is merged

Update your local `main` and delete the branch you no longer need:

```shell
git switch main
git pull                          # in a fork, pull from upstream: git pull upstream main
git branch -d fix-readme-typo
```

## Still to write up

- Worktrees (`git worktree`): having several branches checked out at once, each in its own folder.
- Bare repositories.
- Submodules.
