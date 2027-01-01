---
name: delete-merged-branches
description: Delete branches whose commits are all in the base branch, once a person approves the list. Use when asked to clean up or delete merged branches; not for a branch with unmerged commits.
---

<!--
Copy to .agents/skills/delete-merged-branches/SKILL.md; .claude/skills is a
symlink to .agents/skills. It needs merge commits: a branch merged by squash
or rebase is never listed. Fill every <main> or delete the line, and delete
this comment.
-->

# Delete merged branches

1. Check that you are on `<main>`, the branch AGENTS.md, "Git", names:
   `git branch --show-current`. Otherwise stop and ask the person running you.
2. Bring it up to date: `git fetch --prune origin`, then
   `git merge --ff-only origin/<main>`. While it is behind, step 5 refuses
   branches that are merged.
3. List the merged branches:
   `git branch --merged origin/<main> --format='%(refname:short) %(objectname:short) %(worktreepath)'`.
   Leave out `<main>` and every line that ends in a path: that branch is
   checked out in a worktree.
4. Show the person running you each name with its commit id, and wait for
   their word. The list includes a branch just started, with no commit of its
   own yet.
5. Delete each branch they approve: `git branch -d <name>`, never `-D`. If Git
   refuses, leave the branch and report it. Delete nothing outside the list:
   `-d` accepts an unmerged branch once it is pushed to its upstream.
6. Delete a branch on the remote only on their word for that branch, and only
   if `git branch -r --merged origin/<main>` lists it:
   `git push origin --delete <name>`.
7. Report each deleted name with its commit id, and how to restore one:
   `git branch <name> <id>`.
