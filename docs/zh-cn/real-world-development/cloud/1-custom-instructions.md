---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解一些背景信息，就应确保它能够获取这些上下文。[指令文件][instruction-files]用于提供此类指导，让 Copilot 不仅了解要做*什么*，还了解应该*如何*完成。

本练习将学习如何：

- 了解项目上下文、编码指南和文档标准如何通过存储库自定义指令及按路径限定的指令文件传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 路径不同，本练习不会使用提示对比更新指令前后的效果。Copilot 云智能体会异步处理 GitHub 议题，因此难以实时并排展示差异。你会在后续审查云智能体创建的拉取请求时看到指令的影响。

## 指令文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用暗色模式并具有现代感。
- 代码应使用 TSDoc 文档注释。
- 每个文件开头都应有一段注释，说明文件的用途。

通过使用指令文件，可确保 Copilot 遵循这些实践要求完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求。你可以指定编码约定、库以及喜欢的注释形式。指令既可以适用于整个存储库，也可以针对特定类型的文件。

指令文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送此文件，适合存放技术栈、项目概况、最佳实践等项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 代码生成，不适用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时，都会使用存储库级指令和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还支持其他标准格式的指令文件，例如 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

项目示例展示了常见方法：

- 将 `copilot-instructions.md` 用于项目级指导，例如项目概况、结构和全局编码标准。
- 使用 `*.instructions.md` 指导特定文件类型（例如单元测试、Astro 组件和数据层）或特定任务。
- 使用自然语言，确保指导清晰，并提供代码示例。

指令文件没有唯一的组织方式，可以通过实践找到适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应建立完善的指令文件集合。示例项目中包含多种任务的说明，例如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮助生成指令文件。不同产品界面提供的操作不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。
>
> 需要模板或起点？可以查看 [awesome-copilot][awesome-copilot]，其中收录了指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

查看本存储库附带的指令文件，包括一个核心 `copilot-instructions.md` 和一组 `*.instructions.md` 文件。可以在 GitHub 网页中打开，也可以在已启动的 codespace 中查看。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。留意 **Code standards** 下的 **GitHub Actions Workflows** 指南。这些内容适用于与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹，查看 Astro、Drizzle 数据层、测试等说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。顶部的 `applyTo` 字段设置了相对于存储库根目录的 glob；这里匹配 TypeScript 测试文件，例如 `**/*.test.ts`。
5. 查看此文件中针对本项目单元测试的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。留意它对其他说明文件（例如 `unit-tests.instructions.md`）及项目现有文件的链接。这种方式可将大型指令集拆分成较小、可复用的文件，并提供可参考的示例。路径相对于指令文件所在位置。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但目前尚未要求在代码中添加文档。接下来会添加 TSDoc 注释和文件注释头的规则。

## 添加新的存储库标准

本练习要进行的唯一编辑是添加一条项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释头。后续练习中，云智能体处理你分配的议题时会读取这项规则。

编辑前先创建分支。云智能体会从议题目标分支读取指令，但仍应以清晰方式提交更改：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将编码标准加入该文件，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到大约在第 27 行的 **Code formatting requirements** 部分。注意其中记录了编码标准，但尚无代码文档规则。
3. 在现有标准下方添加以下内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所示，可以在存储库级别（`.github/copilot-instructions.md`）创建全局指导，也可以使用 `*.instructions.md` 文件指导特定语言、文件类型或任务。存储库级文件适合放置 TSDoc 注释规则等全局标准。

## 提交、推送并合并指令更新

云智能体会从议题目标分支读取指令。下一练习中，将议题分配给 Copilot 时，它会从 `main` 分支创建分支。因此必须先将指令更改合并到 `main`，云智能体才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。这样云智能体就能在下一练习中读取这些指令。

> [!TIP]
> 如果希望直接在 `main` 上操作，也可以跳过分支步骤并直接提交。这里创建分支是为了让工作坊更贴近真实项目实践。

## 总结和后续步骤

你了解了 Copilot 如何获取项目指令，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。后续练习中，云智能体创建的拉取请求将展示此标准的效果。

接下来，将第一个议题[分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
