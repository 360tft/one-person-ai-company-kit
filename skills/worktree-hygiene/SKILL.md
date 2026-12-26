---
name: worktree-hygiene
description: Use before you create a git worktree, install packages in one or run a build. Keeps disks clear and stops seats from breaking each other's checkouts.
---
# Worktree and build-cache hygiene

## Worktrees
- One worktree per task. Name it after the task: `wt/<seat>-<task>`.
- Keep at most 5 worktrees on the machine at once.
- Remove the worktree when its PR merges or closes: `git worktree remove <path>`.
- Push or commit before you stop. Unpushed work blocks cleanup and is the first thing lost.
- Do not put worktrees in a folder that a cleanup job sweeps. Use a folder you own.

## node_modules
- Never symlink `node_modules` from the main checkout into a worktree.
- A later `npm ci` follows the link and empties the main checkout.
- Run `npm ci --ignore-scripts` in the worktree itself.

## Caches and test builds
- Put build caches in a temporary folder per task, for example `~/.cache/<seat>-<task>`.
- Delete them when the build ends. Do not leave them for later.
- Check free disk before a big build: `df -h`.

## Processes
- Stop only the process you started, by its process id.
- Never kill by a broad name pattern. It can stop live services and your own shell.

## What failed
- A seat symlinked `node_modules`, ran `npm ci`, and emptied the shared checkout. Every other seat's build failed.
