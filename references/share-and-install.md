# 分享、下载与安装

## 这是什么

这是一个教程型 Agent Skill。任何人都可以直接在 GitHub 阅读 `SKILL.md` 和 `references/`，即使不安装，也能按教程搭建知识库。

安装 Skill 的作用是让 ChatGPT 或 Codex 在用户提到相关任务时，按同一套教程继续指导。安装不会自动创建 Vault、安装 Obsidian 插件、复制目录或获得文件权限。

## GitHub 发布结构

将整个目录作为仓库内容发布：

```text
obsidian-ai-second-brain/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── plugin-setup.md
│   ├── connect-codex.md
│   ├── para-vault-design.md
│   ├── capture-and-processing.md
│   ├── safety-and-maintenance.md
│   └── share-and-install.md
└── assets/
    └── starter-vault/
```

不要提交个人 Vault、API Key、Token、聊天记录原文、绝对路径或未授权附件。

## 本地安装方式

下载完整目录后，可以放入 Codex 能发现的 Skill 目录，例如：

```text
$HOME/.agents/skills/obsidian-ai-second-brain/
```

或者放入某个项目的：

```text
.agents/skills/obsidian-ai-second-brain/
```

也可以让 `$skill-installer` 从 GitHub 仓库下载。安装后如果没有出现，重启 Codex。

显式调用示例：

```text
$obsidian-ai-second-brain 带我从零搭建 Obsidian AI 知识库，先不要修改任何文件。
```

## Skill 与插件的区别

- Skill：保存教程、判断方法和工作流程。
- Obsidian 插件：在 Obsidian 内提供 REST API 和 MCP 服务。
- MCP：让兼容客户端通过标准工具访问外部系统。
- Codex 权限：决定 Codex 能否直接读取本机 Vault。

分享 Skill 不会自动分享或安装 Obsidian 插件。用户仍需自行阅读插件安全说明并在 Obsidian 中启用。

## 分发建议

直接分享 GitHub 仓库适合教程阅读和手动下载。如果希望其他用户通过统一插件目录安装，官方建议进一步把 Skill 包装成 Codex/ChatGPT 插件；这属于下一步分发工作，不是本教程运行的前提。

## 官方来源

核验日期：2026-07-31。

- OpenAI Skill 文档：https://learn.chatgpt.com/docs/build-skills
- OpenAI 插件分发说明：https://developers.openai.com/plugins/build/plugins
- Agent Skills 开放规范：https://agentskills.io/specification
