# NewSystemC4 Workflow

新系统C4建模工作流，从系统概念到完整C4文档。

## 触发条件

- 新系统设计
- 架构可视化
- 系统文档化

## 工作流步骤

### Step 1: 确定系统边界

```
1.1 识别系统名称
    - 系统的正式名称是什么？
    - 例如: SharedBrain

1.2 识别用户
    - 谁会使用这个系统？
    - 例如: @Prime (人类用户), @Avatar (数字分身)

1.3 识别外部系统
    - 系统依赖哪些外部系统？
    - 例如: AI Service (Claude/Gemini), iCloud

输出: Context要素清单
```

### Step 2: Level 1 - System Context

```
生成系统上下文图:

Person(Prime, "@Prime", "User")
Person(Avatar, "@Avatar", "Digital Avatar")

System_Boundary(SystemName, "SystemName") {
    System(Core, "Core", "Description")
}

System_Ext(External, "External System", "Description")

Rel(Prime, SystemName, "Uses")
Rel(SystemName, External, "Integrates")
```

### Step 3: Level 2 - Container

```
3.1 识别容器
    容器 = 进程/服务/数据库

    例如:
    - ProtocolEngine: 执行协议
    - RoleSystem: 角色管理
    - MemoryManager: 记忆管理
    - ToolLayer: 工具集成

3.2 技术选型
    每个容器使用什么技术？

3.3 绘制Container图
```

### Step 4: Level 3 - Component

```
4.1 识别组件
    每个容器内的主要组件

    例如 ProtocolEngine:
    - Router: 协议路由
    - RExecutor: R协议执行
    - AExecutor: A协议执行
    - StateMachine: 状态机

4.2 绘制Component图
```

### Step 5: 文档化

```
生成完整C4文档:
- README: C4索引
- diagrams/: Mermaid文件
- docs/: 说明文档
```

## 输出

```markdown
# C4 架构文档: [系统名称]

## 1. 系统概述
[一句话描述]

## 2. Level 1: Context
\`\`\`mermaid
C4Context
    [图]
\`\`\`

## 3. Level 2: Container
### 3.1 技术选型
| Container | 技术 | 职责 |
|-----------|------|------|
|           |      |      |

### 3.2 Container Diagram
\`\`\`mermaid
C4Container
    [图]
\`\`\`

## 4. Level 3: Component
### 4.1 [容器名] Components
\`\`\`mermaid
C4Component
    [图]
\`\`\`
```
