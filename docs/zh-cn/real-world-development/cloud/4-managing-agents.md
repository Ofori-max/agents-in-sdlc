---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你要求 Copilot 云智能体执行了三项任务，以改善用户体验并添加功能。云智能体虽然异步且自主运行，但监控任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有带有未关闭拉取请求 (PR) 的智能体任务，检查其执行过程，甚至引导进行中的会话。

本课将学习如何：

- 使用智能体页面监控云智能体任务。
- 在会话进行中引导智能体添加功能。

## 场景

分配高对比度模式任务后，团队意识到也应该添加浅色模式。由于智能体已经在修改网站样式并添加切换功能，因此适合在同一任务中一并实现。你将引导智能体，在添加高对比度模式的同时也实现浅色模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表应包含已分配给 Copilot 的任务，例如：
   - 为代码库补充文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 具体显示的步骤因 Copilot 当前的工作状态和执行方式而异。

4. 留意右侧显示的 PR 面板。可以通过它查看 PR 和更改的文件。

## 引导云智能体

现在已了解当前任务状态，请求 Copilot 在实现高对比度模式的同时添加浅色模式。

1. 选择添加高对比度模式的会话。具体标题取决于 Copilot 使用的名称和当前工作状态。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始工作。此时会出现类似下文的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

   ```plaintext
   在添加高对比度模式的同时，也添加浅色模式。浅色模式也应该有一个开关，供用户选择显示模式。
   ```

   ![Copilot 智能体页面中突出显示的引导活动会话对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其加入工作流程。

## 让 Copilot 完成工作

Copilot 会继续处理更新后的任务！它会先完成发送提示时正在执行的步骤，再将新请求加入工作流程。

和之前一样，这可能需要几分钟。等待期间，可以回顾目前学到和体验的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控并引导 GitHub Copilot 云智能体任务的中心。可通过这个控制中心跟踪所有进行中和已完成的任务、审查工作过程，并重定向会话以调整范围或补充指导。

本课介绍了：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话以请求添加功能。

Copilot 正在完成无障碍功能。接下来，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
