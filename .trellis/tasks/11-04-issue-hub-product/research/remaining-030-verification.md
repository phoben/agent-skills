> 历史验收产物与临时快照保存在 [固定历史版本](https://github.com/phoben/agent-skills/tree/fe7ed4c9e4c0f568c18b2b6ede0023b46aca9094/.trellis/tasks/11-04-issue-hub-product)。

# Issue Hub 0.3.0 验收记录

2026-11-04，用户授权继续开发，并指定使用本项目仓库完成真实GitHub写入。0.3.0已构建并安装到本机，剩余功能实现及可独立执行的验证完成。整体任务仍为in_progress，等待原生桌面与第二台Windows证据；没有提交、推送或正式发布。

## 本轮可见变化

- 修改已有有效工作区绑定；仅影响以后新任务，旧聊天保持原路径。
- 查看会话历史；只允许返回当前Issue和当前双身份下已确认的聊天。
- 对歧义候选显式核对，不按标题、最近时间或默认选项猜测关联。
- 同账号配置修改/授权刷新保持会话身份稳定；返回旧请求时不在新账号下悄悄创建聊天。未知旧版本身份域保留数据，不猜测迁移。
- 首页失败时也能打开连接检查；提供独立doctor和可转交的Windows验收包。
- 成功写入重试保留回执并获取最新投影；投影读取失败只允许重新读，不重复发布。
- 自动同步同时更新列表和详情，保留正在输入的评论草稿。

## 真实GitHub闭环

仓库phoben/agent-skills，唯一新建验收记录为 [Issue #5](https://github.com/phoben/agent-skills/issues/5)。通过真实LiveStore→MCP stdio→gh API执行，以独立REST读取核对结果。没有修改原有业务Issue。

| 场景 | 结果与证据 |
| --- | --- |
| 创建及同operationId重试 | 成功，重复请求返回同一Issue，不重复创建。见live-write-report-030.json。 |
| 标题/正文/已有标签/负责人/里程碑 | 提交并独立读回一致；标签仅使用普通既有标签，临时里程碑属于本次夹具。 |
| 新增本人评论、编辑及重试 | 真实评论ID核对成功，编辑重试没有新增第二条相同内容。 |
| 关闭/重开及评论更新时间变化 | 首轮发现旧投影引起冲突；修复后复用同Issue/回执继续，关闭重开及最小state写入均通过，见live-write-resume-030.json。 |
| 清理 | Issue已关闭，标签/负责人/里程碑关联清空，临时里程碑#1已删除；保留关闭的Issue与验收评论作为轨迹。 |

首轮失败记录没有删除。真实写入使用升版前0.2.4候选构建；修复后同一源码统一升为0.3.0，自动检查、包外协议与安装哈希在最终版本另行验证。

## 真实刷新与分页

- 第一波前台自动刷新发现列表已更新而详情标题未更新，失败记录browser-poll-030.json保留。补充红回归后改为局部摘要绘制，保留评论输入节点、选区与焦点；另加在途刷新遇保存的保护。
- 第二波仅从独立GitHub API修改本次验收Issue标题，未点手动刷新。下一轮60秒检查在22.081秒后观察到详情更新，评论草稿仍在。22.081秒是当次等待下一轮的时间，不是轮询间隔。见browser-poll-wave2-030.json。远端标题已恢复，本地测试草稿已清除。
- 真实服务层读取openai/codex#13186的101条评论：100+1两页、无重复、coverage完整；未写入公共仓库，临时SQLite已清理。目录使用受控只读adapter，并未把该仓库注册到桌面项目。见comments-live-030.json/md，不能据此宣称Codex内全部信息已真机验收。

## 检查与本机安装

| 验证层 | 实际结果 |
| --- | --- |
| 独立Trellis检查 | 最终195测试通过，0失败/跳过；49个JavaScript模块语法通过。未配置TypeScript或独立lint，不称它们通过。见remaining-check-result.md。 |
| 构建与包外stdio | 0.3.0自包含产物可启动；1个global入口，写入app-only，UI资源、图标、非法参数校验通过。 |
| 本机已安装缓存 | issue-hub@yg 0.3.0，8文件SHA256全部一致；安装后App Server发现8工具、1global、2个server图标变体、正式UI可读。见installed-hashes-0.3.0.json与installed-product-0.3.0.json。 |
| doctor与真实页面连接检查 | Windows、Node24、Git、gh、Codex、GitHub登录、项目接口、会话身份和SQLite九项均ok。页面结果见browser-final-local-030.json；其中后续关闭按钮的测试选择器歧义与诊断结果分开记录。 |
| 实际浏览器绑定修改 | 有效绑定可重新选择并保存，没有打开聊天或写远端；当前Issue保持#5。见browser-workspace-corrected-030.json。 |
| Windows可转交包 | 最终ZIP版本0.3.0，12文件；独立临时CODEX_HOME执行CheckOnly并实际安装issue-hub@issue-hub-review成功，清理完成，实际用户配置未改。见bundle-final-check-030.json。 |

Windows验收包：[issue-hub-0.3.0-windows-1793779429144.zip](https://github.com/phoben/agent-skills/blob/fe7ed4c9e4c0f568c18b2b6ede0023b46aca9094/.trellis/tasks/11-04-issue-hub-product/artifacts/final/issue-hub-0.3.0-windows-1793779429144.zip)。SHA256为 `e0d5265b5fdc90fe39b4daeb241ccbb73475570703f4eb68cda1e77731728f1a`。包的review源用于发布前转交验收，没有修改正式YG源，也没有包含个人凭据、缓存或聊天正文。

## 保留的验收边界

1. 原生Codex新草稿是否位于正确工作区、原未发送草稿是否保留、手动发送后关联并返回同一聊天，仍需用户按desktop-checklist.md观察。没有实际创建、打开或发送聊天。
2. 完整桌面项目清单的人工核对仍未完成；真实接口、嵌套发现、部分覆盖与失效保护分别有证据，触限不冒充全量。
3. 另一台真实Windows电脑与另一位成员授权仍未验收。同一台机器的隔离profile安装不是第二台电脑。
4. GitHub无通用原子CAS，普通编辑保守检查revision但仍有检查到写入之间的竞争窗口。权限失效、限流、响应丢失与并发边界由隔离测试覆盖，不称人为触发了所有真实故障。
5. 旧Codex身份域无法证明同义时不认领；API Key或未知身份下会话关联受限，Issue管理可继续。

当前Windows Computer Use技能明确禁止自动操作Codex桌面UI，因此不能通过自动化补齐第1项。任务保留待验状态，收到用户观察或第二台机器结果后继续核对，不以自动测试替代。
