---
tags:
  - 大模型/AI-Agent
  - type/教程
created: 2026-07-01
source: 秋芝2046公众号
---

# Claude Code 安装与配置

## 安装方式

### 方法一：命令行安装（需科学上网）
在 IDE 终端中执行官网安装命令，自动下载安装。验证：`claude --version`

### 方法二：让 IDE Agent 帮你装
直接让 AI（如 Cursor）执行：「帮我安装 node 并用 npm 安装最新的 claude code」，它会自动处理依赖和网络问题。

## 模型配置

cc 默认使用 Claude 模型，但可以替换为其他模型，推荐使用 **cc-switch** 管理多模型切换。

### cc-switch 使用要点
- 下载地址：[cc-switch Releases](https://github.com/farion1231/cc-switch/releases)
- 填入 API Key 和 Base URL，命名保存
- ⚠️ **必须在打开 claude 之前切换**，否则默认走登录流程
- 已在 cc 中时切换会无效

## 易踩坑点

| 坑 | 解决方案 |
|----|---------|
| cc-switch 切不动 | 关闭 claude，切换后再启动 |
| 命令行换行 | Mac: Option+Enter, Windows: Ctrl+Enter（不是 Shift+Enter） |
| 指令太长 | 建文档写详细要求，用 `@文件` 引用 |

## 相关笔记

- [[Claude Code 核心机制]]
