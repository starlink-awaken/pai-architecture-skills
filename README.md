# 🏗️ PAI Architecture Skills

> 复杂系统架构建模与方法论工具集，为 Claude Code (PAI) 提供完整的架构设计能力。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skills-blue.svg)](https://claude.com/claude-code)

## 📦 包含的 Skills

| Skill | 描述 | 触发关键词 |
|-------|------|-----------|
| **[architecture-design](./architecture-design)** | 复杂系统架构建模与方法论工具 | architecture, 系统设计, 架构建模 |
| **[formal-methods](./formal-methods)** | TLA+/Alloy 形式化建模与验证 | formal methods, TLA+, Alloy, 形式化 |
| **[c4-modeling](./c4-modeling)** | C4 模型架构建图工具 | C4, 架构图, container, component |
| **[adr-management](./adr-management)** | 架构决策记录管理工具 | ADR, 架构决策, decision record |

## 🎯 功能特性

- **多层次架构建模**: 从概念到形式化验证的完整工具链
- **标准化输出**: C4 图、Mermaid、ADR 模板统一输出
- **可组合工作流**: 各技能可独立使用，也可组合形成完整流程
- **开箱即用**: 专为 PAI/Claude Code 设计，无缝集成

## 🚀 快速开始

### 安装

```bash
# 克隆到本地
cd ~/Workspace/Skills
git clone https://github.com/your-username/pai-architecture-skills.git

# 或者复制到 Claude Code skills 目录
cp -r pai-architecture-skills/* ~/.claude/skills/
```

### 使用方法

```
# 架构设计
"帮我设计一个新系统" → architecture-design skill

# C4建模
"生成系统架构图" → c4-modeling skill

# 形式化验证
"验证Protocol状态机" → formal-methods skill

# ADR记录
"记录这个架构决策" → adr-management skill
```

## 📐 完整工作流

```
┌─────────────────────────────────────────────────────────────────┐
│                    架构建模完整工作流                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. 需求分析                                                    │
│     └── architecture-design: NewSystemDesign                    │
│           ↓                                                      │
│  2. 概念建模 (第一性原理)                                       │
│     └── FirstPrinciples (PAI内置)                              │
│           ↓                                                      │
│  3. C4 可视化                                                  │
│     └── c4-modeling: NewSystemC4                               │
│           ↓                                                      │
│  4. 形式验证 (关键系统)                                        │
│     └── formal-methods: TLA-Protocol / Alloy-Relations        │
│           ↓                                                      │
│  5. 决策记录                                                   │
│     └── adr-management: NewADR                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 📂 项目结构

```
pai-architecture-skills/
├── README.md                    # 本文件
├── LICENSE                      # MIT 许可证
├── CONTRIBUTING.md              # 贡献指南
├── architecture-design/
│   ├── SKILL.md                 # Skill 定义
│   └── Workflows/
│       ├── NewSystemDesign.md   # 新系统设计工作流
│       └── ArchitectureReview.md # 架构评审工作流
├── formal-methods/
│   ├── SKILL.md
│   └── Workflows/
│       ├── TLA-Protocol.md     # TLA+ 协议验证
│       └── Alloy-Relations.md  # Alloy 关系建模
├── c4-modeling/
│   ├── SKILL.md
│   └── Workflows/
│       └── NewSystemC4.md     # C4 建模工作流
└── adr-management/
    ├── SKILL.md
    └── Workflows/
        └── NewADR.md           # ADR 创建工作流
```

## 🔧 技术栈

- **建模语言**: TLA+, Alloy, Mermaid, PlantUML
- **方法论**: C4 Model, ADR, First Principles
- **AI平台**: Claude Code / PAI

## 📚 学习资源

- [C4 Model](https://c4model.com/)
- [TLA+ Homepage](https://lamport.azurewebsites.net/tla/tla.html)
- [Alloy Analyzer](https://alloytools.org/)
- [ADR GitHub](https://adr.github.io/)

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！请先阅读 [贡献指南](CONTRIBUTING.md)。

## 📄 许可证

MIT License - 查看 [LICENSE](LICENSE) 文件。

---

**Built with ❤️ for PAI/Claude Code**
