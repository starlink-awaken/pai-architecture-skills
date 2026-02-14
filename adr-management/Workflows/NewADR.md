# NewADR Workflow

创建新架构决策记录(ADR)的工作流。

## 触发条件

- 新架构决策
- 技术选型
- 架构变更

## 工作流步骤

### Step 1: 识别决策

```
1.1 明确问题
    - 什么需要决策？
    - 决策的背景是什么？

1.2 确定范围
    - 这是什么类型的决策？
      * 架构风格
      * 技术选型
      * 集成模式
      * 基础设施
      * 流程
```

### Step 2: 收集上下文

```
2.1 问题描述
    - 痛点是什么？
    - 为什么现在需要决策？

2.2 约束条件
    - 有什么硬约束？
    - 有什么软约束？

2.3 相关决策
    - 是否有相关历史决策？
    - 新决策是否影响已有决策？
```

### Step 3: 评估方案

```
3.1 确定方案列表
    - 至少3个方案
    - 包括现状(不做改变)

3.2 方案对比
    | 方案 | 优点 | 缺点 | 成本 | 风险 |
    |------|------|------|------|------|
    | A    |      |      |      |      |
    | B    |      |      |      |      |
    | C    |      |      |      |      |

3.3 推荐方案
    - 推荐哪个方案？
    - 为什么？
```

### Step 4: 编写ADR

```markdown
# ADR-XXX: [决策标题]

## Status
Proposed

## Date
YYYY-MM-DD

## Context
[决策背景和问题]

## Decision
[决策内容]

## Consequences
### Positive
- [正面后果1]

### Negative
- [负面后果1]

### Neutral
- [中性后果]

## Alternatives Considered
### Alternative 1: [方案名称]
- Pros: [优点]
- Cons: [缺点]

### Alternative 2: [方案名称]
- Pros: [优点]
- Cons: [缺点]

## Notes
[补充说明]
```

### Step 5: 编号与存储

```
5.1 编号
    - 查找最新ADR编号
    - 新编号 = 最新 + 1

5.2 存储位置
    - docs/adr/records/ADR-XXX-title.md
    - 或项目指定位置

5.3 更新索引
    - 更新adr/index.md
```

## 输出

完整的ADR文档:

```markdown
# ADR-001: 采用文件系统作为主要存储

**Status**: Proposed
**Date**: 2026-02-13

## Context
SharedBrain需要选择存储方案。选项包括文件系统、SQLite、专用数据库。

## Decision
采用文件系统作为主要存储，具体为Markdown文件 + iCloud同步。

## Consequences
### Positive
- 简单直观，易于理解
- 版本控制友好
- iCloud零配置同步
- 离线可用

### Negative
- 查询能力弱
- 关系表达有限
- 并发冲突需手动处理

### Neutral
- 适合当前规模

## Alternatives Considered
### Alternative 1: SQLite
- Pros: 查询能力强、事务支持
- Cons: 需要额外依赖、迁移复杂

### Alternative 2: PostgreSQL
- Pros: 功能强大、成熟稳定
- Cons: 过度设计、需要运维
```

## 质量检查清单

创建ADR后，检查:
- [ ] Context清晰描述问题
- [ ] Decision明确不模糊
- [ ] 至少3个替代方案
- [ ] Consequences包含正负中性
- [ ] 编号正确
- [ ] 索引已更新
