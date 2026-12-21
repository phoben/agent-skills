# YG Toolkit

> 约格维护并开源的 Codex Plugin，统一提供工程与文档 Skills、Tokens 用量页和 Issue Hub。

## 内置 Skills

| Skill | 用途 |
| --- | --- |
| [`config-migrate`](./plugins/yg-toolkit/skills/config-migrate/SKILL.md) | 盘点并迁移 Claude、Codex、Cursor、Trae、ZCode、Kimi 等平台的工程化配置 |
| [`user-manual`](./plugins/yg-toolkit/skills/user-manual/SKILL.md) | 基于真实仓库、权限与运行界面创建或增量维护最终用户操作手册 |
| [`requirement-docs`](./plugins/yg-toolkit/skills/requirement-docs/SKILL.md) | 创建 BRD、PRD、TRD 和 SRS 等需求文档 |
| [`trellis-setup`](./plugins/yg-toolkit/skills/trellis-setup/SKILL.md) | 初始化或增量接入 Trellis，设计项目工作流、宿主角色和验收 |
| [`issue-init`](./plugins/yg-toolkit/skills/issue-init/SKILL.md) | 检测项目环境，按需补齐 Issue 管理与工作流接入，并复检验收；支持空白项目和可选 Trellis |
| [`issue-triage`](./plugins/yg-toolkit/skills/issue-triage/SKILL.md) | 从编号或链接开始查证、核任务阶段、按授权同步标签并推荐真实 workflow |
| [`enterprise-ui-design`](./plugins/yg-toolkit/skills/enterprise-ui-design/SKILL.md) | 继承现有企业系统规范，设计高密度页面与复杂交互，并通过原型和独立审查验证 |
| [`edgeone-app-builder`](./plugins/yg-toolkit/skills/edgeone-app-builder/SKILL.md) | 新建或更新 EdgeOne 应用；沿用现有项目的技术栈与界面体系，并验证部署路径和交付成品 |
| [`ruoyi-deploy`](./plugins/yg-toolkit/skills/ruoyi-deploy/SKILL.md) | 搭建、检查和执行 RuoYi 分阶段部署，处理故障降级、版本回退和紧急补丁发布 |
| [`datapull`](./plugins/yg-toolkit/skills/datapull/SKILL.md) | 通过 DataPull CLI 安全导出 MySQL、PostgreSQL 或 SQL Server 的 DDL，处理环境、对象范围、证书异常与结果验收 |
| [`version-release`](./plugins/yg-toolkit/skills/version-release/SKILL.md) | 检查工作区并完成提交、推送、发布、故障恢复和公开安装验证 |

Issue 管理只提供两个入口：`$issue-init` 接入项目规则，`$issue-triage` 处理明确编号或链接。旧 `$issue-extract` 独立入口已退役，其核验、来源和去重方法保留为按需参考；本次变更不卸载用户现有缓存，也不自动批量建单。

新项目可以先用 `$trellis-setup` 建好可用流程，再用 `$issue-init` 接入 Issue 规则。也可以先从 `$issue-init` 做只读诊断，项目选用 Trellis 后再交接配置。收到具体 Issue 时，`$issue-triage` 读取同一份实时流程清单并推荐入口。用户批准后由主会话继续，选择进入规划不会自动开始实施。

## Tokens 用量页面

YG Toolkit提供Codex侧栏用量页：查看当前账号官方趋势、本机项目逐日分布、Tokens桑基关系与会话分项明细。界面采用已确认的C版流量对照板，固定项目→会话两层。

账号与本机统计各自标明覆盖范围，身份未知的旧记录和其他账号会排除。使用方式见[用量页面说明](./docs/token-usage.md)，开发与验证见[模块说明](./packages/token-usage/README.md)。

## Issue Hub

YG Toolkit 0.3.0纳入Issue Hub。只安装一个YG插件，Tokens与Issue Hub保留各自页面入口和独立MCP进程，统一升级版本。Issue Hub可发现本机项目仓库、管理Issue与评论、保存离线草稿，并在正确工作区预填任务、关联和返回已有聊天。

旧独立Issue Hub的缓存、草稿和聊天关联继续使用原本机目录，无需搬动或重新创建。使用Issue管理需要成员自己的gh登录；缺gh不阻断Tokens或工程技能。旧独立插件应保持停用，确认整合版后可卸载其插件缓存；不删除业务数据。见[整合架构](./docs/issue-hub/architecture.md)及[迁移交接](./docs/issue-hub/windows-handoff.md)。

## 仓库结构

```text
.
├── .agents/plugins/marketplace.json
└── plugins/
    └── yg-toolkit/
        ├── .codex-plugin/plugin.json
        └── skills/
            ├── config-migrate/
            ├── datapull/
            ├── enterprise-ui-design/
            ├── edgeone-app-builder/
            ├── issue-triage/
            ├── issue-init/
            ├── trellis-setup/
            ├── requirement-docs/
            ├── user-manual/
            └── version-release/
```

插件清单统一使用 `yg-toolkit` 作为名称，Skill 的目录名与各自 `SKILL.md` 中的 `name` 保持一致。

技能调用标识与界面名称使用简短英文，功能描述与默认提示词使用中文。新增或调整技能时，遵循 [AGENTS.md 中的技能命名规范](./AGENTS.md#技能命名规范)。

数据库结构导出使用 `$datapull`。旧 `$database-schema` 兼容入口已移除，请改用 `$datapull`；旧连接配置需通过 CLI 重新登记，已有旧快照不自动迁移或删除。对比与取舍见 [合并决策](./docs/adr/0008-unify-database-skills-on-datapull.md)。

项目 Codex 会在推送前自动递增 YG Toolkit 插件补丁版本；规则与边界见 [自动版本升级决策](./docs/adr/0009-auto-bump-plugin-version-before-codex-push.md)。

整合版统一构建入口为 `npm --prefix packages/token-usage run build`，串行构建Tokens与Issue Hub。先分别为 `packages/token-usage`、`packages/issue-hub` 执行 `npm ci`；私有源码包版本不作为插件安装版本。

## 在 Codex 中安装

克隆仓库后，将仓库根目录注册为本地 Marketplace，再安装插件：

```bash
codex plugin marketplace add <仓库根目录>
codex plugin add yg-toolkit@yg
```

安装或更新后，请新建一个 Codex 任务，以加载最新的 Skills。

## 使用 npx 安装技能

使用 [skills.sh](https://skills.sh/) CLI：命令为 **`npx skills add`**（`skills` 写在 `add` 前面，不是 `npx add skills`）。在目标项目目录执行。

查看本仓库可安装的技能（当前通过根目录 `skills.sh.json` 指向 `plugins/yg-toolkit/skills`）：

```bash
npx skills add phoben/agent-skills --list
```

安装单个技能时，省略 `-a` 会按当前环境自动选择 Agent；需要指定目录时，**`-a` 后必须紧跟 Agent 名**（如 `codex`、`cursor`），单独写 `-a` 会报 `SKILLS_OPTION_REQUIRES_VALUE`：

```bash
npx skills add phoben/agent-skills --skill enterprise-ui-design -y
npx skills add phoben/agent-skills --skill enterprise-ui-design -a codex -y
```

安装到用户级时加 `-g`。仓库列表里还会包含仅供本仓库开发使用的技能，用 `--skill <name>` 只装需要的即可。

Issue 管理和 Trellis 接入技能会相互引用。使用这组能力时请一起安装：

```bash
npx skills add phoben/agent-skills --skill issue-init --skill issue-triage --skill trellis-setup -y
```

此方式安装技能文件。需要 Tokens 用量页和 Issue Hub 时，请按上面的 Codex 插件方式安装。

### 更新已安装的技能

通过 `npx skills add` 安装后，可以检查来源仓库是否有更新：

```bash
npx skills check
```

在目标项目目录更新项目级技能，或更新指定技能：

```bash
npx skills update -p
npx skills update enterprise-ui-design -p
```

更新用户级技能时使用 `npx skills update -g`。更新技能后，新建 Codex 任务以加载最新内容。如果曾固定安装特定版本或提交，请先核对安装来源。

## 开发校验

插件交付前应完成以下校验：

```bash
python <plugin-creator目录>/scripts/validate_plugin.py plugins/yg-toolkit
python <skill-creator目录>/scripts/quick_validate.py plugins/yg-toolkit/skills/<skill-name>
```

## License

[MIT](./LICENSE)
