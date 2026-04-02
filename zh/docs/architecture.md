# 架构说明

## 概览

OpenClaw 的记忆设计拆成四层，让不同类型的信息各有归处。

## 层级对应

### L0 — 会话上下文
- 只存在于内存中
- 用于当前对话
- 随上下文变化自然淘汰

### L1 — 每日记忆
- `memory/YYYY-MM-DD.md`
- 记录当天内容、临时上下文和进行中的事项
- 短生命周期，便于追加

### L2 — 精选长期记忆
- `MEMORY.md`
- 保存稳定偏好和长期背景
- 保持简洁、精选

### L3 — 知识与经验
- `knowledge/`
- `learnings/`
- 保存可复用的规则、方法和最佳实践

## 为什么要这样分层

- 避免临时信息污染长期记忆
- 避免 `MEMORY.md` 变得臃肿
- 让可复用知识显式化、可检索化
- 让助手在不同会话中表现一致

## 接入口

OpenClaw 已在主配置里启用了内部 `session-memory` hook：

- `hooks.internal.entries.session-memory.enabled = true`
- `hooks.internal.entries.session-memory.config.sources.memory.path = ~/.openclaw/workspace/memory`

这说明 `memory/` 目录就是当天记忆的核心来源。

## 推荐规则

- 过程进 **L1**
- 稳定偏好进 **L2**
- 方法和规则进 **L3**
