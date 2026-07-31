---
name: obsidian-ai-second-brain
description: 从零教学搭建 Obsidian 与 Codex 联动的 AI 知识库。用于用户想安装和配置 Local REST API with MCP、比较本地文件访问与 MCP 连接、用 PARA 设计 Vault、建立文字与附件收件箱、整理文章视频 PDF Word、设置审核确认边界、维护 YAML 索引双向链接和每周整理流程，或希望理解“AI 第二大脑”如何真正运作时。默认先讲解和展示方案，不修改用户 Vault，除非用户明确授权执行。
---

# Obsidian AI Second Brain

## 教学目标

带用户完成一次真实闭环，而不是只创建文件夹：

> 信息进入 → AI提取 → 人工确认 → PARA归档 → 索引链接 → 实际复用 → 结果回流

强调三个结论：

1. 插件只负责连接，不会自动替用户建立知识体系。
2. PARA 只提供结构，收件箱、审核规则和复用流程决定系统能否长期运行。
3. AI负责提取、整理、检索和连接；用户负责目标、事实、判断和授权。

## 教学顺序

按以下顺序指导，不一次灌输全部内容：

1. 询问用户使用 macOS、Windows 还是 Linux，以及 Vault 放在哪里。
2. 解释两种连接路线，帮助用户选择最简单的一种。
3. 需要 MCP 或 REST API 时，指导安装 `Local REST API with MCP`。
4. 先做只读连接测试，不立即开放自动写入。
5. 使用 PARA 和两个收件箱搭建最小目录。
6. 选一篇文章、一个视频或一份文件跑通完整流程。
7. 建立审核规则、索引和附件归位规则。
8. 最后再增加每周维护或自动化。

## 按需读取参考资料

- 安装 Obsidian 插件、测试端口或排查证书：读取 [plugin-setup.md](references/plugin-setup.md)。
- 连接 Codex、比较本地文件和 MCP：读取 [connect-codex.md](references/connect-codex.md)。
- 设计目录、理解 PARA 和索引：读取 [para-vault-design.md](references/para-vault-design.md)。
- 整理链接、文章、PDF、Word、图片、音视频：读取 [capture-and-processing.md](references/capture-and-processing.md)。
- 设置确认边界、附件规则和每周维护：读取 [safety-and-maintenance.md](references/safety-and-maintenance.md)。
- 向用户解释如何下载或分享本 Skill：读取 [share-and-install.md](references/share-and-install.md)。

## 默认教学边界

- 默认只提供教程、目录建议、候选文件和检查清单。
- 用户没有明确授权时，不创建、覆盖、移动、合并或删除其 Vault 文件。
- 不要求用户在聊天中粘贴 API Key 或 Bearer Token。
- 不把示例里的占位符替换成真实凭证。
- 不承诺安装本 Skill 后会自动复制原作者的效果；实际效果取决于目录、规则、资料质量、权限和持续维护。
- 不把 ChatGPT、Codex、Obsidian、MCP、Skill 和插件混为一谈。

## 最小成功标准

教学完成时，用户应能回答：

- 我的 Vault 在哪里？
- Codex 是直接读文件，还是通过 MCP 连接？
- 新内容先放进哪个收件箱？
- 如何判断项目、领域、资源和归档？
- 哪些操作 AI 可以自动做，哪些必须先确认？
- 原始附件最终放在哪里？
- 一篇笔记如何通过索引和双向链接被再次调用？

至少用一条真实资料完成一次“收集—提炼—确认—归档—复用”演练，再把系统视为搭建完成。

## 推荐开场

先告诉用户：

> 我们先不追求复杂插件、向量数据库或知识图谱。先用一个收件箱、一套 PARA 目录和一份操作规则，跑通一条真实资料的完整生命周期。
