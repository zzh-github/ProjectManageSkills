# Git + SVN 双端管理技能包

这个仓库提供一套可复制到项目中的 AI 助手技能包，用来管理“日常开发走 Git，小版本频繁提交；稳定版本再同步到 SVN”的工作流。

## 主要价值与用途

- 用“/init-repo”自动创建本地git仓库和初始.gitignore文件，并连接到远程的svn仓库。
- 需要将稳定版本推到svn时，只需告诉助手“上传svn”，即可自动整理上次上传svn的git版本到最近git版本之间的全部变更记录，作为svn稳定版本的版本更新说明。

## 工程说明

- `claude/`：给 Claude Code 使用。复制到项目根目录后，会提供 `.claude/skills/...` 和 `CLAUDE.md`。
- `codex/`：给 Codex 使用。复制到项目根目录后，会提供 `.codex/skills/...` 和 `AGENTS.md`。

两个包的能力一致，只是适配不同助手的项目约定。

## 使用方法

### Claude Code

将 `claude/` 目录中的内容复制到目标项目根目录：

```text
目标项目/
  .claude/
    skills/
      init-repo/
      svn-sync/
  CLAUDE.md
```

### Codex

将 `codex/` 目录中的内容复制到目标项目根目录：

```text
目标项目/
  .codex/
    skills/
      init-repo/
      svn-sync/
  AGENTS.md
```

## 两个 Skill

### init-repo

用于初始化项目的 Git + SVN 双端管理：

- 如果项目还不是 Git 仓库，执行 `git init`。
- 创建或更新 `.gitignore`。
- 默认忽略 `.claude/` 或 `.codex/`、助手说明文件、`.svn/`、环境文件、日志、缓存、构建目录等。
- 如果项目还不是 SVN 工作副本，通过 `svn checkout --force <svn-url> .` 连接远程 SVN 仓库。

### svn-sync

用于稳定版本上传 SVN：

- 当用户说“上传 SVN”“提交 SVN”“同步 SVN”“发布到 SVN”等类似表达时触发。
- 读取 `svn-last-sync..HEAD` 之间的 Git 提交记录。
- 如果还没有 `svn-last-sync`，则读取当前 Git 历史作为首次同步内容。
- 让 AI 根据 Git 提交说明和变更文件总结一份 SVN 更新说明。
- 用户确认后提交 SVN。
- SVN 提交成功后再执行 `git tag -f svn-last-sync HEAD`，标记本次同步点。

## 推荐工作流

1. 新项目先使用 `/init-repo` 初始化 Git 和 SVN。
2. 日常开发中频繁使用 Git commit 记录小版本。
3. 稳定后让助手执行“上传 SVN”或“提交 SVN”。
4. 助手汇总 Git 提交记录，生成 SVN 更新说明。
5. SVN 提交成功后自动移动 `svn-last-sync` 标记。

这样可以保留 Git 的细粒度开发历史，同时让 SVN 只接收稳定版本和清晰的版本说明。
