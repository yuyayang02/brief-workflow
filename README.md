# brief-workflow

这是我自用的 AI 编程工作流。

用 Forgejo Issue 承载任务简报（Brief），在独立 Git Worktree 中实现，通过 PR 交付和审查。合并由人决定。三个工作流入口共享一份 `rulebook`，不需要扩展、后台进程或子 Agent。

部分工程原则和 Playbook 参考并改编自 [cursor/plugins](https://github.com/cursor/plugins) 中的 [pstack](https://github.com/cursor/plugins/tree/main/pstack)。第三方许可声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 工作流原则

- **讨论可以止于答案。** 先弄清问题，再判断是否值得改。解释现有行为、比较方案，或建议保持现状，都可以是完整的协作结果。
- **命令给人用，职责给 Agent 看。** 每个入口都明确说明当前角色能做什么、何时停下。工程伙伴不直接改代码，执行者不自行扩大范围，审查者指出问题但不代为修复。
- **用 Brief 交接，不依赖聊天记录。** 一个 Issue 对应一个可独立验证的结果。写清目标、范围、约束、验收方式和交付物，让新会话只靠 Issue 和仓库就能接手。
- **授权不会自动延伸到下一阶段。** 起草不等于发布，发布 Issue 不会启动执行。只有 Brief 列出 `create-a-pr`，执行者才可以提交、推送任务分支并创建或更新 PR。合并始终由人决定。
- **用实际结果证明完成。** 对照验收条件说明预期与实测结果，区分已有问题和本次回归。缺少证据不能判定通过。审查时记录目标分支与 PR 分支的提交 SHA，任一 SHA 变化都要重新评估。

## 安装

Pi 可直接加载 `skills/`，无需 npm。以下两种安装方式任选其一。

从 GitHub 安装：

```sh
pi install git:github.com/yuyayang02/brief-worflow
```

如果已经克隆了本仓库，也可以在仓库根目录运行：

```sh
pi install "$PWD"
```

安装后，在已有 Pi 会话中运行 `/reload`。本地安装直接引用当前目录，修改 Skill 后再次运行 `/reload` 即可。

## 配置目标仓库

准备 Git 和 Forgejo CLI `fj`。在目标仓库中配置名为 `forgejo` 的 Git 远端，拉取和推送地址都应指向同一个 Forgejo 仓库。若尚未配置，运行 `git remote add forgejo <仓库克隆地址>`。其他远端可以保留，工作流不会回退到它们。

用 `fj auth login` 登录，再用 `fj whoami --remote forgejo` 确认身份。为执行阶段指定允许创建 Worktree 的目录。

## 使用

从目标仓库开始。以下示例假设创建了 Issue #42，关联 PR #57。

| 入口 | 职责 | 交付物 |
| --- | --- | --- |
| `/skill:brief-mode` | 持续协作，讨论技术问题、阅读代码、评估设计，按需整理 Brief | 结论、方案、草稿或 Forgejo Issue |
| `/skill:brief-work 42` | 按 Brief 调查或实现并验证，仅在 Brief 要求时创建或更新 PR | 调查结论或 PR |
| `/skill:brief-review 42` | 从 Issue 找到 PR，检查需求、正确性、风格、架构和验证证据 | 绑定目标与提交版本的 PR 普通评论 |

可以先进入 `brief-mode` 再提出问题。需要交接时，明确说要起草 Brief 还是发布 Issue。交接后仍保持协作角色，直到你退出或切换角色。

执行和审查都传 **Issue 编号或完整 Issue URL**，不是 PR 编号。任务分支遵循目标仓库的命名惯例，不要求固定前缀。

独立审查请使用新会话。`PASS` 只适用于被审查的版本，不是平台审批。收到 `CHANGES_REQUESTED` 后再次运行 `/skill:brief-work 42`，沿用原分支和 PR，更新后重新审查。`BLOCKED` 表示缺少必要信息或验证证据。

## 工程规范

- [brief-mode](skills/brief-mode/SKILL.md#playbooks) 仅在起草 Brief 时查看 [playbooks/](skills/brief-mode/playbooks/) 下的文件。新增任务只需放入一个用小写字母和连字符命名的 `.md` 文件，无需登记。
- Issue 的 `## Playbooks` 用有序列表交接：第一项是任务文件名（不含 `.md`），需要交付 PR 时才追加 `create-a-pr`。`Report` 只说明要汇报的结果和证据。
- [rulebook](skills/rulebook/SKILL.md) 是三个入口共享的工程规范。Agent 根据当前决策按需读取具体原则，不需要用户单独调用。
- [create-a-brief](skills/create-a-brief/SKILL.md) 是按需读取的独立 Skill。执行者按列表顺序直接读取当前步骤。仅在改动验证完毕后才读取已指定的 [create-a-pr](skills/brief-mode/playbooks/create-a-pr.md)。列表中没有这一步时，只汇报结果，不推送、不发 PR。
- [brief-work](skills/brief-work/SKILL.md) 和 [brief-review](skills/brief-review/SKILL.md) 分别定义交付与审查流程。所有入口和辅助文件都在 `skills/` 内，链接相对各自文件解析。
