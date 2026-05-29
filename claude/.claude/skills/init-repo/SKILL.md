---
name: init-repo
description: Initialize a project for dual Git and SVN management. Use when the user wants Claude Code to create a local Git repository, create or update .gitignore with Claude and VCS ignores, and connect the working folder to a remote SVN repository for later stable-version uploads.
---

# Init Repo

Use this skill inside the project folder that should be managed by both Git and SVN.

## Workflow

1. Confirm the project root with `pwd`.
2. Ask for the remote SVN repository URL if the user has not provided one.
3. Initialize Git only if `.git` does not already exist:

```bash
git init
```

4. Create or update `.gitignore` while preserving existing entries. Ensure it contains at least:

```gitignore
.claude/
claude.md
CLAUDE.md
.svn/
.DS_Store
Thumbs.db
node_modules/
dist/
build/
.env
.env.*
*.log
__pycache__/
.pytest_cache/
```

5. Link SVN only if `.svn` does not already exist:

```bash
svn checkout --force <svn-url> .
```

6. Review the result:

```bash
git status --short
svn info
```

## Safety

Do not run destructive Git or SVN commands during initialization.

If the folder is already an SVN working copy, do not switch it to another URL without explicit user approval. Use `svn info` to show the current URL.

If `svn checkout --force` reports conflicts or local obstructions, stop and show the exact files to the user before continuing.
