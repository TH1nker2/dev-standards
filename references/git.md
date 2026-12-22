# GitHub Flow 与提交信息

## 按任务决定操作

- **审查差异**。明确审查基准。当前工作树要看未暂存、已暂存和未跟踪文件。PR 则核对目标分支、合并基点和最新提交。已有暂存区不代表允许提交其中的所有内容。
- **拟写消息**。有指定差异就以它为准。用户要求为暂存区拟写时只看 `git diff --cached`。暂存区为空时说明情况，若应根据工作树拟稿，标明依据。只拟稿时不改 Git 状态。
- **实际开发**时遵循仓库约定，GitHub 项目默认采用 GitHub Flow。先确认基线与当前分支，已有合适的任务分支就复用。需要且获准时从正确基线建立短期分支，如 `feat/user-login`、`fix/token-expiration`。工作区有未完成改动时先评估归属，禁止自动清空、贮藏或带入无关分支。
- **提交**。保持每次提交目标单一、可独立说明和验证。只暂存属于本次的文件或片段，提交前重新核对 `git diff --cached --stat` 与内容。若同一文件混有用户工作且无法安全分离，只暂停受影响的提交操作。禁止以全量暂存、重置或跳过检查来简化处理。
- **PR 与合并**。在授权范围内推送任务分支、创建 PR，说明动机、变更、验证、风险和必要的迁移方案。核实最新提交的必需检查、审查、冲突和分支保护。存在失败或待处理要求时先解决，不绕过。已有自动合并授权且条件满足时按仓库策略合并，核实结果。禁止擅自强推、改写共享历史或删除用户分支。

## 拟写或校验 Conventional Commits

沿用仓库或用户指定的语言。本技能在 Conventional Commits 基础上进一步约定类型、大小写、长度和破坏性标记。

1. 标题为 `<type>(<scope>): <subject>`。省略 scope 时连括号一起省略。scope 用受影响的模块或文件名，使用小写，不含空白。
2. type 限 `feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`、`revert`。新增用户能力用 `feat`，修复错误用 `fix`，保持外部行为的内部调整用 `refactor`。
3. subject 用现在时祈使句，开头字母有大小写时用小写，末尾不加句号。仅 subject 最多 50 个字符。中文直接用动词开头，如 `fix(order): 修复金额舍入偏差`。
4. 简单提交可省略正文和页脚。保留的各部分之间空一行。正文说明为什么改、改了什么，每行最多 72 个字符。仅在确实关闭关联 issue 时用 `Closes #123` 或 `Fixes #456`，不得编造编号。
5. 破坏性变更必须同时在冒号前加 `!` 并提供 `BREAKING CHANGE: ...` 页脚，说明受影响的调用方与迁移方法。无 scope 时同样适用，如 `feat!: remove v1 API`。

普通示例为 `feat(user): add login via phone number`。带迁移说明的完整示例如下。

```text
feat(auth)!: remove deprecated v1 token API

The v1 endpoint no longer receives updates.
Remove its handler and route token requests through v2.

BREAKING CHANGE: clients must switch to the v2 token API.
```
