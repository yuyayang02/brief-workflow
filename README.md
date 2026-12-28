# brief-workflow

一组自用的 Agent Skills，目标是以尽可能低的协作成本，创造尽可能高的工程价值。

## 安装

如果你的 Agent 支持递归加载 `~/.agents/skills/` 下的 Skill，推荐直接克隆仓库：

```sh
mkdir -p ~/.agents/skills
cd ~/.agents/skills
git clone --depth=1 https://github.com/yuyayang02/brief-worflow.git brief-workflow
```

也可使用其他方法安装。

## 更新

```sh
git -C ~/.agents/skills/brief-workflow pull --ff-only
```

## 删除

```sh
rm -r ~/.agents/skills/brief-workflow
```

## Skills

| Skill | 用途 |
| --- | --- |
| [brief-mode](skills/brief-mode/SKILL.md) | 讨论问题、分析证据、比较方案。 |
| [create-a-brief](skills/create-a-brief/SKILL.md) | 将讨论结论整理成无需原始对话也能理解的任务简报。 |
| [brief-work](skills/brief-work/SKILL.md) | 执行委托并验证结果。 |
| [brief-review](skills/brief-review/SKILL.md) | 对照目标和约束审查成果，检验假设与证据。 |
| [audit-simplify](skills/audit-simplify/SKILL.md) | 手动调用，提出不改变现有行为的代码简化和改进建议。 |
| [audit-improve](skills/audit-improve/SKILL.md) | 手动调用，提出改变现有行为的改进建议，避免功能回退或大幅改变用户的使用习惯。 |
| [git-worktree](skills/git-worktree/SKILL.md) | 创建或复用独立的 Git 工作区。 |
| [create-a-pr](skills/create-a-pr/SKILL.md) | 使用 GitHub CLI 创建或更新 PR。 |
| [rulebook](skills/rulebook/SKILL.md) | 提供共享工程原则和协作规范。 |
| [playbook-*](skills/) | 12 个专项 Skill，涵盖开发、调试、研究、评估、性能优化和原型设计等。 |

部分原则和 Playbook 改编自 [pstack](https://github.com/cursor/plugins/tree/main/pstack)，许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
