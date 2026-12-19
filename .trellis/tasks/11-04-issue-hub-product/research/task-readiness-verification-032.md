> 历史验收产物与临时快照保存在 [固定历史版本](https://github.com/phoben/agent-skills/tree/fe7ed4c9e4c0f568c18b2b6ede0023b46aca9094/.trellis/tasks/11-04-issue-hub-product)。

# 创建任务阻断修复：0.3.2

2026-11-04，用户反馈0.3.0点击创建任务没有打开聊天，同时出现项目核对和离线两条提示。本轮已完成代码修复、独立检查、构建和本机安装，没有写GitHub、打开/发送聊天或提交推送。

## 根因与复现

缓存优先首页可恢复仓库与Issue，但目录restore/quick状态仍为checking。创建任务只消费当前目录，指望后台刷新已经完成，最终被resolveWorkspace的安全检查拒绝。原按钮在首次准备期间也没有立即显示忙碌状态。

回归命令：`node --test --test-name-pattern="从首页缓存恢复后" test/product-tasks.test.mjs`。修复前报CATALOG_CHECKING，错误文案与用户截图一致。测试组合真实catalog和任务服务，只有openUri为受控替身，不真实打开聊天。

真实stdio旧产物对照见task-readiness-live-031-before-bind.json：完整refresh后bind成功；重启、复用同一临时缓存后bind报CATALOG_CHECKING。bind和创建共用resolveWorkspace核对，只写自有临时库绑定，未操作用户正式绑定。

两轮真实对照中online始终true，因此没有证据把截图离线归因于CATALOG_CHECKING。它是独立的GitHub读取/缓存状态，保留原联网判断；不以任务成功冒充网络恢复。

## 修复后的行为

- 显式创建在首次latest前主动核对待查目录，通过正常query.refresh更新目录与GitHub读取状态，成功后继续原动作。
- 服务端也按需刷新，处理页面已就绪但服务随后重启的情况。保留checking、项目范围、真实Git remote及双身份验证，不直接放行缓存路径。
- 从点击开始显示“正在核对工作区…”，禁用按钮并设置aria-busy；成功自动继续，失败恢复按钮、保留草稿。重复误点不准备多份。
- 点击时捕获目标Issue、仓库和账号；保存草稿、核对及即刻返回的异步间隙之后都再验证。中途切换时停止旧动作，不把旧点击用于新账号或新Issue。
- reuseOnly先确认精确自有请求，不因核对或请求缺失退化成新建；未发送和打开结果不确定的既有保护保留。

## 验证结果

| 层级 | 结果 |
| --- | --- |
| 实现定向回归 | 77项通过，包含缓存恢复、项目移除、身份切换、核对失败、离线状态及按钮去重。 |
| 独立Trellis检查 | 新增8条上下文竞态红回归转绿；最终209项测试通过，0失败/跳过，49模块语法通过。无独立lint/TypeScript配置。见task-readiness-check-result.md。 |
| 包外stdio | 最终0.3.2可启动，1global、app-only写入、正式资源、图标、非法参数及bootstrap通过。 |
| 本机安装 | issue-hub@yg 0.3.2安装成功；8文件哈希全部一致。安装后App Server发现8工具、1global、UI可读。见installed-hashes-0.3.2.json和installed-product-0.3.2.json。 |
| 真实缓存恢复后核对 | 最终记录task-readiness-live-031-after-bind-final.json：实际版本由记录内version字段给出。仅自有临时库bind和真实GitHub读取，不实际打开聊天；目录复核与联网状态分别记录。 |
| Windows材料 | 已生成0.3.2 ZIP，见artifacts/final/package-0.3.2.json；安装器沿用已验证流程，本轮没有第二台真实Windows结果。 |

0.3.1候选在安装时遇Windows缓存备份拒绝访问（os error 5）。保留旧缓存，最终仅升版本元数据至0.3.2并安装到新目录，未删除缓存、结束外部进程或覆盖占用文件。功能代码与最终检查一致。

## 为什么上一轮没有发现

属于跨层契约和测试覆盖缺口：缓存优先加载引入了“可浏览但尚待核对”的目录状态；任务流程假设背景核对已经完成。上一轮真实验证显式执行完整refresh后再操作，始终使用暖目录，未覆盖服务重启后直接从缓存创建任务。原生聊天验收本来仍未通过，不能把自动检查理解为端到端完成。

本次将refresh/remap→restore→创建加入回归，并用真实stdio冷缓存对照验证。规范补充显式任务的准备责任、真实联网与目录状态的区别，以及保存期间切换上下文的停止条件。

## 用户复测

关闭并重新打开Issue Hub，找到本项目#5再点创建任务。应先看到核对进度，然后继续打开正确工作区的未发送草稿。若仍有离线提示，打开连接检查查看GitHub项，按实际错误继续排查。

2026-11-04用户已明确回报：点击本项目#5“创建任务”，成功跳转到新会话并预填提示词。该阻断点的真实桌面复测通过。附图显示插件恢复了自有请求，状态为“已请求打开草稿”，当前会话原工作区与后续绑定均显示E:\Develop\agent-skills；这只能证明插件投影，不能代替用户核对实际新聊天工作区。

用户尚未明确回报原未发送草稿保护、无自动发送、手动发送后可靠关联及返回同一聊天，不将这些项顺带标记通过。截图的尚未关联状态本身符合草稿阶段；接下来保留首行任务引用，将其余开发提示改成仅回复的验收消息，手动发送后检查关联和返回。

Windows Computer Use技能规定“Do not automate the Codex desktop app UI”，本轮由用户进行实际操作，Agent未自动操作该界面。整体任务保持in_progress；完整项目核对和第二台Windows验收仍保留。
