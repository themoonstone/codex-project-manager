# 模拟案例：订单导出少了两条记录

[简体中文首页](../README.zh-CN.md) · [English README](../README.md)

六张图演示如何从只读盘点走到复测和交付判断。图内为中文。订单、报告、会话角色、配置和执行结果均为模拟。

## English summary

A fictional export produced 98 of 100 expected orders. The team reported a fix in R2, while the available test report covered R1. The coordinator previews a rename and two handoffs. Only the R2 retest is approved and sent in the simulation. The new report verifies all 100 orders exactly once for the same test sample. The fix is ready within that tested scope. Production remains unverified.

Figure 3 keeps the same model and illustrates changes to reasoning effort only. The suggested settings are never applied in the walkthrough. The retest in Figure 5 uses the current settings.

## 01 · 先核对能不能交付

![模拟报告 T01：R1 在测试环境导出 98 单，缺少 051 和 100](images/order-export/01-export-gap.png)

```text
谁在查导出问题？修完能交付吗？只看本项目，先别修改或派发。
```

T01 只覆盖 R1。接口会话报告 R2 已修复，此时仍需用同一批订单复测 R2。

## 02 · 先预览改名

![模拟改名方案 P1 第 1 版，A03 为测试会话改名](images/order-export/02-rename-preview.png)

```text
给工作会话按职责编号，资料按主题命名。先列出新旧标题，等我确认再改。
```

在同一会话看到当前预览后，如只想改测试会话，可回复：

```text
只批准 P1 第 1 版 A03，其他标题不改。
```

## 03 · 同一模型，按任务建议推理强度

![模拟设置建议：保留模型，接口复核临时从中档升至高档，复核后调回](images/order-export/03-reasoning-effort.png)

```text
列出当前模型全名和推理强度。保持各会话现有模型，只建议谁该升降档、何时调回。
```

图中 01 接口留在同一个模型，建议暂用高档复核分页逻辑，结束后调回中档。模型名称和档位用于演示，实际以目标会话支持的选项为准。

## 04 · 核对派发原文

![模拟派发方案 P2 第 1 版：B01 发测试，B02 发发布，两项均待批准](images/order-export/04-handoff-preview.png)

```text
把收件人、消息原文和权限列给我。先留草稿，等我按编号批准。
```

B01 请测试用 R2 导出样本 S 并逐一核对订单号。B02 请发布会话只读摘录 R1 的 T01。两项预览均沿用当前设置。

## 05 · 只批复测，再回读结果

![模拟执行：只发送 B01，B02 留稿；R2 复测 100 单，无缺失或重复](images/order-export/05-selective-approval.png)

审批示例。实际操作时，按你自己会话内当前预览的版本和编号回复：

```text
只批准 P2 第 1 版 B01，沿用当前设置。B02 不发。发完请回读测试结果。
```

模拟中 B01 只发送一次，B02 留稿。回读的 T02 显示样本 S 的 100 个订单号全部匹配，包括先前缺少的 #051 和 #100。

## 06 · 按证据说明交付范围

![模拟交付判断：R1 少两单；R2 在测试环境通过，生产环境待验证](images/order-export/06-delivery-check.png)

```text
请对照两份报告，告诉我哪些能交付，哪些还不能确认。列出判断依据。
```

T02 支持交付 R2 的订单导出修复，证据范围是测试环境中的样本 S。生产环境尚未验证，发布会话仍未收到任务。
