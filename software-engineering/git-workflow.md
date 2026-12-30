# Git Workflow — Everyday Engineering Reference

A repeatable feature-branch workflow (GitHub Flow) for small and large engineering teams.

**Synchronize → Branch → Develop → Review → Commit → Push → Pull Request → Merge → Clean up → Repeat**

## 1. Start new work

Start from a clean, up-to-date default branch.

```bash
git status -sb
git switch main
git pull --ff-only
git switch -c feature/robot-genesis
```

| Command | Purpose |
| --- | --- |
| `git status -sb` | Show the branch, upstream status and working-tree changes. |
| `git switch main` | Switch to the local main branch. |
| `git pull --ff-only` | Fetch and integrate upstream changes without creating a merge commit if branches have diverged. |
| `git switch -c <branch-name>` | Create a new branch and switch to it. |

If the working tree is not clean, first decide whether to commit, stash or otherwise preserve the changes. If a fast-forward-only pull fails, investigate the divergence rather than forcing it.

### Branch naming conventions

These are common conventions, not Git requirements.

| Prefix | Purpose | Example |
| --- | --- | --- |
| `feature/` | New functionality | `feature/robot-genesis` |
| `refactor/` | Restructure existing functionality | `refactor/frontend-project-structure` |
| `fix/` | Defect correction | `fix/planet-validation` |
| `docs/` | Documentation | `docs/api-architecture` |
| `hotfix/` | Urgent production fix | `hotfix/authentication-error` |
| `test/` | Test-related work | `test/robot-lifecycle` |

## 2. Develop, review and commit

Make changes and run the relevant tests before committing.

```bash
git status -sb
git diff
git add .
git diff --staged
git commit -m "feat: implement robot creation"
```

| Command | Purpose |
| --- | --- |
| `git status` | Identify modified, staged and untracked files. |
| `git diff` | Review unstaged tracked-file changes. |
| `git add .` | Stage changes under the current directory, including new files and deletions. |
| `git diff --staged` | Review staged changes that will be included in the next commit. |
| `git commit` | Record the staged changes as a local commit. |

Use `git add <filename>` when you want to stage selected files. Run `git add .` from the repository root only after reviewing the changes. Do not commit secrets, credentials, virtual environments or generated artifacts that should be ignored.

## 3. Push the branch

For the first push of a new branch:

```bash
git push -u origin HEAD
```

The `-u` option sets the upstream tracking relationship between the local branch and its remote counterpart. `HEAD` refers to the currently checked-out branch in this workflow.

For subsequent commits:

```bash
git status -sb
git diff
git add .
git diff --staged
git commit -m "fix: validate robot position"
git push
```

A local commit is not automatically published to GitHub. Pushing publishes it.

## 4. Create, review and merge the pull request

On GitHub:

1. Create a pull request from the working branch into `main`.
2. Review the changes, design decisions and test results.
3. Verify required CI checks and obtain approvals where applicable.
4. Merge using the repository's agreed merge strategy.
5. Delete the remote feature branch after a successful merge.

The pull request is the review and governance boundary. In an enterprise, protected branches and CI/CD quality gates may enforce these steps.

## 5. Clean up after merging

```bash
git switch main
git pull --ff-only
git fetch --prune
git branch -d feature/robot-genesis
```

| Command | Purpose |
| --- | --- |
| `git switch main` | Leave the completed branch. |
| `git pull --ff-only` | Download the merged changes into local main. |
| `git fetch --prune` | Refresh remote-tracking references and remove those whose remote branches no longer exist. |
| `git branch -d <branch-name>` | Safely delete the local branch if Git considers it merged. |

**Squash merge caution:** A squash merge creates a new commit on the target branch, so Git may not recognize the original feature commits as ancestors of `main`. If safe deletion fails, verify the PR was merged and that there is no unmerged work before considering `git branch -D <branch-name>`. Do not force-delete simply to clear an error.

Pruning remote-tracking references does not delete local branches.

## 6. Git mental model

```text
Remote repository (GitHub)
          ↑ push
          ↓ fetch / pull
Local repository (commits and branches)
          ↑ commit
Staging area (index)
          ↑ add
Working directory (files you edit)
```

| Command | Direction or area | Responsibility |
| --- | --- | --- |
| `git fetch` | Remote → local repository | Get remote changes; update remote-tracking references without integrating them into the current branch. |
| `git pull` | Remote → current local branch | Fetch and integrate upstream changes. |
| `git push` | Local → remote repository | Publish commits and update remote refs. |
| `git switch` | Local | Change the active branch and working tree. |
| `git add` | Working tree → staging area | Select changes for the next commit. |
| `git commit` | Staging area → local repository | Record a snapshot. |

## 7. Daily cheat sheet

**Before development**

```bash
git status -sb
git switch main
git pull --ff-only
git switch -c feature/<branch-name>
```

**After development and testing**

```bash
git status -sb
git diff
git add .
git diff --staged
git commit -m "<message>"
git push -u origin HEAD
```

**On GitHub:** Create PR → Review → Test → Merge → Delete remote branch.

**Back in the terminal after merge**

```bash
git switch main
git pull --ff-only
git fetch --prune
git branch -d <branch-name>
```

Replace the angle-bracket placeholders with actual names or messages before running the commands.

**Remember:** Git branches isolate source-code changes; virtual environments isolate runtime dependencies. They are independent.
