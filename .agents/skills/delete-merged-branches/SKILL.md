---
name: delete-merged-branches
description: Delete branches whose commits are all in main, once the maintainer approves the list. Use when asked to clean up or delete merged branches; not for a branch with unmerged commits.
---

# Delete merged branches

1. Check that you are on `main`: `git branch --show-current`. Otherwise stop
   and ask the maintainer.
2. Bring it up to date: `git fetch --prune origin`, then
   `git merge --ff-only origin/main`. While `main` is behind, step 5 refuses
   branches that are merged.
3. List the merged branches:
   `git branch --merged origin/main --format='%(refname:short) %(objectname:short) %(worktreepath)'`.
   Leave out `main` and every line that ends in a path: that branch is checked
   out in a worktree.
4. Show the maintainer each name with its commit id, and wait for their word.
   The list includes a branch just started, with no commit of its own yet.
5. Delete each branch they approve: `git branch -d <name>`, never `-D`. If Git
   refuses, leave the branch and report it. Delete nothing outside the list:
   `-d` accepts an unmerged branch once it is pushed to its upstream.
6. Delete a branch on the remote only on the maintainer's word for that
   branch, and only if `git branch -r --merged origin/main` lists it:
   `git push origin --delete <name>`.
7. Report each deleted name with its commit id, and how to restore one:
   `git branch <name> <id>`.
