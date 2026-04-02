# OpenClaw L0-L3 记忆架构

一套适用于 OpenClaw 的四层记忆方案。

## 这是什么

这个仓库记录了一套分层记忆策略，目标是让助手能够：

- 保持会话上下文的新鲜度
- 记录当天内容而不污染长期记忆
- 保留稳定的用户偏好
- 沉淀可复用的知识与经验

## 四层结构

### L0 — 会话上下文
- 当前对话状态
- 不落盘
- 生命周期最短

### L1 — 每日记忆
- `memory/YYYY-MM-DD.md`
- 记录今天的工作、临时上下文和进行中的笔记
- 作为原始日志层

### L2 — 长期精选记忆
- `MEMORY.md`
- 记录稳定偏好、长期背景和反复出现的事实
- 应保持精简

### L3 — 知识与经验
- `knowledge/`
- `learnings/`
- 记录可复用的方法、规则、排障笔记和最佳实践

## 仓库结构

```text
workspace/
├── MEMORY.md
├── memory/
│   └── YYYY-MM-DD.md
├── knowledge/
│   ├── memory-architecture-notes.md
│   ├── memory-upgrade-rules.md
│   └── openclaw-config.md
└── learnings/
    └── openclaw-memory-lessons.md
```

## OpenClaw 接入入口

OpenClaw 的真正记忆入口在主配置文件里：

- `~/.openclaw/openclaw.json`

关键配置：

- `hooks.internal.entries.session-memory.enabled = true`
- `hooks.internal.entries.session-memory.config.sources.memory.path = ~/.openclaw/workspace/memory`

这表示 `memory/` 目录已经被系统识别为内建记忆源。

## 升级规则

### L1 → L2 的条件
- 这是稳定偏好
- 以后会反复使用
- 它会影响后续协作
- 它应该跨会话保留

### L1/L2 → L3 的条件
- 它是规则或方法，而不只是事实
- 它可以复用到类似任务
- 它解释的是“怎么做”，而不只是“发生了什么”

## 示例

### L2 示例
- 默认搜索工具偏好
- 沟通风格偏好
- 长期项目背景

### L3 示例
- 记忆分层架构本身
- 升级规则
- `edit` 和 `write` 的工具使用经验

## 经验法则

- **L1**：记过程
- **L2**：记偏好
- **L3**：记方法

## 注意事项

- 不要把所有内容都塞进 `MEMORY.md`
- L3 应该是知识库，不是日记
- 大文件重写优先用 `write`，小范围精确修改用 `edit`

## 一句话总结

> L1 记过程，L2 记偏好，L3 记方法。

## 仓库内容建议

- `README.md` —— 总览与快速开始
- `docs/architecture.md` —— 分层定义与结构说明
- `docs/workflow.md` —— 各层怎么写
- `docs/faq.md` —— 常见问题与坑点
- `examples/` —— 示例文件和片段

---
