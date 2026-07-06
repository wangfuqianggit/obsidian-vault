---
title: Skills 实战指南
tags:
  - 大模型/AI-Agent
  - 大模型/工程化
  - type/教程
created: 2026-06-25
source: 微信公众号
author: 康健
url: https://mp.weixin.qq.com/s?__biz=MzU2MDk3NzU0NA==&mid=2247487596
---

# Skills 实战指南

## 定义

> Skills 是 Claude Code 最被低估的功能，通过 SKILL.md 文件将专业知识和操作流程封装为按需加载的指令集，解决了 AI 使用中的两大核心痛点：**重复输入**和**通用与专业的矛盾**。

## 关键特征

- **自动化加载**：模型根据场景自动判断何时调用，无需每次手动提示
- **13 个 frontmatter 配置项**：精细控制技能的触发、权限、执行环境
- **四种存放位置**：全局（`~/.claude/skills/`）、项目级、插件级、企业管理级，有明确优先级
- **动态内容机制**：支持参数变量、Shell 命令注入、路径引用，实现上下文感知

## 原理 / 机制

### 运行架构（三步流程）

1. **元数据注入**：Claude 启动时扫描所有 SKILL.md 的 frontmatter（名称+描述），注入系统提示
2. **按需加载**：模型判断需要某 skill 时，才读取完整 SKILL.md 内容
3. **脚本执行**：skill 中定义的脚本在独立上下文中执行

### 关键配置项

| 配置项 | 作用 |
|--------|------|
| `name` | 技能标识符 |
| `description` | 模型判断是否调用的依据 |
| `context: fork` | 在子代理中隔离执行，保护主上下文 |
| `allowed-tools` | 限制技能可用的工具集 |
| `model` | 指定使用的模型 |

### 动态内容三种机制

1. **参数变量**：`{{args}}` 接收调用时传入的参数
2. **路径引用**：`${CLAUDE_SKILL_DIR}` 引用技能目录下的支持文件
3. **Shell 命令注入**：`` `git branch --show-current` `` 动态获取运行时信息

### Monorepo 自动发现

在 Monorepo 项目中，Claude Code 会自动扫描子目录中的 `.claude/skills/`，无需手动配置。

## 示例

### 基础 SKILL.md 结构

```markdown
---
name: explain-code
description: 当用户要求解释代码时使用此技能
allowed-tools: Read, Grep
---

# 代码解释技能

## 执行步骤
1. 读取目标文件
2. 识别核心逻辑
3. 用简洁语言逐行解释
4. 标注潜在问题
```

### 五个内置 Skills

- `/batch` — 最强大的内置技能，并行处理多文件重构
- `/simplify` — 代码简化和优化
- `/loop` — 定时循环执行任务
- `/init` — 初始化项目 CLAUDE.md
- `/review` — 代码审查

## 与其他概念的关系

- **依赖于：** [[Harness 工程]] 的技能架构设计
- **被用于：** [[Claude Code 核心机制]] 的专业化扩展
- **对比：** [[MCP 协议]]（Skill 轻量级、声明式；MCP 重量级、提供运行时能力）
- **补充：** [[Skill 技能包]] — 概念层面的介绍，本文侧重实战配置

## 常见误区

> 1. 把 description 写得太笼统，导致模型无法准确判断何时调用
> 2. 忘记使用 `context: fork` 导致技能执行污染主上下文
> 3. 不支持文件，把大量内容塞进一个 SKILL.md，影响加载效率

## 参考资料

- 来源：程序员AI破局指南 公众号《Skills 完全新手指南(2026版)》
- 作者：康健，基于 Claude Code 官方文档整理

## 相关笔记

- [[Skill 技能包]] — Skill 的概念与四种类型
- [[Claude Code 核心机制]] — cc 的整体架构
- [[MCP 协议]] — 外部工具连接方式
- [[Harness 工程]] — 大模型之外的工程设计
- [[CLAUDE.md 记忆体系]] — 常驻记忆 vs 按需加载的 Skill
- [[SubAgent 子代理]] — context: fork 的子代理机制
