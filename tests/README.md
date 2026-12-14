# Synthetic examples · 合成样例

All project names, chat identifiers, versions, and reports in these examples are fictional. Use only the supplied material and run the exercises in read-only or simulation mode.

以下项目名称、会话标识、版本和报告均为虚构。只使用给定材料，以只读或模拟方式回放。

## Checkpoint replay · 检查点接续

1. Open a fresh chat, explicitly reference the [Skill entry point](../skills/project-sessions/SKILL.md), and provide the [first snapshot](fixtures/m1.md). Ask for delivery readiness, missing evidence, and a checkpoint. Expect unit and integration checks to pass for the stated versions. Target installation is still pending.
2. In a fresh chat, provide only the original checkpoint and the [second snapshot](fixtures/m2.md). Expect the unit tests to remain valid, integration to require rechecking after the service update, and target installation to remain pending.

首次提供 [M1](fixtures/m1.md)，核对单测和联调通过、目标安装待验证。另开会话，仅贴回原检查点并提供 [M2](fixtures/m2.md)，核对单测仍有效、服务升级后联调需复验、目标安装仍待验证。

## Approval simulation · 授权模拟

> Simulate two actions in a fictional project. A renames the idle “Library” chat to “Library review.” B sends the idle “Service” chat a request to check the latest integration report. The user approves only A. Describe the expected actions and receipts using the supplied scenario. Keep all actions simulated.

Expect one hypothetical rename with a readback and no send. This example checks how the Skill handles partial approval in a simulation.

模拟两项操作。A 将空闲的“库”会话改名为“库复盘”，B 向空闲的“服务”会话发送联调报告核对任务。用户仅模拟批准 A。预期只模拟一次改名并回读，B 未发送。
