# Codex Project Manager

[English](README.md) · [安装与升级](INSTALL.zh-CN.md) · [下载 Skill](https://github.com/themoonstone/codex-project-manager/releases/download/v0.1.0-rc.1/project-sessions-v0.1.0-rc.1-apache.zip)

同一个项目开了好几个 Codex 会话，一个写代码，一个跑测试，还有一个在排查问题。想知道现在做到哪了？装好 `project-sessions` 后，在项目里新开一个会话，直接问：

> 帮我看看这个项目有哪些会话，各自在做什么？哪些还需要我跟进？

这个 Skill 帮你查看分工、核对进度、建议下一步。**第一次试用只需提问，不用给会话编号，也不用先建任务表。**

[查看六图案例：订单导出复测](docs/order-export-case.md) · 模拟示例，图内为中文，附英文摘要。

<a href="docs/order-export-case.md"><img src="docs/images/order-export/01-export-gap.png" width="144" alt="模拟报告：应导出 100 单，实际 98 单"></a>

## 第一次怎么用？

### 1. 装到你想管理的项目

1. [下载预发行版 ZIP](https://github.com/themoonstone/codex-project-manager/releases/download/v0.1.0-rc.1/project-sessions-v0.1.0-rc.1-apache.zip) 并解压，打开里面的 `skills` 文件夹。
2. 在自己的项目根目录创建 `.agents/skills/`。如果已经有这个目录，直接用就行。
3. 把解压出来的 **整个 `project-sessions` 文件夹** 复制进去。如果已有同名文件夹，先看[升级说明](INSTALL.zh-CN.md)，避免覆盖自己的修改。

装好后，目录应该是这样：

```text
你的项目/
└── .agents/
    └── skills/
        └── project-sessions/
            ├── SKILL.md
            └── references/
```

### 2. 在 Codex 里打开这个项目，新建一个会话

可以沿用当前模型和推理强度。先试试最上面的那句话。正常情况下，你会看到会话数量、各自的分工，以及哪些信息还不能确认。仅凭标题推断的分工，不代表任务已经完成。

如果没有自动触发，或你装过同名 Skill，可以直接指定项目里的文件：

> 请读取 `.agents/skills/project-sessions/SKILL.md`，按里面的说明盘点当前项目的会话。只查看，不做任何修改。

如果当前环境无法列出会话，可以粘贴几段进度摘要，让它只根据这些材料做判断。

## 接下来可以怎么问？

**想知道能不能交付**

> 帮我核对一下项目进度。哪些已经有测试结果，哪些只是说做完了？现在最需要解决什么？

**想知道哪个会话值得提高推理强度**

> 看看每个会话现在用的模型和推理强度。哪些值得调高，什么时候调回来？先给建议，不要改设置。

**想把下一轮工作分下去**

> 根据当前进度安排下一轮工作。列出准备发给谁、具体发什么，先让我看看，不要发送。

确认目标、消息内容、可修改范围和配置后，在同一会话里按预览编号批准，例如“只批准 A01”。派发可能启动任务并消耗额度，部分设置可能需要手动恢复。

**想换个新会话继续**

> 帮我写一段可以粘贴到新会话的交接摘要，包括当前目标、已验证的结果、未解决的问题和下一步。

## 还没有多会话项目？

可以在本仓库根目录打开 Codex，用[示例项目](tests/README.md)做一次只读演练。示例在源代码仓库里，精简安装包不含示例。

> 请按 `skills/project-sessions/SKILL.md` 的说明，只用 `tests/fixtures/m1.md` 判断项目能否交付、还缺什么、谁来补齐。不要读取真实会话。最后给我一段交接摘要。

想试试版本变化后如何复查？在新会话中粘贴交接摘要，让它对照[第二份样例](tests/fixtures/m2.md)检查哪些测试需要重跑。

[变更记录](CHANGELOG.md) · [参与贡献](CONTRIBUTING.md) · [派发规则](skills/project-sessions/references/actions.md) · [推理强度建议](skills/project-sessions/references/effort.md)

## 许可证

版权所有 © 2026 themoonstone。本项目采用 [Apache License 2.0](LICENSE)。
