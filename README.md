# Obsidian AI Second Brain

> 从插件连接到 PARA 工作流，搭建真正可维护、可复用、可持续成长的 AI 第二大脑。

这不是一份“安装完就自动变聪明”的魔法插件，也不是让你先建几十个文件夹的整理教程。

它是一套可直接阅读、也可作为 Agent Skill 安装的中文实践指南，帮助你把 Obsidian、Codex、MCP、PARA、收件箱、附件管理和人工审核组合成一条真正能运行的知识工作流：

```text
信息进入 → AI 提取 → 人工确认 → PARA 归档 → 索引链接 → 实际复用 → 结果回流
```

## 你会学到什么

- 在 Obsidian 中安装并配置 `Local REST API with MCP`
- 理解“Codex 直接读取本地文件”和“MCP 连接”的区别
- 用 PARA 组织项目、领域、资源和归档
- 建立文字收件箱与附件收件箱
- 整理网页、PDF、Word、图片、音频和视频资料
- 设计 YAML、索引、双向链接和附件归位规则
- 划清 AI 自动整理与人工确认的权限边界
- 建立每周维护流程，让知识库持续可用

## 为什么值得搭建

知识库的价值不在于收藏了多少资料，而在于需要写作、学习、决策或推进项目时，AI 能找到经过你确认的背景、规则、案例和方法，并把本次成果重新沉淀回系统。

真正的“第二大脑”不是一个静态仓库，而是一个循环。

## 最快开始

### 只看教程

从 [SKILL.md](SKILL.md) 开始，根据任务按需阅读 `references/`：

- [安装 Obsidian 插件](references/plugin-setup.md)
- [连接 Codex](references/connect-codex.md)
- [设计 PARA 目录](references/para-vault-design.md)
- [收集与整理资料](references/capture-and-processing.md)
- [安全边界与持续维护](references/safety-and-maintenance.md)

### 复制起步目录

`assets/starter-vault/` 提供了一套精简的中文起步框架。请先阅读模板内容，再把需要的目录复制到自己的 Vault。不要直接覆盖已有笔记。

### 作为 Agent Skill 使用

把本仓库克隆或下载到 Agent 可发现的 Skill 目录，例如：

```text
$HOME/.agents/skills/obsidian-ai-second-brain/
```

显式调用示例：

```text
$obsidian-ai-second-brain 带我从零搭建 Obsidian AI 知识库，先只给方案，不要修改文件。
```

安装 Skill 不会自动安装 Obsidian 插件、创建 Vault、获得文件权限或复制任何人的知识库内容。

## 推荐学习路线

1. 先确定 Vault 位置和同步方式。
2. 选择本地文件访问或 MCP 连接路线。
3. 只读测试连接，不急着开放写入。
4. 用最小 PARA 目录和两个收件箱起步。
5. 选一条真实资料跑通完整闭环。
6. 再增加审核规则、索引、附件归位和每周维护。

## 仓库结构

```text
obsidian-ai-second-brain/
├── SKILL.md                 # Skill 入口与教学顺序
├── agents/openai.yaml       # Agent 展示信息
├── references/              # 分主题教程
├── assets/starter-vault/    # 精简 PARA 起步模板
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE
```

## 安全提醒

- 不要公开个人 Vault、内部材料或未授权附件。
- 不要把 API Key、Bearer Token、密码或私有地址提交到 GitHub。
- 默认先只读测试；覆盖、删除、合并和移动正式内容前应人工确认。
- 本项目是教程和工作流模板，不替你做数据备份，也不保证第三方插件的安全性或可用性。

如发现凭据误提交，请立即撤销并更换凭据，而不是只删除最新一次提交。详见 [SECURITY.md](SECURITY.md)。

## 相关项目与文档

- [Obsidian Community plugins](https://obsidian.md/help/Extending%2BObsidian/Community%2Bplugins)
- [Local REST API with MCP](https://github.com/coddingtonbear/obsidian-local-rest-api)
- [OpenAI Agent Skills](https://learn.chatgpt.com/docs/build-skills)
- [Agent Skills specification](https://agentskills.io/specification)

## 许可证

本项目采用 [MIT License](LICENSE)。欢迎学习、修改和分享；转载或二次发布时请保留许可证和来源说明。
