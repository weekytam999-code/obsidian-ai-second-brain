# 连接 Codex：先选路线，再配置

## 路线一：直接访问本地 Vault

适合：Codex 和 Obsidian 运行在同一台电脑，用户可以把 Vault 文件夹作为工作目录或授权目录。

优点：

- 不需要额外插件；
- 直接处理 Markdown、PDF、Word、图片和视频；
- 移动附件和检查目录更直接；
- 不需要 API Key。

限制：

- Codex 必须拥有该文件夹的读写权限；
- 用户要清楚哪一个文件夹是真正的 Vault；
- 云端会话不能自动访问本机文件。

推荐测试：

1. 让 Codex 只读列出 Vault 顶层目录。
2. 读取一篇无敏感信息的测试笔记。
3. 要求 Codex说明它实际读到的绝对路径。
4. 未确认路径前不要写入。

## 路线二：通过插件的 MCP 服务

适合：希望使用标准 MCP 工具读取、搜索和修改 Obsidian，或客户端不能直接操作 Vault 文件夹。

插件提供 Streamable HTTP MCP：

```text
https://127.0.0.1:27124/mcp/
```

把 API Key 保存在环境变量：

```bash
export OBSIDIAN_API_KEY="在本机填写"
```

Codex CLI 可使用：

```bash
codex mcp add obsidian \
  --url https://127.0.0.1:27124/mcp/ \
  --bearer-token-env-var OBSIDIAN_API_KEY
```

对应的 `~/.codex/config.toml` 结构为：

```toml
[mcp_servers.obsidian]
url = "https://127.0.0.1:27124/mcp/"
bearer_token_env_var = "OBSIDIAN_API_KEY"
```

不要把真实 Token 写成：

```toml
http_headers = { Authorization = "Bearer 真实密钥" }
```

环境变量仍需对启动 Codex 的进程可见。修改 MCP 配置后，如果工具没有出现，重启 Codex 再检查。

如果自签名证书无法被客户端信任，可以在插件设置中启用 HTTP，并把 URL 改为：

```text
http://127.0.0.1:27123/mcp/
```

仅限本机回环地址使用，不对局域网或公网开放。

## 连接后的只读验收

依次测试：

1. 列出 Vault 根目录；
2. 搜索一个确定存在的词；
3. 读取一篇测试笔记；
4. 检查返回路径是否属于目标 Vault；
5. 查看工具列表中是否存在读取、写入、移动和删除类工具。

不要在验收阶段调用删除、覆盖或命令执行工具。

可使用提示词：

```text
只读测试 Obsidian 连接：列出 Vault 根目录，搜索“测试”，读取一篇测试笔记。不要创建、修改、移动或删除任何文件。最后告诉我你实际访问的 Vault 和可用工具。
```

## 哪条路线更合适

| 情况 | 推荐路线 |
|---|---|
| Codex 与 Obsidian 在同一台电脑 | 直接文件访问 |
| 需要 MCP 标准工具和精确接口 | Local REST API with MCP |
| 需要处理大型本地附件 | 直接文件访问 |
| 只需要搜索和读取笔记 | 两种都可以 |
| 运行在远程云端 | 不要直接暴露本机插件；改用安全远程方案 |

两条路线也可以共存，但应明确一次任务到底通过哪条路线执行，避免重复写入。

## 官方来源

核验日期：2026-07-31。

- Codex MCP 配置：https://learn.chatgpt.com/docs/extend/mcp#streamable-http-servers
- Codex MCP 命令：https://learn.chatgpt.com/docs/developer-commands#codex-mcp
- Obsidian 插件 MCP 说明：https://github.com/coddingtonbear/obsidian-local-rest-api#mcp-model-context-protocol

