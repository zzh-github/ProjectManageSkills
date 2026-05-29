---
name: svn-sync
description: Upload or commit a stable Git version to SVN. Use when the user says they want to upload SVN, submit SVN, commit SVN, sync SVN, publish to SVN, or uses similar wording such as "上传svn", "提交svn", "同步svn", or "发布到svn".
---

# SVN Sync

Use this skill when Git contains one or more small-version commits and the user is ready to upload a stable version to SVN.

## Workflow

1. Verify the project is both a Git repository and an SVN working copy:

```bash
git status --short
svn info
```

2. Find the Git commits since the last SVN upload marker:

```bash
git log --reverse --date=short --pretty=format:"%h %ad %s%n%b" svn-last-sync..HEAD
```

If `svn-last-sync` does not exist, read the full reachable commit history instead:

```bash
git log --reverse --date=short --pretty=format:"%h %ad %s%n%b"
```

3. Inspect changed files for the same range:

```bash
git diff --name-status svn-last-sync..HEAD
```

If `svn-last-sync` does not exist, inspect the current tracked state with:

```bash
git ls-files
```

4. Summarize the collected commit subjects, bodies, and changed files into one concise SVN update note. Prefer grouped bullets such as Added, Changed, Fixed, Removed when useful.

5. Show the proposed SVN update note to the user before committing.

6. After approval, stage SVN changes and commit:

```bash
svn status
svn add --force . --auto-props --parents --depth infinity
svn commit -m "<summary>"
```

For files shown as missing with `!` in `svn status`, run `svn delete <path>` before committing.

7. Only after a successful SVN commit, move the marker tag:

```bash
git tag -f svn-last-sync HEAD
```

## Commit Message Rules

Create one SVN message from the Git history, not a raw dump of commit logs.

Include important user-visible changes, bug fixes, compatibility notes, and deployment or migration notes if the commits mention them.

Avoid internal-only noise, duplicate bullets from repeated small Git commits, and unsupported claims.

## Tag Rule

`svn-last-sync` is the single source of truth for the last Git version uploaded to SVN. Move it only after SVN commit success. If SVN commit fails, do not move the tag.
