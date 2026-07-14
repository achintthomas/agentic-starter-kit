# Git for Safe Agent Collaboration

Git records versions of files so changes can be inspected, shared, and recovered. A
repository is the tracked project; a commit is a named snapshot; a branch is a movable
line of work; a remote is another copy, often hosted elsewhere.

## Work safely

Before editing, inspect the current branch, changes, and recent history. Preserve every
existing change as user work unless ownership is clear. Do not overwrite it, mix it into
an unrelated commit, or “clean” it merely because it is inconvenient.

Use a branch when isolating a line of work helps review. A worktree is an additional
working directory attached to the same repository and can isolate concurrent work. Do
not create or remove branches or worktrees when their ownership is unclear.

Keep commits small and focused, with messages that explain intent. Staging selects what
will enter a commit; inspect the staged diff before committing. A remote operation such
as push shares commits outside the local repository and is a separate authorization.

## Approval boundaries

Obtain explicit approval before committing, pushing, merging, deleting branches,
cleaning worktrees, rewriting history, or running a destructive or hard-to-reverse Git
operation. Approval for one action does not authorize the next.

## Recover without destructive defaults

When something goes wrong, stop writing and inspect status, diffs, logs, and reflog-like
history available in the environment. Prefer additive recovery: save a patch, create a
new branch, or make a reverting commit after review. Do not default to commands that
discard uncommitted work or rewrite shared history. Explain the affected files and loss
risk, then obtain exact approval before any destructive recovery.

For the wider workflow, see [the SDLC guide](SDLC.md). Security-sensitive history,
including exposed secrets, also requires the response in [the security guide](SECURITY.md).
