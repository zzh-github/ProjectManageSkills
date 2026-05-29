# Claude Skills

This project provides two Claude Code skills:

- `init-repo`: initialize local Git, update `.gitignore`, and link the project to a remote SVN repository.
- `svn-sync`: when asked to upload or commit to SVN, summarize Git commits since `svn-last-sync`, commit the stable version to SVN, then move `svn-last-sync` after success.
