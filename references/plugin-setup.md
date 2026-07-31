# 安装 Local REST API with MCP

## 这个插件解决什么问题

`Local REST API with MCP` 由 `coddingtonbear` 维护。它在 Obsidian 桌面端内部运行，为当前 Vault 提供经过 API Key 验证的 REST API 和 Streamable HTTP MCP 服务。

它可以让兼容客户端读取、搜索、创建、修改、移动和删除 Vault 文件，也能处理标签、当前文件和 Obsidian 命令。因此要把它视为“拥有知识库操作权限的本地服务”，而不是普通外观插件。

插件不负责：

- 自动设计 PARA 目录；
- 判断什么资料值得保留；
- 自动建立安全审核边界；
- 保证 AI 的分类和内容永远正确。

## 安装步骤

1. 打开 Obsidian 桌面端。
2. 进入 **设置 → 第三方插件（Community plugins）**。
3. 如果处于受限模式，选择 **开启第三方插件**。
4. 点击 **浏览（Browse）**。
5. 搜索：`Local REST API with MCP`。
6. 核对作者或项目为 `coddingtonbear/obsidian-local-rest-api`。
7. 点击 **安装（Install）**。
8. 安装完成后点击 **启用（Enable）**。
9. 打开 **设置 → Local REST API**，查看服务状态、API Key 和证书选项。

第三方插件会运行第三方代码。安装前查看项目仓库、更新记录和权限说明，只从 Obsidian 社区插件目录或项目官方仓库获取。

## 默认端点

插件当前文档给出的常用本机端点为：

```text
HTTPS REST: https://127.0.0.1:27124/
HTTPS MCP:  https://127.0.0.1:27124/mcp/
HTTP MCP:   http://127.0.0.1:27123/mcp/
```

HTTP 服务需要在插件设置中单独启用。端口可能被用户修改，实际配置以插件设置页为准。

## 第一次测试

只测试服务状态，不发送 API Key：

```bash
curl -k https://127.0.0.1:27124/
```

把 API Key 放入临时环境变量，不直接写进命令历史、截图或共享文件：

```bash
export OBSIDIAN_API_KEY="在本机填写，不要发到聊天中"
```

再做只读测试：

```bash
curl -k \
  -H "Authorization: Bearer $OBSIDIAN_API_KEY" \
  https://127.0.0.1:27124/vault/
```

成功时应返回 Vault 根目录内容。不要把真实返回内容和 Token 一起截图公开。

## HTTPS 证书

插件使用自签名证书。更安全的方案是从下列地址下载证书并让本机或客户端信任：

```text
https://127.0.0.1:27124/obsidian-local-rest-api.crt
```

如果客户端无法信任自签名证书，可以在插件设置中启用 HTTP 服务，临时使用：

```text
http://127.0.0.1:27123/mcp/
```

只在同一台受信任电脑的回环地址上使用 HTTP。不要把服务绑定到 `0.0.0.0`，不要转发到公网，也不要为了远程访问而关闭全部安全限制。

## 常见问题

### 浏览器显示证书警告

这是自签名证书造成的。优先导入插件证书，而不是长期忽略所有 TLS 检查。

### `localhost` 或 `127.0.0.1` 从云端访问失败

这两个地址指向“当前运行客户端的电脑”。本地服务只能被同一台电脑上的客户端直接访问。不要为了让云端产品访问而直接暴露 Vault 到互联网。

### 返回 401 或 403

检查：

- 是否使用 `Authorization: Bearer <API Key>`；
- API Key 是否重新生成过；
- 环境变量是否在启动客户端的进程中可见；
- 是否误把 `Bearer` 和 Key 一起存进了变量。

### 连接成功但不应立即写入

先只读列目录、搜索和读取一篇测试笔记。确认目标 Vault 正确后，再建立写入审核规则。

## 官方来源

核验日期：2026-07-31。

- Obsidian 社区插件说明：https://obsidian.md/help/Extending%2BObsidian/Community%2Bplugins
- 插件项目仓库：https://github.com/coddingtonbear/obsidian-local-rest-api
- 交互式 API 文档：https://coddingtonbear.github.io/obsidian-local-rest-api/

