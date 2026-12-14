# Codex Project Manager

[English](README.md)

`project-sessions` 是一个 Codex Skill，用于复盘和协调跨会话、跨仓库的长期软件与研究项目。一个仓库更新后，哪些测试结果仍然有效？还有什么阻碍交付？该由谁补验？

参见[安装指南](INSTALL.zh-CN.md)、[变更记录](CHANGELOG.md)和[贡献说明](CONTRIBUTING.md)。

- 盘点项目会话，标明历史覆盖缺口。
- 按目标版本和环境核对交付证据，并用检查点在新会话接续复盘。
- 预览会话变更和交接，给出任务配置建议，核对逐项批准后的结果。

默认从只读检查开始。批准真实派发前，请核对消息全文、目标、允许写入的范围和配置。派发可能消耗额度并启动任务，设置可能延续并需要手动恢复。工具、回读和用量计量取决于宿主。

## 在当前仓库试用

在仓库根目录打开 Codex 会话，明确指定本项目的 [Skill 入口](skills/project-sessions/SKILL.md)。

> 请按本仓库的 `skills/project-sessions/SKILL.md` 工作，按需读取它引用的文件。只使用 `tests/fixtures/m1.md` 中的合成项目材料，判断能否交付、还缺哪些证据、该由谁补齐，并给出可复制的检查点。实际项目会话、源码和其他样例均不在本次复盘范围内。

再开一个会话，仅提供上轮检查点和[第二份快照](tests/fixtures/m2.md)，询问服务升级后哪些结果仍有效。库单测仍有效，联调需复验，目标机安装仍缺证据。

## 预览一轮分工

> 请按本仓库的 Skill 规划下一轮评审。优先复用已有会话，指出写入冲突，列出消息全文、建议推理强度和恢复条件。现在只预览。

在同一会话按编号批准当前预览中的具体操作。模拟记录和检查点不携带执行权限。参见[派发规则](skills/project-sessions/references/actions.md)、[强度建议](skills/project-sessions/references/effort.md)和[合成样例](tests/README.md)。

## 许可证

版权所有 © 2026 themoonstone。本项目采用 [Apache License 2.0](LICENSE)。
