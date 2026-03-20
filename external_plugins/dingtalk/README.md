# DingTalk (钉钉)

Connect a DingTalk bot to your Claude Code with an MCP server.

When you message the bot, the MCP server forwards it to Claude and provides tools to reply and send files. DingTalk uses Stream Mode (WebSocket) — no public domain required.

## Prerequisites

- [Bun](https://bun.sh) — the MCP server runs on Bun. Install with `curl -fsSL https://bun.sh/install | bash`.

## Quick Setup
> Default pairing flow for a single-user DM bot. See below for groups and multi-user setups.

**1. Create a DingTalk application and bot.**

Go to the [DingTalk Developer Platform](https://open-dev.dingtalk.com/) and create an Enterprise Internal Application (企业内部应用).

Navigate to **Robot** (机器人) and enable the bot capability.

Under **Bot Configuration** (机器人配置), set the message receiving mode to **Stream Mode** (Stream 模式). No public domain required.

**2. Grant permissions.**

In your app's **Permission Management** (权限管理) page, search and apply for these permissions:

| Permission | Code | Purpose |
| --- | --- | --- |
| Robot send message (企业内机器人发送消息) | `qyapi_robot_sendmsg` | Send DM/group messages via REST API (**required**) |
| Get employee directory (获取企业员工通讯录) | `qyapi_get_member` | Look up user display names (optional) |

> Without `qyapi_robot_sendmsg`, the bot cannot send any messages and will return `AccessDenied` errors.

**3. Get your credentials.**

Navigate to **Credentials** (凭证与基础信息) and find:
- **AppKey** (Client ID)
- **AppSecret** (Client Secret)

**4. Install the plugin.**

These are Claude Code commands — run `claude` to start a session first.

```
/plugin install dingtalk@claude-plugins-official
/reload-plugins
```

Check that `/dingtalk:configure` tab-completes. If not, restart your session.

**5. Give the server the credentials.**

```
/dingtalk:configure <clientId> <clientSecret>
```

Writes `DINGTALK_CLIENT_ID=...` and `DINGTALK_CLIENT_SECRET=...` to `~/.claude/channels/dingtalk/.env`. You can also write that file by hand, or set the variables in your shell environment — shell takes precedence.

**6. Relaunch with the channel flag.**

The server won't connect without this — exit your session and start a new one:

```sh
claude --channels plugin:dingtalk@claude-plugins-official
```

**7. Pair.**

DM your bot on DingTalk — it replies with a 6-character pairing code. In your assistant session:

```
/dingtalk:access pair <code>
```

Your next DM reaches the assistant.

**8. Lock it down.**

Pairing is for capturing IDs. Once you're in, switch to `allowlist` so strangers don't get pairing-code replies. Ask Claude to do it, or `/dingtalk:access policy allowlist` directly.

## Access control

### DM Policies

| Policy | Description |
| --- | --- |
| `pairing` (default) | Unknown users get a pairing code. Approve with `/dingtalk:access pair <code>`. |
| `allowlist` | Only staff IDs in the allowlist can DM the bot. |
| `disabled` | No DMs accepted. |

### Group Support

Groups are opt-in by conversation ID:

```
/dingtalk:access group add <conversationId>
```

By default, the bot only responds when @mentioned in groups. Use `--no-mention` to respond to all messages.

### Getting IDs

- **Staff ID**: Automatically captured during pairing
- **Conversation ID**: Add bot to group, @mention it, check server logs

## Tools exposed to the assistant

| Tool | Purpose |
| --- | --- |
| `reply` | Send to a chat. Takes `chat_id` + `text`, optionally `files` (absolute paths) for attachments. Auto-chunks long text. Uses sessionWebhook when available for fast delivery, falls back to REST API. |
| `send_file` | Send a file to a chat. Uploads via DingTalk media API and sends as a file message. Max 20MB. |

Inbound messages are forwarded immediately — DingTalk Stream Mode receives them via WebSocket.

## Message types

The bot handles these inbound message types:
- **Text**: Plain text messages
- **Picture**: Downloaded to `~/.claude/channels/dingtalk/inbox/` and path included in notification
- **Rich Text**: Text + embedded images
- **Audio**: Speech recognition text included when available
- **Video**: Marked as `[视频]` (video)
- **File**: File name shown, downloaded to inbox
- **Link**: Title, text, and URL extracted

## No history or search

DingTalk's Stream API exposes **neither** message history nor search. The bot only sees messages as they arrive. If the assistant needs earlier context, it will ask you to paste or summarize.

## No message editing or reactions

Unlike Discord and Telegram, DingTalk's bot API does not support editing sent messages or adding emoji reactions. The `reply` tool sends new messages only.

---

# DingTalk（钉钉）中文说明

## 快速开始

**1. 创建钉钉应用和机器人**

前往[钉钉开放平台](https://open-dev.dingtalk.com/)，创建**企业内部应用**，启用**机器人**能力，消息接收模式设置为 **Stream 模式**。

**2. 申请权限**

在**权限管理**页面申请：
- `qyapi_robot_sendmsg`（企业内机器人发送消息）— **必需**
- `qyapi_get_member`（获取企业员工通讯录）— 可选

**3. 获取凭证**

在**凭证与基础信息**页面获取 **AppKey** 和 **AppSecret**。

**4. 安装和配置**

```sh
# 安装插件
/plugin install dingtalk@claude-plugins-official
/reload-plugins

# 配置凭证
/dingtalk:configure <AppKey> <AppSecret>
```

**5. 启动 channel**

```sh
claude --channels plugin:dingtalk@claude-plugins-official
```

**6. 配对和锁定**

在钉钉中私聊机器人，获取配对码，然后：
```
/dingtalk:access pair <配对码>
/dingtalk:access policy allowlist
```

## 已知限制

- **单会话**：同时只有一个 `--channels` 会话接收消息
- **工作目录固定**：无法通过钉钉远程切换工作目录（变通：启动在 `~` 下，使用绝对路径）
- **无消息历史**：只能接收实时消息
- **不支持编辑/表情**：只能发送新消息
- **文本长度**：单条消息约 2000 字符，超长自动拆分
- **sessionWebhook 过期**：约 35 分钟后降级到 REST API
- **文件大小**：上传最大 20MB

## 常见问题

| 问题 | 解决方案 |
| --- | --- |
| 发送消息报 `AccessDenied` | 申请 `qyapi_robot_sendmsg` 权限 |
| 发送消息报 `robotCode.notExist` | 确认已开启机器人能力，或设置 `DINGTALK_ROBOT_CODE` |
| 能发不能收 | 确保用 `--channels` 启动，不要和 `--resume` 混用 |
