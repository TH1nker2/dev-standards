# Dev Standards

[English](README.md) · 简体中文

面向软件开发的 8 个独立 [Agent Skills](https://agentskills.io/)。按需选择，每个技能只有一个英文 `SKILL.md`，不含脚本，无额外运行时依赖，技能之间互不依赖。

## 快速开始

准备好 Node.js 和 npx，在项目目录中执行以下命令，只选择 Git 规范。

```sh
npx skills add TH1nker2/dev-standards-skill --skill git-standards
```

安装后，在智能体中试用这条只读提示词。

```text
$git-standards 只根据暂存区变更拟写一条提交信息。
如果暂存区为空，请直接说明。不要暂存文件或提交。
```

## 技能列表

| 技能 | 适用场景 |
| --- | --- |
| [workflow-standards](skills/workflow-standards/SKILL.md) | 开发计划、变更范围、工作保护和验收 |
| [coding-standards](skills/coding-standards/SKILL.md) | 命名、设计、异常、日志和依赖管理 |
| [testing-standards](skills/testing-standards/SKILL.md) | 单元、集成、端到端测试和回归验证 |
| [security-standards](skills/security-standards/SKILL.md) | 身份、权限、输入和敏感信息保护 |
| [database-standards](skills/database-standards/SKILL.md) | 建模、查询、事务和迁移 |
| [git-standards](skills/git-standards/SKILL.md) | GitHub Flow、提交信息、PR 和合并 |
| [documentation-standards](skills/documentation-standards/SKILL.md) | Markdown、注释和文档同步 |
| [release-standards](skills/release-standards/SKILL.md) | SemVer、最小打包和发布验收 |

## 通过 Skills CLI 安装

在可访问 GitHub 的终端中运行命令。出现提示时选择目标智能体和安装范围。Node.js 用于运行安装工具，技能本身只包含指令。

**列出可用技能**

```sh
npx skills add TH1nker2/dev-standards-skill --list
```

**交互选择**

```sh
npx skills add TH1nker2/dev-standards-skill
```

**组合安装**

```sh
npx skills add TH1nker2/dev-standards-skill --skill coding-standards testing-standards git-standards
```

**安装全部八个技能**

```sh
npx skills add TH1nker2/dev-standards-skill --skill '*'
```

**全局安装单个技能**

```sh
npx skills add TH1nker2/dev-standards-skill --skill git-standards -g
```

加 `-g` 安装到用户级目录。项目级安装请在目标项目中运行并省略 `-g`。非交互环境请明确指定所需技能。CLI 可能在技能目录之外生成项目锁文件。

## 使用与组合

以下示例采用 Codex 调用语法。其他智能体请按平台方式选择同名技能。自动匹配取决于宿主平台，需要指定组合时建议显式调用。

```text
$coding-standards $testing-standards
修复免运费门槛判断，补充边界测试并运行相关回归测试。
保持公开接口不变，不提交代码。
```

| 任务 | 推荐组合 |
| --- | --- |
| 测试审查 | `testing-standards` |
| 前端改动 | `coding-standards`、`testing-standards`、`documentation-standards` |
| 后端数据迁移 | `database-standards`、`security-standards`、`testing-standards` |
| 组织版本发布 | `workflow-standards`、`git-standards`、`documentation-standards`、`release-standards` |

## 实际使用案例

**1. 修复边界缺陷**

> $coding-standards $testing-standards 金额按分计算，满 10000 分免运费，否则收取 800 分。请复现恰好 10000 分仍收费的问题，修复并回归。

检查 9999、10000、10001 分，预期运费依次为 800、0、0。条件使用 `>` 时仅中间用例失败。确认失败原因后将条件改为 `>=` 再验证。

**2. 区分提交和发布范围**

> $git-standards $release-standards 暂存区只修复了运费问题，工作树中还删除了公开接口。请给暂存区拟写提交标题，并以 1.4.2 为基准分别建议版本。不要改文件。

标题可用 `fix(order): 修复达到免运费门槛时仍收费的问题`。只发布兼容修复建议使用 `1.4.3`，同时移除公开接口则建议使用 `2.0.0` 并说明迁移路径。

**3. 只读评审多租户迁移**

> $database-standards $security-standards 请求编号从每个租户内部独立起算。方案增加全局唯一索引，服务信任 JSON 中的租户编号并记录完整请求体。请只读评审。

检查历史重复值和空值、租户内唯一性、可信身份、冲突回查和日志脱敏。上线前需在隔离环境验证并发和迁移行为。

**4. 发布包验收**

> $release-standards 对照批准的清单检查 app.zip，比较 1.5.0-rc.10+build.002 和 1.5.0-rc.9，不执行发布。

候选版本优先级更高。如果缺少 `LICENSE` 且多出 `.env`，清单验收仍未通过。启动验证需要单独执行。

## 从旧版迁移

新版移除了 `$dev-standards` 统一入口，不提供调度技能。已安装的旧副本可能仍在本地。先备份自定义内容，安装所需的新技能，再更新提示词和 `AGENTS.md`。开发计划与验收可使用 `workflow-standards`，专项任务直接指定对应技能。确认新名称可用后再移除旧副本。

## 更新与卸载

用 `npx skills list` 查看项目技能，用 `npx skills list -g` 查看用户级技能。运行 `npx skills check` 检查更新。只更新所选技能时，可重新执行对应安装命令并核对覆盖提示。卸载项目级 Git 技能可用 `npx skills remove git-standards`，用户级副本加 `-g`。

## 常见问题

**为什么技能找不到或重复显示？** 核对目标智能体、安装范围和技能名称，必要时刷新智能体。检查项目级和用户级是否有同名副本。

**安装会强制执行规则或授予权限吗？** 技能用于指导智能体。强制检查仍由 CI 和分支保护落实。安装不会授予生产变更、提交或发布权限。
