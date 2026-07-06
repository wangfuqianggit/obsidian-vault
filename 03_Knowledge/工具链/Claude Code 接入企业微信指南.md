---
title: Claude Code 接入企业微信指南
tags:
  - 工具链/AI助手
  - 企业微信
  - cc-connect
  - type/笔记
  - status/进行中
created: 2026-06-25
---

# Claude Code 接入企业微信指南

## 定义

> 通过 cc-connect 将本地 Claude Code 与企业微信打通，实现通过企业微信远程操控本地电脑、调用 AI 能力。

## 两种接入模式对比

| 模式 | 优势 | 限制 | 适用场景 |
|------|------|------|----------|
| **WebSocket 长连接**（智能机器人） | 无需公网 URL、配置简单 | 仅支持内部群，不支持客户群/混合群 | 公司内部成员使用 |
| **Webhook 回调**（自建应用） | 可加入客户群，支持外部微信用户 | 需要公网域名 + 备案校验 + nginx 配置 | 客户群、混合群场景 |

## WebSocket 模式（已完成）

### 配置步骤

1. 企业微信管理后台 → **管理工具** → **智能机器人** → 创建
2. 切换到 **API 模式** → 选择长连接（WebSocket）
3. 记录 **BotID** 和 **Secret**
4. 配置 cc-connect `config.toml`

### config.toml 配置

```toml
[[projects.platforms]]
type = "wecom"

[projects.platforms.options]
mode = "websocket"
bot_id = "你的BotID"
bot_secret = "你的Secret"
allow_from = "*"
```

### 关键发现

- 「智能机器人」在**管理工具**里，不在「应用管理」里
- 创建时需要切换到 **API 模式**，否则看不到 BotID
- 支持多个企业同时接入，每个企业一个独立的 WebSocket 连接
- 不同企业的会话通过 session key 自动隔离

### 已接入企业

| 企业 | BotID | 状态 |
|------|-------|------|
| 企业一 | aibPH2AE... | ✅ 已连接 |
| 企业二 | aiby70mP... | ✅ 已连接 |

## Webhook 模式（待完成）

### 前置要求

- 企业微信管理员权限（超级管理员或具有应用管理权限的子管理员）
- 已备案域名（备案主体需与企业微信企业主体一致或关联）
- 一台有公网 IP 的服务器（用于 nginx 反向代理）

### 已记录凭证

| 项目 | 值 |
|------|-----|
| CorpId | wwb76ef4fead122188 |
| AgentId | 1000067 |
| Secret | ✅ 已记录 |
| Token | ✅ 已记录 |
| EncodingAESKey | ✅ 已记录 |
| 域名 | www.yixiubx.com（备案主体：北京智保惠众数字科技有限公司） |

### 待完成步骤

1. DNS：添加 `bot.yixiubx.com` A 记录指向服务器公网 IP
2. nginx：配置反向代理，将 `/wecom/callback` 转发到本地 8081 端口
3. SSH 隧道：建立本地电脑到服务器的反向隧道
4. 企业微信后台：填写回调 URL 并保存验证
5. cc-connect config.toml：添加 Webhook 模式配置

### Webhook 模式 config.toml 配置模板

```toml
[[projects.platforms]]
type = "wecom"

[projects.platforms.options]
corp_id = "wwb76ef4fead122188"
corp_secret = "应用的Secret"
agent_id = "1000067"
callback_token = "回调Token"
callback_aes_key = "回调EncodingAESKey"
port = "8081"
callback_path = "/wecom/callback"
api_base_url = "https://qyapi.weixin.qq.com"
enable_markdown = false
```

## 限制与坑点

### 域名主体校验
- 企业微信会校验回调 URL 的域名备案主体是否与企业主体一致
- 公共隧道域名（如 localtunnel 的 `loca.lt`）**无法通过校验**
- 必须使用自有备案域名

### 群聊限制
- **智能机器人**：仅支持内部群（全是企微成员）
- **自建应用**：可加入客户群（企微成员 + 外部微信用户）
- 目前**没有官方方案**能让纯微信用户在群里直接与机器人对话，除非通过自建应用 + 客户群

### 个人微信互通
- 企业微信「微信插件」可以让个人微信接收企微消息
- 但智能机器人**不会出现在微信插件中**
- 个人微信用户仍需通过 ilink 机器人（已有的微信通道）使用

## 当前架构总览

```
                    ┌─────────────┐
                    │  Claude Code │
                    │  (本地电脑)   │
                    └──────┬──────┘
                           │
                    ┌──────┴──────┐
                    │  cc-connect  │
                    └──────┬──────┘
            ┌──────────────┼──────────────┐
            │              │              │
      ┌─────┴──┐    ┌─────┴──┐    ┌─────┴──┐
      │  微信   │    │  飞书  │    │ 企微×2  │
      │ ilink  │    │        │    │WebSocket│
      └────────┘    └────────┘    └────────┘
```

## 与其他概念的关系

- **依赖于：** [[cc-connect 安装与配置]]
- **相关：** [[Obsidian + Claude Code 搭建个人知识库]]
- **相关：** [[Claude Code 环境配置]]

## 参考资料

- [cc-connect 企业微信接入文档](https://github.com/chenhg5/cc-connect/blob/main/docs/wecom.md)
- [企业微信管理后台](https://work.weixin.qq.com/wework_admin/frame)
- [企业微信开发者文档](https://developer.work.weixin.qq.com/document/)
