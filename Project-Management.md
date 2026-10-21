# 项目管理

- **方法论**：Agile
- **当前 Sprint**：Sprint 0（无限期，需求工程分析）
- **Backlog / 进度**：[GitHub Project 看板](https://github.com/users/Ghostflamez/projects/1)（唯一来源；字段 `Status`：Todo / In Progress / Done，`Sprint`：Sprint 0）

## 工作流

1. 所有工作以 GitHub issue 为单位，使用 issue 模板（requirement / spike / docs / bug），标题与描述使用英文。
2. 从 `main` 建分支：`<type>/<issue编号>-<slug>`（`type` ∈ `req`、`spike`、`docs`、`fix`、`chore`）。
3. 处理期间的对话上下文记录在主仓库 `notes/issue-<编号>-<slug>.md`。
4. Wiki 改动单独 commit / push，commit message 以 `#<issue编号>` 开头，并在 note 与 PR 中记录 commit 哈希。
5. 开 PR（标题遵循 Conventional Commits，描述写 `Closes #<编号>`）。
6. **merge 前**最后一个 commit：将 note 压缩并入 `AGENTS.md`，删除 note。
7. merge 后 issue 自动关闭。

## 标签

| 标签 | 用途 |
| --- | --- |
| `type:requirement` | 需求工程任务 |
| `type:spike` | 限时调研 / 原型 |
| `type:docs` | 文档改动 |
| `type:bug` | 缺陷 |
| `type:chore` | 工具、配置、维护 |
| `sprint-0` | Sprint 0 范围内的 issue |

## 初始 Backlog 候选

来自 README 原 roadmap，待转为 issue 并加入看板：

- Define minimal DSL syntax (sequential, branching, parallel)
- Implement interpreter (Python prototype)
- Add interactive CLI for script execution
- Integrate reminders & habit-tracking
- User testing with ADHD/procrastination groups
