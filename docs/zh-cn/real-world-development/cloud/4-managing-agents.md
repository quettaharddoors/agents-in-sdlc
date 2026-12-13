---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前两项练习中，你要求 Copilot 云智能体执行了三项改进用户体验和添加功能的任务。云智能体虽然以异步、自主的方式工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有具有未关闭拉取请求 (PR) 的智能体任务、探索执行的操作，甚至引导进行中的会话。

本课将介绍如何：

- 使用智能体页面监控云智能体任务。
- 在会话进行中引导智能体添加功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也应添加浅色模式。既然正在更新网站样式并添加切换功能，顺便加入浅色模式很合适。你将引导智能体同时添加浅色和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 具体显示的步骤会因 Copilot 当前的工作状态和采用的方法而异。

4. 注意右侧显示的 PR 面板。可以通过它查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

了解当前任务后，在智能体处理高对比度模式时要求它也添加浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。会话标题取决于 Copilot 使用的名称和当前进度。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始执行任务。出现与示例相似的消息时，即表示开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，突出显示引导活动会话对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 注意 Copilot 如何确认提示词并将新要求纳入工作流。

## 等待 Copilot 完成工作

与之前一样，Copilot 会开始处理更新后的任务。它会先完成发送消息时正在执行的步骤，再将新请求加入工作流程。

这可能需要几分钟。等待时可以回顾目前学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。通过任务控制中心，可以跟踪所有正在进行和已完成的任务、审查工作，也可以在任务进行中调整范围或补充指导。

本课介绍了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 在会话进行中引导智能体添加功能。

Copilot 正在完成无障碍功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
