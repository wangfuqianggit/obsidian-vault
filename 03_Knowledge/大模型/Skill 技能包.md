---
title: Skill 技能包
tags:
  - 大模型/AI-Agent
  - 大模型/工程化
  - type/笔记
created: 2026-06-25
---

# Skill 技能包

## 定义

> Skill 是 Claude Code 的"外接大脑"——把专业知识、操作流程封装成按需调用的子领域说明书，采用渐进式披露机制，不占用常驻上下文。

## 关键特征

- **渐进式披露**：每次只发几行元信息（名称 + 何时调用），让模型自行决定何时去读说明书
- **不污染上下文**：不像 CLAUDE.md 全部注入，skill 按需加载
- **可积累**：随着使用不断增加，形成专业知识库
- **可分享**：社区生态，优秀 skill 可被广泛复用

## 原理 / 机制

### 四种类型

1. **工具型**：提供特定操作能力（如生成图片、发送邮件）
2. **流程型**：标准化工作流程（如代码审查、需求分析）
3. **知识型**：注入领域知识（如法律条文、设计规范）
4. **规范型**：约束输出风格（如品牌语言、代码规范）

### 安装方式

- 全局 skill：放入 `~/.claude/skills/`
- 项目级 skill：放入项目 `.claude/skills/`
- 用 `/plugin` 管理插件中的 skill

### 调用方式

- **自动调用**：模型判断需要时主动调用
- **显式调用**：`/skill 名称` 直接调用

### 管理工具

- **find-skill**：用 skill 找 skill，最快速的发现方式
- **skill creator**：Anthropic 出品，用于创建自定义 skill

## 示例

- `frontend-design`：Anthropic 出品的前端优化 skill
- `卡帕西 skill`：几百行通用规则，10万+ star
- `update-config`：配置 settings.json、权限、环境变量

## 与其他概念的关系

- **依赖于：** [[Harness 工程]] 的插件架构
- **被用于：** [[Claude Code 核心机制]] 的专业化扩展
- **对比：** [[MCP 协议]]（skill 轻量、MCP 重量）；CLAUDE.md（常驻 vs 按需）

## 常见误区

> 很多人把 skill 当成一次性安装完就不管。实际上 skill 生态在快速发展，应该定期用 find-skill 发现新工具，淘汰不再维护的旧 skill。

## 参考资料

- 秋芝2046 公众号：skill 四类与使用方式
- Anthropic frontend-design skill

## 相关笔记

- [[Claude Code 核心机制]]
- [[MCP 协议]]
- [[Harness 工程]]
- [[CLAUDE.md 记忆体系]]
