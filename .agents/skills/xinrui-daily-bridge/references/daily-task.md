# 每日任务配置

本任务使用 Codex 桌面端正规 schedule task。用户选择：**每天 09:00，America/New_York**。平台赛事日期仍从新睿读取。每次调用本 skill，只处理一副，完成后返回结果和中文记录链接。日程不负责唤醒、解锁或登录。

以下为现有任务的历史配置和恢复入口。项目已进入 Legacy，任务已暂停；只有用户明确恢复后才核对最新任务、部署与平台状态。主分支的旧入口与历史 v3/v7 部署必须分别核对。

| 设置 | 值 |
|---|---|
| 时间 | 每天 09:00 America/New_York |
| skill | `/Users/tingranwang/.codex/worktrees/daily-bridge-integration/bridge-coup/.agents/skills/xinrui-daily-bridge/SKILL.md` |
| bridge_repository | `/Users/tingranwang/.codex/worktrees/daily-bridge-integration/bridge-coup` |
| codex_runtime | `/Users/tingranwang/.nvm/versions/node/v24.12.0/bin/codex`；本轮读回 0.160.0，沿用生产模型配置 |
| records | `~/Library/Application Support/BridgeCoup/records/xinrui-daily-bridge/` |
| task id／名称 | `automation`；“新睿每日单副” |
| 类型／目标聊天 | thread heartbeat／`01a16c74-47e8-7bb1-988e-7a91adee00f3` |
| 历史部署记录 | `~/Documents/Codex/archives/bridge-coup/2026-12-25-legacy/bridge-spec61-implementation-2026-10-25/deployment.md` |
| 历史牌局与绑定记录 | `~/Documents/Codex/archives/bridge-coup/2026-12-25-legacy/xinrui-daily-bridge/`（见 [Legacy 记录](../../../../docs/archive/legacy-2026-12-25.md)） |
| 正规任务读回 | `/Users/tingranwang/.codex/automations/automation/automation.toml` |

PR #60 已合并，后续未合并的 PR #65 历史部署 checkout 仍保留。恢复时先核对该 checkout、入口版本及当前 skill，主分支旧入口不得直接代替 v3/v7 历史部署。缺少 checkout／runtime 时保存并报告配置缺失。后续启用或路径变化以正规任务的新读回同步状态。

任务已暂停。将来的新记录写入上表 records，首次恢复时先核对历史牌局与当前平台。2026-11-07 未完成牌的原 Expert 绝对期限已过，不能重建；待核实原赛事已结束或不可用后才可绑定新副。历史快照的旧绝对路径由 Legacy 归档相对目录定位，不作为运行输入。

需要更新正规任务时，可用以下自然语言作为 prompt 主体，填入上表实际路径；现有任务优先更新：

> 使用 $xinrui-daily-bridge（绝对路径 SKILL.md）运行一次每日单副任务。Bridge Coup checkout：实际绝对路径；Codex runtime：实际绝对路径；记录目录：实际绝对路径。按 skill 检查已有记录与平台同一赛事牌号，优先接续未完成牌；本赛事每日单副已完成或另一运行仍在操作时不再开牌。使用正式 bridge-external 入口；叫牌、防守、claim 和总结保持外层真实归因。以新睿显示的赛事日期为准，完成后停止，不开启下一副。遇到无法核对、登录／桌面条件不足或生产调用失败时保存现场并报告未完成。完成、失败或需要用户行动时返回简短状态与可打开的中文记录链接；状态未变化且无可行动事项时保持安静。

启用前把 skill 及随附 references/assets 放在持久且可发现的位置，核对 prompt 指向的同一版本和正式入口。已有日程优先更新，避免重复；配置／修改日程需有用户授权。只使用桌面端提供的正规 automation 工具，不生成自建 cron、守护进程或额外调度产品。

工程验收只安排最终一次完整真实单副，使用此同一 skill／入口；无需再开一副验证定时触发。若最终副为防守或全 pass，明确 Expert 未在该副触发，只允许用已有做庄公开局面补一次局部真实调用。不为抽中角色另开完整副。半小时左右是当前体验预期，不能为赶时间强制 claim。
