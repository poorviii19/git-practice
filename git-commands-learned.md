# My Git Commands Reference
Personal cheat sheet — updated as I learn. Each command has a short "what it does" comment.

---

## Setup (one-time)
```bash
git config --global user.name "Your Name"        # sets your commit author name
git config --global user.email "you@example.com" # sets your commit author email
git config --global init.defaultBranch main       # makes new repos default to 'main' branch
```

## Starting a repo
```bash
git init                    # turns current folder into a Git repo (creates .git/)
git status                  # shows current state: staged / unstaged / untracked files
```

## Staging & Committing
```bash
git add <file>               # stage a specific file (working dir -> staging area)
git add .                    # stage everything changed/new in current folder
git commit -m "message"      # save staged changes as a permanent snapshot (commit)
git commit --amend           # edit the most recent commit (message and/or content)
```

## Viewing history
```bash
git log                          # full commit history (hash, author, date, message)
git log --oneline                # compact history: short hash + message only
git log --oneline --graph --all  # visual graph of ALL branches + where they diverge
git show                         # full details + diff of the latest commit (HEAD)
git show HEAD~1                  # same, but for the commit before HEAD
git show <hash>                  # same, but for a specific commit
```

## Diffs
```bash
git diff              # shows unstaged changes (working dir vs staging)
git diff --staged     # shows staged changes (staging vs last commit)
```

## .gitignore
```text
# put patterns in a file named .gitignore (no quotes! plain text, one per line)
.env
*.log
```
```bash
git rm --cached <file>   # stop tracking a file that's ALREADY committed (gitignore won't work retroactively)
```

## Branching
```bash
git branch                 # list local branches (* = current one)
git branch <name>          # create a new branch (doesn't switch to it)
git switch <name>          # move to an existing branch
git switch -c <name>       # create AND switch to a new branch in one step
git branch -d <name>       # delete a branch (safe — only if merged)
git branch -D <name>       # force delete a branch (even if unmerged)
```

## Merging
```bash
git switch main            # go to the branch you want to merge INTO
git merge <branch>         # merge <branch> into your current branch
# - Fast-forward: happens if current branch hasn't moved since branching off. No merge commit.
# - True merge: happens if both branches diverged. Creates a merge commit with 2 parents.
```

## Remotes / GitHub
```bash
git remote add origin <url>    # link local repo to a GitHub repo (one-time)
git remote -v                  # show linked remotes (fetch + push URLs)
git push -u origin main        # push commits to GitHub + set upstream tracking (first time)
git push origin <branch>       # push commits from a specific branch
git push                       # push again later (works without extra args, thanks to -u)
git pull                       # fetch + merge latest changes from GitHub into current branch
```

## Reading branch state
```bash
git branch                      # lists local branches, * marks current one
git status                      # also tells you "ahead of origin/main by N commits" — how many local commits aren't pushed yet
```

## Confirming fast-forward vs true merge (how to tell from output/log)
```bash
# Fast-forward merge:
# - Git literally prints "Fast-forward" in the output
# - In the graph, both branch labels end up pointing at the SAME commit
# - No new merge commit is created

# True merge:
# - Git prints "Merge made by the 'ort' strategy" (or opens editor for a merge message)
# - The resulting commit has TWO parents (visible as a fork + rejoin "diamond" shape in the graph)
# - Happens when both branches have diverged (both moved independently from their common ancestor)
```

## Rebasing
```bash
git switch feature-branch     # go to the branch you want to move
git rebase main                # replay feature-branch's commits on top of latest main
# - Creates NEW commit hashes (old ones still exist but are abandoned)
# - Result: straight-line history, no merge commit, no diamond shape
# - RULE: never rebase a branch other people are also working on/pulling from
```

## Force-pushing after a rebase
```bash
git push --force-with-lease origin <branch>
# needed because rebase rewrote history — remote has the OLD commit hashes
# --force-with-lease is safer than --force: fails if someone else pushed changes you haven't seen
git push --force-with-lease --set-upstream origin <branch>
# use this if the branch has no upstream tracking yet
```

## Resolving a merge conflict
```bash
git merge <branch>     # if this fails with CONFLICT, follow these steps:

# 1. Open the conflicted file(s). Git inserts markers:
#    <<<<<<< HEAD          <- your current branch's version starts here
#    (your version's content)
#    =======                <- divider
#    (incoming branch's content)
#    >>>>>>> branch-name    <- incoming branch's version ends here

# 2. Manually edit the file: delete the markers, keep whichever content (or a mix) you want

git add <file>          # 3. mark the conflict as resolved
git commit               # 4. finishes the merge with a merge commit
# escape hatch if things go wrong mid-conflict (before committing):
git merge --abort        # cancels the merge, returns to pre-merge state
```

## Cherry-pick
```bash
git log --oneline <branch>     # find the hash of the specific commit you want
git cherry-pick <hash>          # applies JUST that one commit onto your current branch
# - Creates a NEW commit hash (like rebase), keeps original author + date
# - If the commit's changes are already present in your branch, cherry-pick reports "empty" —
#   nothing to do, because there's no new change to apply
git cherry-pick --skip           # skip an empty/problematic cherry-pick in progress
git cherry-pick --abort           # cancel a cherry-pick entirely
```

## Stash
```bash
git stash                 # saves uncommitted changes (staged + unstaged), cleans working directory
git stash list              # see all stashed entries
git stash pop                # reapply the most recent stash AND remove it from the list
git stash apply               # reapply but KEEP it in the stash list (use if unsure)
git stash push -m "message"    # stash with a custom label, easier to find later
# use case: need to switch branches urgently without committing half-done work
```

---

## Concepts (not commands, but need to remember)

- **Working directory** → where you edit files
- **Staging area** → draft of your next commit (`git add` puts things here)
- **Commit** → permanent saved snapshot with a unique hash
- **HEAD** → pointer to where you currently are (usually points at a branch)
- **Branch** → a movable label pointing at a commit
- **Fast-forward merge** → target branch just moves forward, no new commit
- **True/3-way merge** → both branches diverged, so Git creates a merge commit with 2 parents
- **`git push` only sends commits** — never staged-but-uncommitted changes
- **Fast-forward merge** happens only if the branch you're merging INTO hasn't moved since you branched off
- **True merge (merge commit)** happens when both branches diverged — the merge commit has 2 parents
- **Rebase rewrites history** — new hashes, straight-line result. Never rebase shared/public branches.
- **Merge vs rebase rule of thumb:** "rebase local, merge shared"
- **Cherry-pick** = copy ONE specific commit onto another branch, without pulling in everything else
- **Stash** = temporary clipboard for uncommitted work, so you can switch branches cleanly

---

*(To be continued: reset vs revert, reflog, GitHub PRs, conventional commits, semantic versioning, tags/releases...)*
