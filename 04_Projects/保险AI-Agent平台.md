---
title: 保险AI Agent平台
tags:
  - project/进行中
  - priority/高
  - type/项目
created: 2026-06-25
status: 规划中
---

# 保险AI Agent平台

> 保险公司的知识蒸馏平台 — 让每个员工都拥有一个越用越聪明的AI分身

---

## 项目概述

把保险公司各岗位员工的经验和能力，沉淀到AI Agent里，变成公司永不流失的知识资产。

**一句话**：用Claude Code把保险岗位知识封装成Agent → 员工个性化后带到微信群工作 → 使用中积累优秀实践反哺Agent → 飞轮转起来。

---

## 核心文档

| 文档 | 说明 |
|------|------|
| [[保险AI-Agent平台/商业模式]] | 产品定位、飞轮效应、护城河、成本结构 |
| [[保险AI-Agent平台/技术方案]] | 系统架构、各层详解、开发路线 |
| [[保险AI-Agent平台/内部宣讲PPT方案]] | 12页PPT逐页内容，给同事讲 |

---

## 当前状态

- ✅ 商业模式已梳理
- ✅ 技术方案已设计
- ✅ 内部宣讲PPT方案已出
- 🔧 企微callback通道待打通（等服务器nginx配置）
- ⬜ Phase 1 开发未启动

---

## 关键决策记录

| 决策 | 结论 |
|------|------|
| 产品定位 | 知识蒸馏平台，不是提效工具 |
| 交付渠道 | 微信群（企微机器人） |
| 是否伪装真人 | 否，直接做AI助手，用能力赢信任 |
| 命名格式 | "XX助手" |
| Agent答不了怎么办 | 带给本尊确认，带上下文摘要 |
| 部署方式 | 客户侧私有化部署 |
| 基础设施 | 客户提供 |

---

## 相关文件

- 桌面文件：
  - `~/Desktop/保险AI-Agent平台-商业模式.md`
  - `~/Desktop/保险AI-Agent平台-技术方案.md`
  - `~/Desktop/保险AI-Agent平台-内部宣讲PPT方案.md`
  - `~/Desktop/yixiubx-nginx-wecom.conf`（nginx配置模板）
  - `~/Desktop/cc-connect-callback.toml`（cc-connect配置模板）

---

## 相关链接

- [[MOC - PM AI工具]] — AI 工具调研全景图
- [[Productboard]] / [[Dovetail]] / [[Klue]] — 竞品分析参考
- [[Codex 生成可编辑PPT]] — PPT生成工具参考
- [[Claude Code 核心机制]] — 底层技术
