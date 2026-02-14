# 🤝 贡献指南

感谢你对 PAI Architecture Skills 的兴趣！我们欢迎任何形式的贡献。

## 🚀 如何贡献

### 报告 Bug

1. 检查 [Issue Tracker](https://github.com/your-username/pai-architecture-skills/issues) 是否已有类似问题
2. 创建新的 Issue，包含：
   - 清晰的标题
   - 详细的复现步骤
   - 预期行为 vs 实际行为
   - 环境信息

### 提出新功能

1. 创建 [Feature Request](https://github.com/your-username/pai-architecture-skills/issues/new?template=feature_request.md)
2. 描述你想要的功能
3. 解释为什么需要这个功能

### 提交代码

1. Fork 本仓库
2. 创建功能分支: `git checkout -b feature/your-feature`
3. 进行修改并提交
4. 推送到你的 Fork: `git push origin feature/your-feature`
5. 创建 Pull Request

## 📝 代码规范

### Skill 结构

每个 Skill 必须包含:

```
skill-name/
├── SKILL.md              # Skill 定义 (必需)
├── README.md             # 说明文档 (可选)
└── Workflows/
    ├── workflow1.md      # 工作流 1
    └── workflow2.md      # 工作流 2
```

### SKILL.md 模板

```markdown
---
name: skill-name
description: 简短描述. 触发关键词...
implements: Architect
context: fork
---

## Customization

**Before executing, check for user customizations at:**
`~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/skill-name/`

## 🚨 MANDATORY: Voice Notification

... (必要的语音通知)

# Skill Name

## 核心能力
...

## Workflow Routing
...

## 工作流详情
...
```

### Workflow 文件模板

```markdown
# WorkflowName

## 触发条件
- 何时使用这个工作流

## 工作流步骤

### Step 1: 步骤名称
...
```

## 🧪 测试

在提交 PR 之前，请确保:

- [ ] SKILL.md 格式正确
- [ ] 所有 Workflows 可读
- [ ] 触发关键词已定义
- [ ] 文档清晰完整

## 💬 沟通

- 有问题？创建 Discussion
- 重大变更？先开 Issue 讨论

## 📜 行为准则

请保持友好和尊重。我们遵循 [Contributor Covenant](https://www.contributor-covenant.org/) 行为准则。

---

感谢你的贡献！ 🎉
