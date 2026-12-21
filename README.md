# brief-workflow

我自用的 AI 编程工作流。用 Forgejo Issue 承载任务简报（Brief），在独立 Git Worktree 中实现，通过 PR 交付和审查，合并由人决定。讨论可以止于答案；创建 Brief 即创建 Forgejo Issue，只有明确要求草稿时才只输出文本；发布 Issue 不会启动执行。非 **No PR.** 任务在验证通过后由执行者创建或更新 PR，合并始终由人决定。

部分原则和 Playbook 改编自 [cursor/plugins](https://github.com/cursor/plugins) 的 [pstack](https://github.com/cursor/plugins/tree/main/pstack)，第三方许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 安装

Pi 可直接加载 `skills/`，无需 npm。

```sh
pi install git:github.com/yuyayang02/brief-worflow
# 或在已克隆的仓库根目录：
pi install "$PWD"
```

安装后在 Pi 会话中运行 `/reload`。本地安装引用当前目录，修改 Skill 后再次 `/reload` 即可。

## 配置

准备 Git 和 Forgejo CLI `fj`。在目标仓库配置名为 `forgejo` 的远端（拉取和推送地址指向同一个 Forgejo 仓库），工作流不会回退到其他远端。

```sh
git remote add forgejo <仓库克隆地址>
fj auth login
fj whoami --remote forgejo
```

执行阶段会在目标仓库同级目录创建 Worktree，路径固定为 `../<project-name>-worktrees/issue-<编号>/`。

## 使用

从目标仓库开始，以下示例假设 Issue #42、PR #57：

| 入口 | 职责 | 交付物 |
| --- | --- | --- |
| `/skill:brief-mode` | 讨论技术问题、阅读代码、评估设计，按需整理并发布 Brief | 结论、方案、草稿或 Forgejo Issue |
| `/skill:brief-work 42` | 按 Brief 调查或实现并验证，追加更新 Issue 评论，非 **No PR.** 任务创建或更新 PR | 调查结论、Issue 评论或 PR |
| `/skill:brief-review 42` | 从 Issue 找到 PR，检查需求、正确性、风格、架构和验证证据 | PR 普通评论 |

`brief-work` 和 `brief-review` 传 Issue 编号或完整 Issue URL，不是 PR 编号。任务分支遵循目标仓库的命名惯例。

独立审查请用新会话。`PASS` 只适用于被审查版本，不是平台审批；收到 `CHANGES_REQUESTED` 后再次运行 `/skill:brief-work 42`，沿用原分支和 PR。`BLOCKED` 表示缺少必要信息或验证证据。

## 规范文件

- [brief-mode](skills/brief-mode/SKILL.md#playbooks)：讨论与 Brief 起草；`## Playbooks` 只列一名任务，playbook 放入 [playbooks/](skills/brief-mode/playbooks/)。
- [create-a-brief](skills/create-a-brief/SKILL.md)：按需读取的 Brief 模板与发布说明。
- [create-a-pr](skills/create-a-pr/SKILL.md)：执行者在非 **No PR.** 任务验证后按需读取的 PR 交付步骤。
- [brief-work](skills/brief-work/SKILL.md) / [brief-review](skills/brief-review/SKILL.md)：执行与审查流程。
- [rulebook](skills/rulebook/SKILL.md)：三个入口共享的工程规范。
